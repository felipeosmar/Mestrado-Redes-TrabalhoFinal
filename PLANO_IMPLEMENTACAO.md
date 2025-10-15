# PLANO DE IMPLEMENTAÇÃO
## Infraestrutura SDN Programável em Hardware de Baixo Custo com OpenFlow

---

## VISÃO GERAL DO PROJETO

**Objetivo:** Implementar uma infraestrutura SDN completa utilizando OpenFlow em hardware de baixo custo (OpenWRT), validando a viabilidade técnica através de comparação entre ambiente simulado (Mininet) e hardware real.

**Metodologia:** Desenvolvimento incremental, onde cada módulo é primeiro implementado e testado em Mininet, depois adaptado e validado em hardware OpenWRT.

**Linguagens:** Python (controlador principal) e C (otimizações críticas de performance)

**Hardware Alvo:** Roteadores compatíveis com OpenWRT (TP-Link, Ubiquiti)

---

## FASE 1: PREPARAÇÃO DO AMBIENTE (Semana 1-2)

### 1.1. Ambiente de Desenvolvimento
- [ ] Instalar Mininet para simulação
- [ ] Configurar Python 3.8+ com ambiente virtual
- [ ] Instalar controlador SDN (Ryu recomendado)
- [ ] Configurar ferramentas de teste (iperf3, hping3, tcpdump, wireshark)
- [ ] Preparar ambiente de desenvolvimento C (gcc, make)

### 1.2. Preparação do Hardware
- [ ] Adquirir roteadores compatíveis com OpenWRT (mínimo 2 unidades)
- [ ] Instalar OpenWRT nos dispositivos
- [ ] Instalar Open vSwitch no OpenWRT
- [ ] Configurar conectividade básica
- [ ] Documentar especificações do hardware (CPU, RAM, interfaces)

### 1.3. Infraestrutura de Teste
- [ ] Criar topologia base no Mininet (3 switches, 6 hosts)
- [ ] Configurar conectividade controlador-switch
- [ ] Preparar scripts de automação de testes
- [ ] Configurar sistema de logs centralizado

**Entregáveis:**
- Ambiente Mininet funcional
- Hardware OpenWRT preparado com Open vSwitch
- Topologia base documentada
- Scripts de teste automatizados

---

## FASE 2: FUNDAMENTOS SDN (Semana 3-4)

### 2.1. Switch Learning L2 (Mininet)
**Arquivo:** `controllers/l2_learning.py`

```python
# Implementar:
- Tabela de aprendizado MAC
- Lógica de flooding para MACs desconhecidos
- Instalação de regras de fluxo reativas
- Timeout de entradas (aging)
```

**Testes:**
- [ ] Ping entre hosts na mesma VLAN
- [ ] Verificar aprendizado de MACs
- [ ] Testar timeout de entradas
- [ ] Medir latência de primeiro pacote vs. pacotes subsequentes

### 2.2. Análise de Fluxos
**Arquivo:** `controllers/flow_analyzer.py`

```python
# Implementar:
- Coleta de estatísticas de fluxo (packet_count, byte_count)
- Identificação de top talkers
- Detecção de padrões de tráfego
- Exportação de dados para análise
```

**Testes:**
- [ ] Gerar tráfego com iperf3
- [ ] Coletar estatísticas de fluxo
- [ ] Identificar hosts com maior tráfego
- [ ] Exportar dados em formato JSON

### 2.3. Validação em OpenWRT
- [ ] Portar código L2 learning para OpenWRT
- [ ] Ajustar timeouts considerando recursos limitados
- [ ] Testar com tráfego real
- [ ] Comparar performance: Mininet vs OpenWRT
- [ ] Documentar limitações encontradas

**Entregáveis:**
- Controlador L2 funcional (Mininet + OpenWRT)
- Módulo de análise de fluxos
- Relatório comparativo de performance
- Documentação de APIs

---

## FASE 3: ROTEAMENTO E SEPARAÇÃO (Semana 5-6)

### 3.1. Roteamento L3 (Mininet)
**Arquivo:** `controllers/l3_routing.py`

