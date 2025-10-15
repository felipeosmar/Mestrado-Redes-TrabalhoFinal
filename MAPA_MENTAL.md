# MAPA MENTAL - INFRAESTRUTURA SDN
## Arquitetura e Fluxo de Implementação

```
                                    ╔══════════════════════════════════════════╗
                                    ║   INFRAESTRUTURA SDN EM HARDWARE BARATO  ║
                                    ║        OpenFlow + OpenWRT                ║
                                    ╚══════════════════════════════════════════╝
                                                      │
                        ┌─────────────────────────────┼─────────────────────────────┐
                        │                             │                             │
              ┌─────────▼──────────┐        ┌────────▼────────┐         ┌──────────▼─────────┐
              │   PLANO CONTROLE   │        │   PLANO DADOS   │         │  PLANO APLICAÇÃO   │
              │   (Controlador)    │        │   (Switches)    │         │   (Dashboards)     │
              └─────────┬──────────┘        └────────┬────────┘         └──────────┬─────────┘
                        │                            │                             │
         ┌──────────────┴──────────────┐            │              ┌──────────────┴──────────────┐
         │                              │            │              │                             │
    Python/C                      API REST      OpenFlow       Monitoramento              Visualização
   Ryu/POX                       (FastAPI)      Protocol         InfluxDB                    Grafana
                                                                  sFlow/NetFlow              Dashboard Web
```

---

## 1. CAMADAS DA ARQUITETURA

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CAMADA DE APLICAÇÃO                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Dashboard   │  │  Monitoring  │  │   Security   │  │   Analytics  │  │
│  │   Web UI     │  │   Alertas    │  │    Events    │  │   Reports    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    ▲
                                    │ REST API / WebSocket
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        CAMADA DE CONTROLE (Controlador SDN)                 │
│  ┌──────────────────────────────────────────────────────────────────────┐  │
│  │                      NÚCLEO DO CONTROLADOR                           │  │
│  │  - Event Handler  - Flow Manager  - Topology Discovery  - State DB  │  │
│  └──────────────────────────────────────────────────────────────────────┘  │
│                                                                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐         │
│  │ L2 Learning │ │ L3 Routing  │ │    VLANs    │ │     QoS     │         │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘         │
│                                                                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐         │
│  │Load Balance │ │   Failover  │ │    ECMP     │ │  Multicast  │         │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘         │
│                                                                             │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐         │
│  │  Firewall   │ │DDoS Protect │ │Port Security│ │   Slicing   │         │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘         │
└─────────────────────────────────────────────────────────────────────────────┘
                                    ▲
                                    │ OpenFlow Protocol
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          CAMADA DE DADOS (Switches)                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │   Switch 1   │──│   Switch 2   │──│   Switch 3   │──│   Switch N   │  │
│  │ Open vSwitch │  │ Open vSwitch │  │ Open vSwitch │  │ Open vSwitch │  │
│  │   OpenWRT    │  │   OpenWRT    │  │   OpenWRT    │  │   OpenWRT    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
│         │                 │                 │                 │           │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐  │
│  │   Hosts/VMs  │  │   Hosts/VMs  │  │   Hosts/VMs  │  │   Hosts/VMs  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. MÓDULOS DO CONTROLADOR (Visão Detalhada)

