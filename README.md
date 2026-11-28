<div align="center">

# 🛜 Roteador IPv4 em software

**Um roteador IPv4 escrito do zero em Python, que lê e monta cada quadro Ethernet byte a byte.**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-s%C3%B3%20a%20biblioteca%20padr%C3%A3o-brightgreen)
![Docker](https://img.shields.io/badge/Docker%20Compose-6%20cont%C3%AAineres-2496ED?logo=docker&logoColor=white)
![Testes](https://img.shields.io/badge/testes-51%2F51-success)
![UFSC](https://img.shields.io/badge/UFSC-DEC7557%20Redes%20de%20Computadores-0B5394)

[Sobre](#-sobre) •
[Destaques](#-destaques) •
[Topologia](#-topologia) •
[Como rodar](#-como-rodar) •
[Como funciona](#-como-funciona) •
[Testes](#-testes) •
[Desempenho](#-desempenho) •
[Autoras](#-autoras)

</div>

---

## 📖 Sobre

Trabalho prático da disciplina **DEC7557 – Redes de Computadores** (UFSC, 2026/2). O programa roda em três
roteadores de uma rede de seis contêineres Docker e faz tudo o que um roteador de verdade faz com cada
quadro: confere o cabeçalho Ethernet, resolve endereços por ARP, valida e encaminha pacotes IPv4, gera
mensagens ICMP, responde consultas de métricas por HTTP sobre UDP, grava registros em JSON e filtra
pacotes por regras.

Nas máquinas dos roteadores, o Linux não tem endereço IP nas interfaces: não responde ARP, não responde
ping e não encaminha nada. **Quem faz tudo isso é este programa**, com um socket `AF_PACKET` bruto em
cada interface.

> 📦 Sem nenhum pacote de terceiros: só `json`, `re`, `select`, `signal`, `socket`, `struct`, `sys`,
> `time` e `traceback`, todos da biblioteca padrão do Python.

## ✨ Destaques

| | Camada | O que o roteador faz |
|---|---|---|
| 🔌 | **Ethernet II** | Aceita só quadros para o seu endereço físico ou de broadcast; completa os quadros enviados até 60 bytes |
| 🔎 | **ARP** (RFC 826) | Responde requisições, aprende vizinhos, cache de 30 s, fila de até 16 pacotes por próximo salto, repetições em 1 s e 2 s e desistência em 3 s |
| 🧭 | **IPv4** (RFC 791) | Validação completa do cabeçalho, busca pelo **maior prefixo**, TTL menos 1 e checksum refeito a cada salto |
| 🚨 | **ICMP** (RFC 792) | Echo reply, time exceeded (11/0) e destino inalcançável (3/0, 3/1 e 3/3), com as regras da RFC 1812 sobre quando **não** gerar erro |
| 📊 | **UDP + HTTP** | Servidor de métricas no formato do Prometheus, em `GET /metrics` pela porta 9100 da gerência |
| 📝 | **Registros** | Uma linha JSON por evento: início, ARP aprendido, expirado ou falho, e cada descarte com o motivo |
| 🛡️ | **Filtragem** | Regras sem estado por protocolo, prefixos de origem e destino e porta UDP; a primeira que casa decide |
| ⚙️ | **Configuração** | Arquivo de texto validado por inteiro antes de abrir os sockets; um arquivo inválido encerra com código 1 |

## 🌐 Topologia

```mermaid
flowchart LR
    h1["🖥️ h1<br/>10.0.1.10"] ---|"10.0.1.0/24"| r1(("r1"))
    r1 ---|"10.0.12.0/24"| r2(("r2"))
    r2 ---|"10.0.23.0/24"| r3(("r3"))
    r3 ---|"10.0.4.0/24"| h2["🖥️ h2<br/>10.0.4.10"]
    r1 -.-|"mgmt0"| G["📈 gerente<br/>192.168.100.100"]
    r2 -.-|"mgmt0"| G
    r3 -.-|"mgmt0"| G
```

As linhas contínuas são a rede de dados. As tracejadas são a rede de gerência (192.168.100.0/24), por onde o
gerente consulta as métricas. O roteador não encaminha pacotes entre as duas redes.

<details>
<summary><b>Endereços de todas as interfaces</b></summary>

| Máquina | Interface | Endereço | Endereço físico | Ligada a |
|---|---|---|---|---|
| h1 | eth0 | 10.0.1.10/24 | 02:00:00:00:0a:01 | r1 eth0 |
| r1 | eth0 | 10.0.1.1/24 | 02:00:00:00:01:00 | h1 eth0 |
| r1 | eth1 | 10.0.12.1/24 | 02:00:00:00:01:01 | r2 eth0 |
| r1 | mgmt0 | 192.168.100.1/24 | 02:00:00:00:01:ff | gerência |
| r2 | eth0 | 10.0.12.2/24 | 02:00:00:00:02:00 | r1 eth1 |
| r2 | eth1 | 10.0.23.2/24 | 02:00:00:00:02:01 | r3 eth0 |
| r2 | mgmt0 | 192.168.100.2/24 | 02:00:00:00:02:ff | gerência |
| r3 | eth0 | 10.0.23.3/24 | 02:00:00:00:03:00 | r2 eth1 |
| r3 | eth1 | 10.0.4.1/24 | 02:00:00:00:03:01 | h2 eth0 |
| r3 | mgmt0 | 192.168.100.3/24 | 02:00:00:00:03:ff | gerência |
| h2 | eth0 | 10.0.4.10/24 | 02:00:00:00:0a:02 | r3 eth1 |
| gerente | eth0 | 192.168.100.100/24 | 02:00:00:00:0a:64 | gerência |

</details>

## 🚀 Como rodar

**Requisitos:** Docker Engine 28+ com Docker Compose 2.36+ (no Windows e no macOS, o Docker Desktop
atual). Todos os comandos rodam na pasta do repositório, iguais no Linux e no `cmd` do Windows.

```bash
# sobe a rede e inicia o roteador em r1, r2 e r3
docker compose up -d --build

# confere que o roteador iniciou
docker compose logs r1

# roda os 51 testes automáticos (cerca de 2 min)
docker compose run --rm testes
```

### Comandos para brincar com a rede

```bash
docker exec h1 ping -c 3 10.0.4.10            # h1 → h2, atravessando os três roteadores (ttl=61)
docker exec h1 traceroute -n 10.0.4.10        # os quatro saltos: r1, r2, r3 e h2
docker exec h1 ping -c 1 10.0.9.9             # sem rota: r1 responde Destination Net Unreachable
docker exec h1 ping -c 1 -W 5 10.0.4.99       # ARP sem resposta: r3 desiste em 3 s e responde 3/1
docker exec gerente metricas 192.168.100.1    # as 19 métricas de r1, por HTTP sobre UDP
docker compose logs -f r1                     # os registros JSON de r1, ao vivo
docker exec -it r2 tcpdump -n -e -i eth1      # o tráfego de uma interface, com o cabeçalho Ethernet
```

Depois de mudar o código, `docker compose restart r1 r2 r3` reinicia os roteadores com a versão nova.

## 🔧 Como funciona

O roteador inteiro está num único arquivo, [`roteador/roteador`](roteador/roteador), com cerca de 800
linhas. As três instâncias rodam o mesmo código e diferem só no arquivo de configuração.

### Um laço, sem threads

Um único laço com `select` espera até 50 ms por um quadro em qualquer das três interfaces. Cada quadro
pronto é lido, contado e tratado; ao fim de cada volta, `tempos_do_arp` cuida das repetições, falhas e
expirações do ARP. Com um só fluxo de execução, o cache, as filas e os contadores dispensam travas.

### O caminho de um quadro

```mermaid
flowchart TD
    Q["Quadro recebido"] --> E{"Destino é meu ou broadcast?"}
    E -- "não" --> DQ["❌ descarte: quadro"]
    E -- "sim, ARP" --> A["trata_arp: aprende, responde e libera a fila"]
    E -- "sim, IPv4" --> V{"1. Cabeçalho válido?"}
    V -- "não" --> DC["❌ descarte: cabecalho"]
    V -- "sim" --> B{"2. Broadcast ou multicast?"}
    B -- "sim" --> DL["❌ descarte: local"]
    B -- "não" --> L{"3. O destino é meu?"}
    L -- "sim" --> EL["📬 entrega local: echo reply, métricas ou 3/3"]
    L -- "não" --> F{"4. Veio da gerência ou o filtro nega?"}
    F -- "sim" --> DF["❌ descarte: local ou filtro"]
    F -- "não" --> T{"5. TTL ≤ 1?"}
    T -- "sim" --> TE["⏱️ ICMP 11/0"]
    T -- "não" --> R{"6. Existe rota?"}
    R -- "não" --> NR["🚫 ICMP 3/0"]
    R -- "sim" --> FW["7. TTL − 1 e checksum refeito"]
    FW --> C{"Próximo salto no cache ARP?"}
    C -- "sim" --> S["✅ quadro enviado"]
    C -- "não" --> FA["⏳ fila + requisição ARP<br/>repete em 1 s e 2 s, desiste em 3 s com ICMP 3/1"]
```

### Estruturas de dados

| Estrutura | Conteúdo |
|---|---|
| `interfaces` | Nome, endereço, prefixo, máscara, rede, broadcast, endereço físico e socket de cada interface |
| `rotas` | Redes conectadas e rotas estáticas, numa lista; vence o maior prefixo, e no empate, a rede conectada |
| `regras` | As linhas `filtro`, na ordem do arquivo |
| `cache_arp` | IP → (endereço físico, interface, instante de expiração) |
| `pendentes` | (interface, IP) → resolução em andamento, com a fila de até 16 pacotes |
| `contadores` | Nome da métrica → valor |

### Exemplos

<details>
<summary><b>Arquivo de configuração de r1</b></summary>

```text
nome r1
interface eth0 10.0.1.1/24 02:00:00:00:01:00
interface eth1 10.0.12.1/24 02:00:00:00:01:01
gerencia mgmt0 192.168.100.1/24 02:00:00:00:01:ff
rota 10.0.23.0/24 via 10.0.12.2
rota 10.0.4.0/24 via 10.0.12.2
filtro negar udp 10.0.1.0/24 10.0.4.0/24 53
```

</details>

<details>
<summary><b>Registros em JSON</b></summary>

```json
{"t": 1795703509.119, "evento": "inicio", "roteador": "r1"}
{"t": 1795703517.337, "evento": "descarte", "motivo": "filtro", "origem": "10.0.1.10", "destino": "10.0.4.10", "protocolo": 17, "regra": 1}
{"t": 1795703522.475, "evento": "arp_aprendido", "ip": "10.0.1.10", "mac": "02:00:00:00:0a:01", "interface": "eth0"}
```

</details>

<details>
<summary><b>Resposta de <code>GET /metrics</code></b></summary>

```text
HTTP/1.1 200 OK
Content-Type: text/plain; version=0.0.4
Content-Length: ...

# TYPE quadros_recebidos_eth0 counter
quadros_recebidos_eth0 128
# TYPE quadros_enviados_eth0 counter
quadros_enviados_eth0 131
...
# TYPE arp_entradas gauge
arp_entradas 2
...
```

São 19 métricas: quadros recebidos e enviados por interface, pacotes encaminhados, mensagens ICMP
geradas, respostas HTTP, entradas e pendências do ARP e um contador de descarte para cada motivo.

</details>

## 🧪 Testes

O ambiente traz uma bateria de testes automáticos, que roda com `docker compose run --rm testes`.
O roteador passa em **todos os 51**:

| Grupo | Testes | Resultado |
|---|:---:|:---:|
| 1. Ambiente, Ethernet e resposta ARP | 6 | ✅ |
| 2. Requisição ARP, encaminhamento, TTL, checksum e ICMP | 11 | ✅ |
| 3. Expiração e fila do ARP, falha de resolução, 3/1, 3/3 e UDP local | 10 | ✅ |
| 4. HTTP sobre UDP, métricas e registros | 14 | ✅ |
| 5. Arquivo de configuração | 1 | ✅ |
| 6. Maior prefixo, rota padrão e filtragem | 9 | ✅ |
| **Total** | **51** | **51 de 51** |

## 📈 Desempenho

Comparação com o encaminhamento do próprio Linux nos mesmos três roteadores (`compose-kernel.yaml`),
medindo de h1 a h2 com `iperf3` em UDP e `ping -c 100`:

| | Roteador do grupo | Linux |
|---|:---:|:---:|
| Vazão sem perda relevante (< 1%) | **128 Mbit/s** | **392 Mbit/s** ¹ |
| Atraso médio de ida e volta | 0,591 ms | 0,091 ms |
| Desvio do atraso (`mdev`) | 0,167 ms | 0,021 ms |

¹ Limite da origem: a partir de 512 Mbit/s, o `iperf3` em h1 não conseguiu enviar mais que cerca de
390 Mbit/s. A capacidade real do Linux neste ambiente é maior.

O Linux encaminha dentro do núcleo. Aqui, cada quadro sobe do núcleo para o programa, passa por código
Python interpretado e volta ao núcleo, em cada um dos três roteadores.

## 📁 Estrutura do repositório

```text
.
├── compose.yaml            a topologia com o roteador do grupo e os serviços de testes e falhas
├── compose-kernel.yaml     a mesma topologia com o encaminhamento do Linux, para o experimento
├── configuracao/           r1.conf, r2.conf e r3.conf
├── roteador/
│   ├── Dockerfile          a imagem dos roteadores
│   └── roteador            ⭐ o roteador
├── quadros/                quadros de exemplo em hexadecimal, para injetar na rede
├── capturas/               onde o tcpdump grava as capturas
└── suporte/                imagens e programas do ambiente da disciplina
```

## 🚧 Limitações conhecidas

- **Desempenho:** vazão máxima entre 128 e 256 Mbit/s, cerca de um terço da do Linux.
- **Laço único:** sob tráfego intenso, os tempos do ARP e as respostas de métricas esperam os quadros já recebidos.
- **Nomes das métricas fixos** para `eth0`, `eth1` e `mgmt0`, como a especificação garante.
- **Busca de rotas linear**, adequada às tabelas pequenas da topologia.

## 👥 Autoras


**Disciplina:** DEC7557 – Redes de Computadores · Universidade Federal de Santa Catarina · 2026/2  
**Professor:** Frederico Schardong

📄 [Relatório](relatorio.pdf) · 🎬 [Vídeo do grupo](https://youtu.be/LINK_DO_VIDEO)

<sub>O ambiente Docker, os testes automáticos e a especificação são da disciplina. O uso de ferramentas de
inteligência artificial está declarado no relatório.</sub>