```python
# Implementar:
- Tabela de roteamento estática/dinâmica
- ARP handling via controlador
- Encaminhamento inter-VLAN
- Suporte a múltiplos subnets
```

**Topologia de Teste:**
```
subnet 10.0.1.0/24 --- [S1] --- [S2] --- subnet 10.0.2.0/24
                         |        |
                       [S3] --- [S4]
                         |        |
                    subnet 10.0.3.0/24  subnet 10.0.4.0/24
```

**Testes:**
- [ ] Roteamento entre subnets
- [ ] ARP resolution via controlador
- [ ] Múltiplos caminhos (load balancing básico)
- [ ] Medição de throughput inter-subnet

### 3.2. VLANs e Segmentação
**Arquivo:** `controllers/vlan_manager.py`

```python
# Implementar:
- Criação/remoção de VLANs via API REST
- Isolamento de tráfego entre VLANs
- Trunk ports
- Access ports
- VLAN tagging/untagging
```

**Testes:**
- [ ] Criar 4 VLANs (10, 20, 30, 40)
- [ ] Verificar isolamento total entre VLANs
- [ ] Testar trunk ports
- [ ] Roteamento inter-VLAN via controlador

### 3.3. Validação em OpenWRT
- [ ] Implementar roteamento L3 em hardware
- [ ] Testar VLANs em switches reais
- [ ] Medir throughput de roteamento
- [ ] Comparar latência vs. Mininet

**Entregáveis:**
- Controlador L3 com suporte a VLANs
- API REST para gerenciamento de VLANs
- Testes automatizados
- Análise comparativa de performance

---

## FASE 4: QUALIDADE DE SERVIÇO (Semana 7-8)

### 4.1. QoS Básico (Mininet)
**Arquivo:** `controllers/qos_basic.py`

```python
# Implementar:
- Classificação de tráfego (DSCP, portas)
- Priorização de filas (queues)
- Marcação de pacotes
- Políticas por aplicação (HTTP, SSH, VoIP)
```

**Cenários de Teste:**
```
- Tráfego prioritário: VoIP (porta 5060), SSH (porta 22)
- Tráfego normal: HTTP (porta 80)
- Tráfego baixa prioridade: Torrent (portas 6881-6889)
```

**Testes:**
- [ ] Gerar tráfego misto (iperf3 + SSH + simulador VoIP)
- [ ] Verificar priorização em cenário de congestionamento
- [ ] Medir latência por classe de tráfego
- [ ] Medir jitter para tráfego VoIP simulado

### 4.2. Traffic Shaping
**Arquivo:** `controllers/traffic_shaper.py`

```python
# Implementar:
- Rate limiting por fluxo/host/VLAN
- Burst control
- Token bucket / Leaky bucket
- Policing vs. Shaping
```

**Testes:**
- [ ] Limitar host a 10 Mbps
- [ ] Limitar VLAN a 50 Mbps total
- [ ] Testar burst allowance
- [ ] Medir efetividade do shaping

### 4.3. Validação em OpenWRT
- [ ] Implementar QoS em hardware limitado
- [ ] Testar efetividade de rate limiting
- [ ] Medir overhead de QoS
- [ ] Documentar trade-offs de performance

**Entregáveis:**
- Módulo QoS completo
- Traffic shaper configurável via API
- Benchmarks de QoS
- Guia de configuração para casos de uso comuns

---

## FASE 5: ALTA DISPONIBILIDADE (Semana 9-10)

### 5.1. Load Balancing
**Arquivo:** `controllers/load_balancer.py`

```python
# Implementar:
- Round-robin
- Least connections
- Weighted distribution
- Health checking de backends
```

**Topologia:**
```
        [Cliente] --- [Switch] --- [LB]
                                    |
                    +---------------+---------------+
                    |               |               |
                [Server1]       [Server2]       [Server3]
```

**Testes:**
- [ ] Distribuir requisições HTTP entre 3 servidores
- [ ] Verificar distribuição uniforme (round-robin)
- [ ] Testar failover de servidor inativo
- [ ] Medir throughput agregado

### 5.2. Failover e Redundância
**Arquivo:** `controllers/failover.py`