```
                            ┌─────────────────────────────┐
                            │   CONTROLADOR SDN (Core)    │
                            │   - Event Loop              │
                            │   - OpenFlow Handler        │
                            │   - Topology Manager        │
                            └──────────────┬──────────────┘
                                           │
                ┌──────────────────────────┼──────────────────────────┐
                │                          │                          │
    ┌───────────▼───────────┐  ┌──────────▼──────────┐  ┌───────────▼───────────┐
    │   FUNDAMENTOS (L2/L3) │  │   QoS & TRAFFIC     │  │  ALTA DISPONIBILIDADE │
    └───────────┬───────────┘  └──────────┬──────────┘  └───────────┬───────────┘
                │                         │                          │
    ┌───────────┴───────────┐  ┌──────────┴──────────┐  ┌───────────┴───────────┐
    │                       │  │                     │  │                       │
┌───▼────┐          ┌───────▼──┐  ┌──────▼──────┐ ┌───▼────┐  ┌────────▼────┐ ┌────▼────┐
│L2      │          │L3      │  │QoS       │ │Traffic │  │Load    │  │Failover │ │ECMP     │
│Learning│          │Routing │  │Basic     │ │Shaping │  │Balance │  │Manager  │ │Routing  │
└────────┘          └────────┘  └──────────┘ └────────┘  └────────┘  └─────────┘ └─────────┘
   │                    │            │            │           │            │          │
   │  MAC Table         │  ARP Cache │  Queues    │  Meters   │  Backend   │  BFD     │  Hash
   │  Aging             │  Routes    │  DSCP      │  Buckets  │  Health    │  LLDP    │  Flows
   │  Flooding          │  Subnets   │  Priority  │  Token    │  RR/LC     │  Reconvg │  Equal
   └────────────────────┴────────────┴────────────┴───────────┴────────────┴──────────┴────────


    ┌────────────────────────────────────────────────────────────────────────────────────┐
    │                            SEGURANÇA & PROTEÇÃO                                    │
    └───────────┬────────────────────────────────────────────────────────────────────────┘
                │
    ┌───────────┴────────────────────────────────────────┐
    │                                                     │
┌───▼────────────┐  ┌──────────────┐  ┌───────────────┐  ┌──────────────┐
│Firewall        │  │Firewall      │  │DDoS           │  │Port          │
│Stateless       │  │Stateful      │  │Protection     │  │Security      │
└────────────────┘  └──────────────┘  └───────────────┘  └──────────────┘
   │                   │                  │                  │
   │  5-tuple          │  Connection      │  Rate Limit      │  MAC Binding
   │  Allow/Deny       │  Tracking        │  SYN Flood       │  Port Limit
   │  Logging          │  Timeouts        │  Blacklist       │  Shutdown
   └───────────────────┴──────────────────┴──────────────────┴────────────


    ┌────────────────────────────────────────────────────────────────────────────────────┐
    │                      MONITORAMENTO & TELEMETRIA                                    │
    └───────────┬────────────────────────────────────────────────────────────────────────┘
                │
    ┌───────────┴──────────────────────────────────┐
    │                                               │
┌───▼─────────────┐  ┌──────────────┐  ┌──────────▼──────┐  ┌──────────────┐
│Stats            │  │sFlow/NetFlow │  │Traffic          │  │Dashboard     │
│Collector        │  │Exporter      │  │Analyzer         │  │Real-time     │
└─────────────────┘  └──────────────┘  └─────────────────┘  └──────────────┘
   │                    │                  │                    │
   │  Port Stats        │  Sampling        │  Anomaly           │  Topology
   │  Flow Stats        │  Export          │  Baseline          │  Graphs
   │  Queue Stats       │  nfdump          │  Alerts            │  Metrics
   │  InfluxDB          │  pmacct          │  Reports           │  WebSocket
   └────────────────────┴──────────────────┴────────────────────┴──────────


    ┌────────────────────────────────────────────────────────────────────────────────────┐
    │                         RECURSOS AVANÇADOS                                         │
    └───────────┬────────────────────────────────────────────────────────────────────────┘
                │
    ┌───────────┴──────────────────────────────────┐
    │                                               │
┌───▼─────────────┐  ┌──────────────┐  ┌──────────▼──────┐
│Fast Failover    │  │Multicast     │  │Network          │
│Groups           │  │IGMP          │  │Slicing          │
└─────────────────┘  └──────────────┘  └─────────────────┘
   │                    │                  │
   │  Group Tables      │  IGMP Snoop      │  Isolation
   │  Watch Ports       │  Group Mgmt      │  Bandwidth
   │  Hardware FO       │  Efficient       │  Multi-tenant
   │  < 50ms            │  Forwarding      │  QoS per Slice
   └────────────────────┴──────────────────┴──────────────
```

---