```python
# Implementar:
- Detecção de falhas (LLDP, BFD)
- Recálculo de caminhos
- Backup paths (primary/secondary)
- Convergência rápida (<1s)
```

**Testes:**
- [ ] Desconectar link primário, verificar failover
- [ ] Medir tempo de convergência
- [ ] Testar reconvergência ao restaurar link
- [ ] Simular falha de switch completo

### 5.3. ECMP (Equal-Cost Multi-Path)
**Arquivo:** `controllers/ecmp.py`

```python
# Implementar:
- Detecção de caminhos de custo igual
- Hashing de fluxos (src/dst IP/port)
- Balanceamento de carga entre caminhos
- Evitar reordenação de pacotes
```

**Topologia:**
```
        [S1] --- [S2]
        /  \     /  \
    [H1]    \   /   [H2]
             [S3]
```

**Testes:**
- [ ] Gerar 10 fluxos TCP simultâneos
- [ ] Verificar distribuição entre caminhos
- [ ] Medir throughput agregado vs. single path
- [ ] Testar persistência de fluxo (mesmo caminho)

### 5.4. Validação em OpenWRT
- [ ] Implementar load balancing em hardware
- [ ] Testar failover com switches reais
- [ ] Medir tempo de convergência real
- [ ] Comparar ECMP: simulação vs. hardware

**Entregáveis:**
- Controlador com suporte a HA completo
- Documentação de tempos de convergência
- Scripts de teste de failover
- Análise de viabilidade em hardware limitado

---

## FASE 6: SEGURANÇA (Semana 11-13)

### 6.1. Firewall Stateless
**Arquivo:** `controllers/firewall_stateless.py`

```python
# Implementar:
- Regras baseadas em 5-tupla (src_ip, dst_ip, proto, src_port, dst_port)
- Allow/Deny lists
- Logging de pacotes bloqueados
- API REST para gerenciamento de regras
```

**Testes:**
- [ ] Bloquear acesso SSH de subnet específico
- [ ] Permitir apenas HTTP/HTTPS para internet
- [ ] Bloquear ping (ICMP) entre VLANs
- [ ] Verificar logging de tentativas bloqueadas

### 6.2. Firewall Stateful
**Arquivo:** `controllers/firewall_stateful.py`

```python
# Implementar:
- Rastreamento de conexões TCP (SYN/ACK/FIN)
- Tabela de conexões ativas
- Regras de resposta automática (related/established)
- Timeout de conexões inativas
```

**Testes:**
- [ ] Permitir tráfego iniciado internamente, bloquear externo
- [ ] Testar rastreamento de conexões TCP
- [ ] Verificar timeout de conexões
- [ ] Medir overhead de rastreamento de estado

### 6.3. Proteção contra DDoS
**Arquivo:** `controllers/ddos_protection.py`

```python
# Implementar:
- Rate limiting por source IP
- Detecção de SYN flood
- Detecção de UDP flood
- Blacklist automático de IPs maliciosos
- Whitelist de IPs confiáveis
```

**Testes:**
- [ ] Simular SYN flood com hping3
- [ ] Simular UDP flood
- [ ] Verificar bloqueio automático
- [ ] Testar whitelist (IPs não bloqueados)
- [ ] Medir impacto no tráfego legítimo

### 6.4. Port Security
**Arquivo:** `controllers/port_security.py`

```python
# Implementar:
- MAC address binding (port-to-MAC)
- Limitação de MACs por porta
- Proteção contra MAC spoofing
- Shutdown de portas em violação
```

**Testes:**
- [ ] Configurar máximo 2 MACs por porta
- [ ] Testar violação com 3° MAC
- [ ] Verificar shutdown de porta
- [ ] Testar recuperação manual de porta

### 6.5. Validação em OpenWRT
- [ ] Implementar firewalls em hardware
- [ ] Testar proteção DDoS com recursos limitados
- [ ] Medir impacto de segurança na performance
- [ ] Avaliar viabilidade de firewall stateful

**Entregáveis:**
- Conjunto completo de módulos de segurança
- API REST para gerenciamento de políticas
- Suite de testes de segurança
- Relatório de impacto de performance
- Guia de configuração de segurança

---