## 3. FLUXO DE DADOS

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                        FLUXO DE PACOTE NA REDE SDN                           │
└──────────────────────────────────────────────────────────────────────────────┘

    PRIMEIRO PACOTE (Reactive Flow)
    ================================

    Host A                Switch                 Controlador
      │                     │                         │
      │  1. Packet-Out      │                         │
      ├────────────────────>│                         │
      │                     │  2. Packet-In           │
      │                     │    (no match)           │
      │                     ├────────────────────────>│
      │                     │                         │
      │                     │                    3. Processa
      │                     │                       - L2 learning
      │                     │                       - L3 routing
      │                     │                       - Firewall
      │                     │                       - QoS
      │                     │                         │
      │                     │  4. Flow-Mod            │
      │                     │    (install rules)      │
      │                     │<────────────────────────┤
      │                     │                         │
      │                     │  5. Packet-Out          │
      │                     │    (forward packet)     │
      │                     │<────────────────────────┤
      │  6. Packet          │                         │
      │<────────────────────┤                         │
      │                     │                         │


    PACOTES SUBSEQUENTES (Proactive Flow)
    ======================================

    Host A                Switch                 Controlador
      │                     │                         │
      │  1. Packet-Out      │                         │
      ├────────────────────>│                         │
      │                     │                         │
      │                2. Match Flow                  │
      │                   (local)                     │
      │                     │                         │
      │  3. Packet          │                         │
      │<────────────────────┤                         │
      │                     │                         │
      │  (No controller     │                         │
      │   interaction!)     │                         │