## FASE 7: MONITORAMENTO E TELEMETRIA (Semana 14-15)

### 7.1. Coleta de Estatísticas
**Arquivo:** `monitoring/stats_collector.py`

```python
# Implementar:
- Coleta periódica de estatísticas de portas
- Coleta de estatísticas de fluxos
- Coleta de estatísticas de filas
- Armazenamento em time-series database (InfluxDB)
```

**Métricas:**
- Bytes/packets enviados/recebidos por porta
- Erros, drops, colisões
- Utilização de portas (%)
- Top N fluxos por volume

### 7.2. sFlow/NetFlow
**Arquivo:** `monitoring/flow_exporter.py`

```python
# Implementar:
- Exportação de dados no formato sFlow/NetFlow
- Sampling configurável
- Envio para coletor externo
- Integração com ferramentas de análise (nfdump, pmacct)
```

**Testes:**
- [ ] Configurar exportação sFlow
- [ ] Coletar dados em coletor externo
- [ ] Analisar top talkers
- [ ] Analisar protocolos mais utilizados

### 7.3. Análise de Tráfego
**Arquivo:** `monitoring/traffic_analyzer.py`

```python
# Implementar:
- Detecção de anomalias (picos de tráfego)
- Análise de padrões temporais
- Alertas configuráveis
- Geração de relatórios automáticos
```

**Funcionalidades:**
- Baseline de tráfego normal
- Detecção de desvios > 3 sigma
- Alertas via email/webhook
- Gráficos de tendências

### 7.4. Dashboard em Tempo Real
**Arquivo:** `monitoring/dashboard/`

**Stack Tecnológica:**
- Backend: Flask/FastAPI
- Frontend: React ou Vue.js
- Visualização: D3.js ou Chart.js
- Real-time: WebSocket

**Páginas:**
- Overview (topologia, status de switches)
- Tráfego (gráficos de throughput)
- Segurança (tentativas bloqueadas, alertas)
- Performance (latência, packet loss)
- Configuração (regras, políticas)

**Testes:**
- [ ] Visualizar topologia em tempo real
- [ ] Gráficos de tráfego atualizando a cada 5s
- [ ] Alertas visuais de anomalias
- [ ] Interface de gerenciamento de regras

### 7.5. Validação em OpenWRT
- [ ] Implementar coleta eficiente em hardware limitado
- [ ] Otimizar frequência de polling
- [ ] Testar exportação sFlow
- [ ] Medir overhead de monitoramento

**Entregáveis:**
- Sistema de monitoramento completo
- Dashboard web funcional
- Integração com ferramentas externas (InfluxDB, Grafana)
- Documentação de APIs de monitoramento
- Guia de configuração de alertas

---

## FASE 8: RECURSOS AVANÇADOS (Semana 16-17)

### 8.1. Fast Failover Groups
**Arquivo:** `controllers/fast_failover.py`

```python
# Implementar:
- Group tables do OpenFlow 1.3+
- Watch ports para detecção rápida
- Failover em hardware (sem controlador)
- Backup chains (primary -> secondary -> tertiary)
```

**Testes:**
- [ ] Configurar grupo com 2 buckets (primary/backup)
- [ ] Desconectar porta primária
- [ ] Medir tempo de failover (< 50ms esperado)
- [ ] Comparar com failover via controlador

### 8.2. Multicast
**Arquivo:** `controllers/multicast.py`

```python
# Implementar:
- IGMP snooping
- Group tables para multicast
- Registro de hosts em grupos multicast
- Encaminhamento eficiente (sem flooding)
```

**Topologia:**
```
[Servidor Streaming] --- [S1] --- [S2] --- [Cliente1]
                          |        |
                         [S3]    [Cliente2]
                          |
                       [Cliente3]
```

**Testes:**
- [ ] Transmitir stream multicast (239.1.1.1)
- [ ] Verificar recebimento apenas por membros do grupo
- [ ] Testar join/leave de hosts
- [ ] Medir eficiência (sem cópias desnecessárias)

### 8.3. Network Slicing
**Arquivo:** `controllers/network_slicing.py`

```python
# Implementar:
- Isolamento de recursos por slice
- Garantias de bandwidth por slice
- QoS diferenciada por slice
- Gestão de múltiplos tenants
```

**Slices Exemplo:**
- Slice 1: IoT (baixa prioridade, 10 Mbps)
- Slice 2: Corporativo (média prioridade, 50 Mbps)
- Slice 3: Crítico (alta prioridade, 100 Mbps)

**Testes:**
- [ ] Criar 3 slices com políticas distintas
- [ ] Verificar isolamento de tráfego
- [ ] Testar garantias de bandwidth
- [ ] Validar QoS por slice

### 8.4. Validação em OpenWRT
- [ ] Testar fast failover em hardware
- [ ] Implementar multicast básico
- [ ] Avaliar viabilidade de network slicing
- [ ] Documentar limitações de hardware

**Entregáveis:**
- Módulos de recursos avançados
- Benchmarks de fast failover
- Implementação de multicast funcional
- Prova de conceito de network slicing
- Análise de viabilidade em hardware limitado

---

## FASE 9: VALIDAÇÃO COMPLETA EM OPENWRT (Semana 18-20)

### 9.1. Preparação do Hardware
**Documentação:** `docs/hardware_setup.md`

#### 9.1.1. Adaptações para Hardware Real
- [ ] Documentar especificações exatas do hardware usado
- [ ] Listar limitações identificadas (CPU, RAM, tabela de fluxos)
- [ ] Documentar otimizações implementadas
- [ ] Criar guia de instalação passo a passo

#### 9.1.2. Configuração de Interfaces
```bash
# Documentar configurações:
- Mapeamento de interfaces físicas
- Configuração de bridges
- Configuração de VLANs em hardware
- Configuração de Open vSwitch
```

#### 9.1.3. Conexão Controlador-Switch
- [ ] Configurar conexão OpenFlow (TCP/TLS)
- [ ] Testar conectividade
- [ ] Implementar reconexão automática
- [ ] Documentar troubleshooting comum

### 9.2. Testes de Performance

#### 9.2.1. Throughput
**Ferramenta:** iperf3

**Testes:**
```bash
# L2 forwarding (sem controlador)
# L2 forwarding (com controlador, reactive)
# L2 forwarding (com controlador, proactive)
# L3 routing
# Com QoS
# Com firewall
# Com todos os módulos ativos
```

**Métricas:**
- [ ] Throughput máximo (Mbps)
- [ ] Throughput médio sob carga
- [ ] Throughput com packet sizes variados (64, 512, 1500 bytes)

#### 9.2.2. Latência
**Ferramenta:** ping, hping3

**Testes:**
- [ ] Latência baseline (sem SDN)
- [ ] Latência com SDN (reactive)
- [ ] Latência com SDN (proactive)
- [ ] Latência sob carga
- [ ] Latência com módulos de segurança ativos

**Métricas:**
- Min/Avg/Max latency
- Standard deviation
- Percentis (50th, 95th, 99th)

#### 9.2.3. Jitter
**Ferramenta:** iperf3 UDP mode

**Testes:**
- [ ] Jitter em cenário sem carga
- [ ] Jitter sob carga pesada
- [ ] Jitter com QoS ativo
- [ ] Jitter em diferentes VLANs

#### 9.2.4. Packet Loss
**Ferramenta:** iperf3, hping3

**Testes:**
- [ ] Packet loss em throughput máximo
- [ ] Packet loss com burst traffic
- [ ] Packet loss com todos os módulos ativos
- [ ] Packet loss durante failover

#### 9.2.5. Convergência
**Metodologia:**
- Gerar tráfego constante (1 pkt/s ICMP)
- Provocar evento (desconectar link, desligar switch)
- Contar pacotes perdidos
- Calcular tempo de convergência

**Cenários:**
- [ ] Convergência de link failure
- [ ] Convergência de switch failure
- [ ] Convergência de fast failover
- [ ] Convergência de ECMP

### 9.3. Comparação Mininet vs OpenWRT

#### 9.3.1. Métricas de Performance
**Tabela Comparativa:**