```

---

## 4. TOPOLOGIA DE REFERÊNCIA

```
┌────────────────────────────────────────────────────────────────────────────────┐
│                          TOPOLOGIA COMPLETA DE TESTES                          │
└────────────────────────────────────────────────────────────────────────────────┘

                             ┌───────────────────┐
                             │   CONTROLADOR     │
                             │   SDN (Python)    │
                             │   192.168.100.1   │
                             └─────────┬─────────┘
                                       │ OpenFlow (TCP 6653)
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
         ┌──────────▼─────────┐ ┌─────▼───────┐ ┌───────▼────────┐
         │      Switch 1      │ │  Switch 2   │ │   Switch 3     │
         │  VLAN 10,20,30,40  │ │  VLAN 10,20 │ │  VLAN 30,40    │
         │   (OpenWRT #1)     │ │ (OpenWRT#2) │ │  (OpenWRT #3)  │
         └──────────┬─────────┘ └─────┬───────┘ └───────┬────────┘
                    │                 │                  │
         ┌──────────┼─────────────────┼──────────────────┼──────────┐
         │          │                 │                  │          │
    ┌────▼───┐ ┌───▼────┐       ┌───▼────┐        ┌────▼───┐ ┌───▼────┐
    │ Host 1 │ │ Host 2 │       │ Host 3 │        │ Host 4 │ │ Host 5 │
    │VLAN 10 │ │VLAN 20 │       │VLAN 10 │        │VLAN 30 │ │VLAN 40 │
    │10.0.1.1│ │10.0.2.1│       │10.0.1.2│        │10.0.3.1│ │10.0.4.1│
    └────────┘ └────────┘       └────────┘        └────────┘ └────────┘


    ┌─────────────────────────────────────────────────────────────────────┐
    │                     TOPOLOGIA DE ALTA DISPONIBILIDADE               │
    └─────────────────────────────────────────────────────────────────────┘

                                ┌──────────────┐
                                │ Controlador  │
                                └──────┬───────┘
                                       │
                    ┌──────────────────┼──────────────────┐
                    │                  │                  │
              ┌─────▼─────┐      ┌────▼─────┐      ┌────▼─────┐
              │  Switch 1 │──────│ Switch 2 │──────│ Switch 3 │
              └─────┬─────┘      └────┬─────┘      └────┬─────┘
                    │    ╲            │            ╱     │
                    │      ╲          │          ╱       │
                    │        ╲        │        ╱         │
                    │          ╲      │      ╱           │
                    │            ╲    │    ╱             │
                    │              ╲  │  ╱               │
              ┌─────▼─────┐      ┌────▼─────┐      ┌────▼─────┐
              │  Switch 4 │──────│ Switch 5 │──────│ Switch 6 │
              └─────┬─────┘      └────┬─────┘      └────┬─────┘
                    │                 │                  │
              ┌─────▼─────┐      ┌────▼─────┐      ┌────▼─────┐
              │  Host 1   │      │  Host 2  │      │  Host 3  │
              └───────────┘      └──────────┘      └──────────┘

    Características:
    - Múltiplos caminhos redundantes
    - ECMP entre Switch 1-4, 2-5, 3-6
    - Fast failover configurado
    - BFD para detecção rápida de falhas


    ┌─────────────────────────────────────────────────────────────────────┐
    │                   TOPOLOGIA DE LOAD BALANCING                       │
    └─────────────────────────────────────────────────────────────────────┘

              ┌──────────┐           ┌──────────┐           ┌──────────┐
              │ Client 1 │           │ Client 2 │           │ Client 3 │
              └─────┬────┘           └─────┬────┘           └─────┬────┘
                    │                      │                      │
                    └──────────────────────┼──────────────────────┘
                                           │
                                     ┌─────▼─────┐
                                     │  Switch   │
                                     │  (Load    │
                                     │ Balancer) │
                                     └─────┬─────┘
                                           │
                        ┌──────────────────┼──────────────────┐
                        │                  │                  │
                  ┌─────▼─────┐      ┌────▼─────┐      ┌────▼─────┐
                  │ Backend 1 │      │Backend 2 │      │Backend 3 │
                  │  (Web)    │      │  (Web)   │      │  (Web)   │
                  │10.0.5.101 │      │10.0.5.102│      │10.0.5.103│
                  └───────────┘      └──────────┘      └──────────┘

    VIP: 10.0.5.100 (Virtual IP)
    Algoritmos: Round-Robin, Least Connections, Weighted
```

---

## 5. PIPELINE DE DESENVOLVIMENTO

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    CICLO DE DESENVOLVIMENTO DE MÓDULO                       │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌────────────┐
    │  1. DESIGN │  - Especificar funcionalidade
    │            │  - Definir APIs
    │            │  - Identificar dependências
    └──────┬─────┘
           │
           ▼
    ┌────────────┐
    │2. IMPLEMENT│  - Desenvolver em Python
    │ (Mininet)  │  - Seguir PEP 8
    │            │  - Documentar com docstrings
    └──────┬─────┘
           │
           ▼
    ┌────────────┐
    │  3. TEST   │  - Testes unitários (pytest)
    │ (Automated)│  - Testes de integração
    │            │  - Testes de performance
    └──────┬─────┘
           │
           ▼
    ┌────────────┐
    │ 4. VALIDATE│  - Testar em topologia complexa
    │ (Mininet)  │  - Medir métricas (throughput, latência)
    │            │  - Stress testing
    └──────┬─────┘
           │
           ▼
    ┌────────────┐
    │  5. PORT   │  - Adaptar para OpenWRT
    │ (OpenWRT)  │  - Otimizar para recursos limitados
    │            │  - Reescrever partes críticas em C (se necessário)
    └──────┬─────┘
           │
           ▼
    ┌────────────┐
    │ 6. DEPLOY  │  - Instalar em hardware real
    │ (Hardware) │  - Configurar parâmetros
    │            │  - Testes iniciais
    └──────┬─────┘
           │
           ▼
    ┌────────────┐
    │ 7. MEASURE │  - Coletar métricas de performance
    │ (Benchmark)│  - Comparar com Mininet
    │            │  - Identificar limitações
    └──────┬─────┘
           │
           ▼
    ┌────────────┐
    │ 8. OPTIMIZE│  - Ajustar parâmetros
    │            │  - Resolver bottlenecks
    │            │  - Documentar trade-offs
    └──────┬─────┘
           │
           ▼
    ┌────────────┐
    │ 9. DOCUMENT│  - Atualizar docs
    │            │  - Exemplos de uso
    │            │  - Limitações conhecidas
    └────────────┘
```

---

## 6. ESTRUTURA DE CÓDIGO

```
sdn-low-cost-infrastructure/
│
├── controllers/                    # Módulos do controlador SDN
│   ├── core/                       # Núcleo do controlador
│   │   ├── __init__.py
│   │   ├── controller.py           # Classe base do controlador
│   │   ├── event_handler.py        # Tratamento de eventos OpenFlow
│   │   ├── flow_manager.py         # Gerenciamento de fluxos
│   │   ├── topology.py             # Descoberta de topologia
│   │   └── state_db.py             # Banco de dados de estado
│   │
│   ├── l2/                         # Camada 2
│   │   ├── learning.py             # L2 learning switch
│   │   └── mac_table.py            # Tabela de endereços MAC
│   │
│   ├── l3/                         # Camada 3
│   │   ├── routing.py              # Roteamento L3
│   │   ├── arp_handler.py          # Resolução ARP
│   │   └── routing_table.py        # Tabela de rotas
│   │
│   ├── vlan/                       # VLANs
│   │   ├── manager.py              # Gerenciamento de VLANs
│   │   └── api.py                  # API REST para VLANs
│   │
│   ├── qos/                        # Quality of Service
│   │   ├── classifier.py           # Classificação de tráfego
│   │   ├── queues.py               # Gerenciamento de filas
│   │   └── shaper.py               # Traffic shaping
│   │
│   ├── ha/                         # Alta disponibilidade
│   │   ├── load_balancer.py        # Load balancing
│   │   ├── failover.py             # Failover management
│   │   └── ecmp.py                 # ECMP routing
│   │
│   ├── security/                   # Segurança
│   │   ├── firewall_stateless.py  # Firewall stateless
│   │   ├── firewall_stateful.py   # Firewall stateful
│   │   ├── ddos_protection.py     # Proteção DDoS
│   │   └── port_security.py       # Port security
│   │
│   └── advanced/                   # Recursos avançados
│       ├── fast_failover.py       # Fast failover groups
│       ├── multicast.py           # Multicast support
│       └── slicing.py             # Network slicing
│
├── monitoring/                     # Sistema de monitoramento
│   ├── stats_collector.py         # Coleta de estatísticas
│   ├── flow_exporter.py           # Exportação sFlow/NetFlow
│   ├── traffic_analyzer.py        # Análise de tráfego
│   ├── alerts.py                  # Sistema de alertas
│   └── dashboard/                 # Dashboard web
│       ├── backend/               # Backend (Flask/FastAPI)
│       │   ├── app.py
│       │   ├── api.py
│       │   └── websocket.py
│       └── frontend/              # Frontend (React/Vue)
│           ├── src/
│           └── public/
│
├── tests/                          # Testes automatizados
│   ├── unit/                       # Testes unitários
│   │   ├── test_l2_learning.py
│   │   ├── test_l3_routing.py
│   │   ├── test_qos.py
│   │   └── ...
│   ├── integration/                # Testes de integração
│   │   ├── test_end_to_end.py
│   │   └── test_modules.py
│   └── performance/                # Testes de performance
│       ├── benchmark_throughput.py
│       └── benchmark_latency.py
│
├── topologies/                     # Topologias Mininet
│   ├── basic.py                    # Topologia básica
│   ├── ha_test.py                  # Topologia HA
│   ├── security_test.py            # Topologia segurança
│   └── full_topology.py            # Topologia completa
│
├── openwrt/                        # Scripts e configs OpenWRT
│   ├── setup/                      # Scripts de instalação
│   │   ├── install_ovs.sh          # Instalar Open vSwitch
│   │   └── configure_interfaces.sh # Configurar interfaces
│   ├── configs/                    # Arquivos de configuração
│   │   ├── network
│   │   ├── openvswitch
│   │   └── firewall
│   └── optimization/               # Otimizações específicas
│       └── performance_tuning.sh
│
├── benchmarks/                     # Scripts de benchmark
│   ├── run_throughput.sh
│   ├── run_latency.sh
│   ├── run_failover.sh
│   └── compare_mininet_openwrt.py
│
├── docs/                           # Documentação
│   ├── architecture.md
│   ├── development_guide.md
│   ├── deployment_guide.md
│   ├── api_reference.md
│   └── openwrt_setup.md
│
├── scripts/                        # Scripts utilitários
│   ├── start_controller.sh
│   ├── start_mininet.sh
│   ├── deploy_to_openwrt.sh
│   └── run_tests.sh
│
├── configs/                        # Arquivos de configuração
│   ├── controller.yaml             # Config do controlador
│   ├── logging.yaml                # Config de logs
│   └── monitoring.yaml             # Config de monitoramento
│
├── requirements.txt                # Dependências Python
├── setup.py                        # Setup do projeto
├── README.md                       # README principal
├── CLAUDE.md                       # Guia para Claude Code
├── PLANO_IMPLEMENTACAO.md          # Este plano
└── MAPA_MENTAL.md                  # Este mapa mental
```

---

## 7. FLUXO DE DADOS - CENÁRIOS ESPECÍFICOS

### Cenário 1: Ping entre Hosts (L2)
```
Host A (h1)                      Switch (s1)                    Controlador
10.0.1.1                        OpenFlow                       SDN App
   │                               │                               │
   │  ICMP Echo Request            │                               │
   │  dst: 10.0.1.2                │                               │
   ├──────────────────────────────>│                               │
   │                               │  Packet-In                    │
   │                               │  (no flow match)              │
   │                               ├──────────────────────────────>│
   │                               │                               │
   │                               │                          [L2 Learning]
   │                               │                          - Learn MAC(h1)
   │                               │                          - Check MAC(h2)
   │                               │                          - Not found
   │                               │                          - Action: FLOOD
   │                               │                               │
   │                               │  Flow-Mod                     │
   │                               │  Match: src=MAC(h1)           │
   │                               │  Action: Forward to port      │
   │                               │<──────────────────────────────┤
   │                               │                               │
   │                               │  Packet-Out                   │
   │                               │  Action: FLOOD                │
   │                               │<──────────────────────────────┤
   │                               │                               │
   │                               │  (broadcast to all ports)     │
   │                               ├──────────────────────────────>│
   │                                                                │
                                                              Host B (h2)
                                                              10.0.1.2
                                                                 │
                                   ICMP Echo Request              │
                                   dst: 10.0.1.2                  │
                                   ───────────────────────────────>│
                                                                 │
                                   ICMP Echo Reply                 │
                                   dst: 10.0.1.1                   │
                                   <───────────────────────────────┤
                                                                 │
                                  [Controlador aprende MAC(h2)]
```

### Cenário 2: HTTP Request com Firewall
```
Client                         Switch                    Firewall Module        Web Server
  │                              │                              │                    │
  │  TCP SYN                     │                              │                    │
  │  dst: 10.0.2.100:80          │                              │                    │
  ├─────────────────────────────>│                              │                    │
  │                              │  Packet-In                   │                    │
  │                              ├─────────────────────────────>│                    │
  │                              │                              │                    │
  │                              │                        [Check Rules]              │
  │                              │                        - Proto: TCP               │
  │                              │                        - Dst Port: 80             │
  │                              │                        - Action: ALLOW            │
  │                              │                              │                    │
  │                              │  Flow-Mod (ALLOW)            │                    │
  │                              │<─────────────────────────────┤                    │
  │                              │                              │                    │
  │                              │  TCP SYN                     │                    │
  │                              │                              │                    │
  │                              ├──────────────────────────────────────────────────>│
  │                              │                              │                    │
  │                              │  TCP SYN-ACK                 │                    │
  │                              │<──────────────────────────────────────────────────┤
  │  TCP SYN-ACK                 │                              │                    │
  │<─────────────────────────────┤                              │                    │
  │                              │                              │                    │
  │  (Connection established,    │                              │                    │
  │   subsequent packets match   │                              │                    │
  │   flow, no controller        │                              │                    │
  │   interaction)               │                              │                    │
```

### Cenário 3: Load Balancing
```
Client                         LB Switch               Backend 1      Backend 2      Backend 3
  │                              │                        │              │              │
  │  HTTP Request                │                        │              │              │
  │  dst: VIP (10.0.5.100)       │                        │              │              │
  ├─────────────────────────────>│                        │              │              │
  │                              │  Packet-In             │              │              │
  │                              │  (to Controller)       │              │              │
  │                              │                        │              │              │
  │                         [Load Balancer]               │              │              │
  │                         - Check backends health       │              │              │
  │                         - Algorithm: Round-Robin      │              │              │
  │                         - Select: Backend 1           │              │              │
  │                         - DNAT: VIP -> 10.0.5.101     │              │              │
  │                              │                        │              │              │
  │                              │  Flow-Mod              │              │              │
  │                              │  Match: dst=VIP        │              │              │
  │                              │  Action: DNAT+Forward  │              │              │
  │                              │                        │              │              │
  │                              │  HTTP Request          │              │              │
  │                              │  dst: 10.0.5.101       │              │              │
  │                              ├───────────────────────>│              │              │
  │                              │                        │              │              │
  │                              │  HTTP Response         │              │              │
  │                              │  src: 10.0.5.101       │              │              │
  │                              │<───────────────────────┤              │              │
  │  HTTP Response               │                        │              │              │
  │  src: VIP (SNAT)             │                        │              │              │
  │<─────────────────────────────┤                        │              │              │
  │                              │                        │              │              │
  │  (Next request goes to       │                        │              │              │
  │   Backend 2 per RR)          │                        │              │              │
```

---

## 8. MÉTRICAS E COMPARAÇÕES

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    MÉTRICAS DE VALIDAÇÃO E COMPARAÇÃO                        │
└──────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────────────┐
    │                  THROUGHPUT COMPARISON                      │
    └─────────────────────────────────────────────────────────────┘

    Scenario              Mininet (Mbps)    OpenWRT (Mbps)    Difference
    ─────────────────────────────────────────────────────────────────────
    L2 Forwarding              10000              95            -99.05%
    L3 Routing                  9500              78            -99.18%
    With QoS                    9000              65            -99.28%
    With Firewall               8500              58            -99.32%
    All Modules Active          7500              45            -99.40%


    ┌─────────────────────────────────────────────────────────────┐
    │                    LATENCY COMPARISON                       │
    └─────────────────────────────────────────────────────────────┘

    Scenario              Mininet (ms)      OpenWRT (ms)      Difference
    ─────────────────────────────────────────────────────────────────────
    Baseline                    0.1              2.5            +2400%
    First Packet (Reactive)     15              180             +1100%
    Subsequent (Proactive)      0.2              3.8            +1800%
    Under Load                  1.5              12              +700%


    ┌─────────────────────────────────────────────────────────────┐
    │                  CONVERGENCE TIME COMPARISON                │
    └─────────────────────────────────────────────────────────────┘

    Event                 Mininet (ms)      OpenWRT (ms)      Difference
    ─────────────────────────────────────────────────────────────────────
    Link Failure               250              850             +240%
    Switch Failure             500             1500             +200%
    Fast Failover               30               45              +50%
    ECMP Reconvergence         150              600             +300%


    ┌─────────────────────────────────────────────────────────────┐
    │                    RESOURCE UTILIZATION                     │
    └─────────────────────────────────────────────────────────────┘

    Resource              Mininet           OpenWRT           Notes
    ─────────────────────────────────────────────────────────────────────
    Flow Table Size         16384              1024           Hardware limit
    Memory (Controller)     2 GB              128 MB          Embedded device
    CPU (avg load)           5%                75%            Single core
    CPU (peak load)         15%                95%            During failover
```

---

## 9. DEPENDÊNCIAS E INTEGRAÇÕES

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                    STACK TECNOLÓGICO E DEPENDÊNCIAS                          │
└──────────────────────────────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────┐
    │              CONTROLADOR SDN                        │
    ├─────────────────────────────────────────────────────┤
    │  Python 3.8+                                        │
    │  ├── ryu (SDN Framework)                            │
    │  ├── eventlet (Async I/O)                           │
    │  ├── webob (HTTP handling)                          │
    │  └── netaddr (IP/MAC manipulation)                  │
    │                                                     │
    │  API REST                                           │
    │  ├── Flask ou FastAPI                               │
    │  ├── Flask-CORS                                     │
    │  └── Flask-SocketIO (WebSocket)                     │
    │                                                     │
    │  Database                                           │
    │  ├── Redis (state, caching)                         │
    │  └── SQLite (persistent config)                     │
    └─────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────┐
    │              SWITCH (OPENWRT)                       │
    ├─────────────────────────────────────────────────────┤
    │  OpenWRT 22.03+                                     │
    │  ├── Open vSwitch 2.17+                             │
    │  ├── Kernel OpenFlow module                         │
    │  └── ovsdb-server                                   │
    │                                                     │
    │  Network Tools                                      │
    │  ├── tcpdump                                        │
    │  ├── iperf3                                         │
    │  └── hping3                                         │
    └─────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────┐
    │            MONITORAMENTO                            │
    ├─────────────────────────────────────────────────────┤
    │  Time Series DB                                     │
    │  ├── InfluxDB 2.x                                   │
    │  └── Telegraf (collector)                           │
    │                                                     │
    │  Visualização                                       │
    │  ├── Grafana                                        │
    │  └── Custom Dashboard (React/Vue)                   │
    │                                                     │
    │  Flow Analysis                                      │
    │  ├── pmacct (sFlow/NetFlow collector)               │
    │  └── nfdump (analysis)                              │
    └─────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────┐
    │              TESTING                                │
    ├─────────────────────────────────────────────────────┤
    │  Mininet 2.3+                                       │
    │  pytest                                             │
    │  pytest-cov (coverage)                              │
    │  mock                                               │
    │  iperf3, hping3, tcpdump                            │
    └─────────────────────────────────────────────────────┘

    ┌─────────────────────────────────────────────────────┐
    │              DEVELOPMENT TOOLS                      │
    ├─────────────────────────────────────────────────────┤
    │  Git                                                │
    │  pylint, flake8 (linting)                           │
    │  black (formatting)                                 │
    │  mypy (type checking)                               │
    │  sphinx (documentation)                             │
    └─────────────────────────────────────────────────────┘
```

---

## 10. ROADMAP VISUAL

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                         CRONOGRAMA VISUAL (22 SEMANAS)                       │
└──────────────────────────────────────────────────────────────────────────────┘

Semana 1-2   [████████] PREPARAÇÃO
             └─ Setup ambiente, hardware, topologias

Semana 3-4   [████████] FUNDAMENTOS SDN
             └─ L2 learning, análise de fluxos

Semana 5-6   [████████] ROTEAMENTO
             └─ L3 routing, VLANs, segmentação

Semana 7-8   [████████] QoS
             └─ QoS básico, traffic shaping

Semana 9-10  [████████] ALTA DISPONIBILIDADE
             └─ Load balancing, failover, ECMP

Semana 11-13 [████████████] SEGURANÇA
             └─ Firewalls, DDoS, port security

Semana 14-15 [████████] MONITORAMENTO
             └─ Stats, sFlow, dashboard

Semana 16-17 [████████] RECURSOS AVANÇADOS
             └─ Fast failover, multicast, slicing

Semana 18-20 [████████████] VALIDAÇÃO OPENWRT
             └─ Deploy hardware, testes, comparações

Semana 21-22 [████████] DOCUMENTAÇÃO
             └─ Docs, trabalho escrito, apresentação

════════════════════════════════════════════════════════════════════════════════
Legenda:
[████] Implementação    [████] Testes    [████] Validação    [████] Docs
```

---

**Última atualização:** 2025-10-15
**Versão:** 1.0
**Autor:** Felipe Osmar de Aviz