| Métrica | Mininet | OpenWRT | Diferença (%) |
|---------|---------|---------|---------------|
| Throughput L2 (Mbps) | | | |
| Throughput L3 (Mbps) | | | |
| Latência média (ms) | | | |
| Jitter (ms) | | | |
| Packet loss (%) | | | |
| Convergência (ms) | | | |
| Flow table size (max) | | | |
| Memória utilizada (MB) | | | |
| CPU utilização (%) | | | |

#### 9.3.2. Comportamento Real vs Simulado
- [ ] Documentar comportamentos divergentes
- [ ] Analisar causas de diferenças
- [ ] Identificar otimizações específicas para hardware
- [ ] Documentar bugs/limitações encontrados

#### 9.3.3. Limitações Identificadas
**Categorias:**
- Limitações de hardware (CPU, RAM, portas)
- Limitações de software (kernel, Open vSwitch)
- Limitações de protocolo (OpenFlow version support)
- Limitações de escala (número de fluxos, throughput)

#### 9.3.4. Análise Crítica
**Perguntas a responder:**
- SDN em hardware de baixo custo é viável para produção?
- Quais casos de uso são viáveis?
- Quais não são viáveis?
- Que tipo de ambiente se beneficiaria desta solução?
- Quais melhorias futuras são necessárias?

**Entregáveis:**
- Sistema completo funcionando em OpenWRT
- Relatório completo de performance
- Comparação detalhada Mininet vs OpenWRT
- Guia de deployment em hardware real
- Recomendações para uso em produção
- Lista de limitações e workarounds

---

## FASE 10: DOCUMENTAÇÃO E FINALIZAÇÃO (Semana 21-22)

### 10.1. Documentação Técnica

#### Arquitetura
**Arquivo:** `docs/architecture.md`
- Diagrama de componentes
- Fluxo de dados
- APIs entre módulos
- Decisões de design

#### Guias de Desenvolvimento
**Arquivo:** `docs/development_guide.md`
- Setup de ambiente
- Estrutura de código
- Como adicionar novos módulos
- Como escrever testes

#### Guia de Deployment
**Arquivo:** `docs/deployment_guide.md`
- Instalação em Mininet
- Instalação em OpenWRT
- Configuração de produção
- Troubleshooting

#### API Reference
**Arquivo:** `docs/api_reference.md`
- API REST completa
- Exemplos de uso
- Códigos de erro
- Rate limits

### 10.2. Trabalho Acadêmico

**Estrutura:**

1. **Introdução**
   - Contextualização de SDN
   - Problema de custo de equipamentos
   - Objetivos do trabalho

2. **Fundamentação Teórica**
   - SDN e OpenFlow
   - Hardware de baixo custo
   - Trabalhos relacionados

3. **Metodologia**
   - Ferramentas utilizadas
   - Processo de desenvolvimento
   - Métricas de avaliação

4. **Implementação**
   - Arquitetura do sistema
   - Módulos desenvolvidos
   - Decisões de design

5. **Validação e Resultados**
   - Testes em Mininet
   - Testes em OpenWRT
   - Comparação de performance
   - Análise de viabilidade

6. **Conclusões**
   - Objetivos alcançados
   - Limitações identificadas
   - Trabalhos futuros

7. **Referências**

### 10.3. Apresentação

**Slides (30-40 slides):**
- Introdução e motivação (5 slides)
- Arquitetura implementada (8 slides)
- Demonstração de funcionalidades (10 slides)
- Resultados e métricas (10 slides)
- Conclusões (5 slides)

**Demo ao vivo:**
- Dashboard em funcionamento
- Failover em tempo real
- Gráficos de monitoramento

### 10.4. Código Fonte

**Organização:**
```
/
├── controllers/          # Módulos do controlador
│   ├── l2_learning.py
│   ├── l3_routing.py
│   ├── qos_basic.py
│   ├── load_balancer.py
│   ├── firewall_stateful.py
│   └── ...
├── monitoring/           # Sistema de monitoramento
│   ├── stats_collector.py
│   ├── flow_exporter.py
│   └── dashboard/
├── tests/                # Testes automatizados
│   ├── test_l2.py
│   ├── test_qos.py
│   └── ...
├── topologies/           # Topologias Mininet
│   ├── basic.py
│   ├── ha_test.py
│   └── ...
├── openwrt/              # Scripts e configs OpenWRT
│   ├── setup.sh
│   ├── configs/
│   └── ...
├── docs/                 # Documentação
├── benchmarks/           # Scripts de benchmark
└── README.md
```

**Checklist de qualidade:**
- [ ] Todos os módulos com docstrings
- [ ] Código segue PEP 8 (Python)
- [ ] Testes com cobertura > 80%
- [ ] README com instruções claras
- [ ] Licença definida
- [ ] Changelog mantido

**Entregáveis:**
- Documentação técnica completa
- Trabalho acadêmico escrito
- Apresentação preparada
- Código fonte organizado e documentado
- Scripts de demonstração

---

## CRONOGRAMA RESUMIDO

| Semana | Fase | Atividades Principais |
|--------|------|----------------------|
| 1-2 | Preparação | Setup ambiente, hardware, topologias |
| 3-4 | Fundamentos | L2 learning, análise de fluxos |
| 5-6 | Roteamento | L3 routing, VLANs |
| 7-8 | QoS | QoS básico, traffic shaping |
| 9-10 | Alta Disponibilidade | Load balancing, failover, ECMP |
| 11-13 | Segurança | Firewalls, DDoS protection, port security |
| 14-15 | Monitoramento | Coleta estatísticas, dashboard |
| 16-17 | Recursos Avançados | Fast failover, multicast, slicing |
| 18-20 | Validação OpenWRT | Testes completos em hardware real |
| 21-22 | Finalização | Documentação, trabalho escrito |

**Total: 22 semanas (~5.5 meses)**

---

## MÉTRICAS DE SUCESSO

### Técnicas
- ✅ Todos os 8 módulos principais implementados
- ✅ Funcionamento em Mininet com topologia complexa (>5 switches)
- ✅ Funcionamento em OpenWRT com pelo menos 3 módulos core
- ✅ Throughput em hardware > 50 Mbps
- ✅ Latência de failover < 1 segundo
- ✅ Dashboard funcional com dados em tempo real
- ✅ Testes automatizados com cobertura > 70%

### Acadêmicas
- ✅ Trabalho escrito completo (40-60 páginas)
- ✅ Apresentação preparada (30-40 slides)
- ✅ Comparação quantitativa Mininet vs OpenWRT
- ✅ Contribuição: prova de viabilidade técnica
- ✅ Publicação de código em repositório público

---

## RISCOS E MITIGAÇÕES

| Risco | Probabilidade | Impacto | Mitigação |
|-------|--------------|---------|-----------|
| Hardware insuficiente para recursos avançados | Alta | Médio | Priorizar módulos core, documentar limitações |
| Atraso no cronograma | Média | Alto | Buffer de 2 semanas, priorização de features |
| Bugs no Open vSwitch | Média | Médio | Usar versão estável, testar em Mininet primeiro |
| Performance abaixo do esperado | Alta | Médio | Otimizações em C, ajuste de expectativas |
| Incompatibilidade de hardware | Baixa | Alto | Pesquisar compatibilidade antes de comprar |

---

## RECURSOS NECESSÁRIOS

### Hardware
- 2-4 roteadores OpenWRT (~R$ 400-1600)
- Cabos ethernet Cat6
- Switch gerenciável (opcional, para testes)
- Computador para controlador (pode ser VM)

### Software (todos gratuitos/open-source)
- Mininet
- Ryu/POX controller
- Python 3.8+
- Open vSwitch
- iperf3, hping3, tcpdump
- InfluxDB, Grafana (opcional)

### Tempo
- ~20-25 horas/semana
- 22 semanas
- Total: ~440-550 horas

---

## PRÓXIMOS PASSOS IMEDIATOS

1. ✅ Revisar e aprovar este plano
2. ⬜ Adquirir hardware OpenWRT
3. ⬜ Setup ambiente Mininet
4. ⬜ Criar repositório Git
5. ⬜ Implementar estrutura base de código
6. ⬜ Iniciar Fase 2 (L2 Learning)

---

**Última atualização:** 2025-10-15
**Autor:** Felipe Osmar de Aviz
**Orientador:** [A definir]
