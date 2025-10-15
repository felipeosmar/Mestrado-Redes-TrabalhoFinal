# Trabalho: Infraestrutura SDN Programável em Hardware de Baixo Custo com OpenFlow

## ESTRUTURA DO TRABALHO

### 1. FUNDAMENTOS SDN
- 1.1. Switch Learning L2
- 1.2. Análise de Fluxos

### 2. ROTEAMENTO E SEPARAÇÃO
- 2.1. Roteamento L3
- 2.2. VLANs e Segmentação

### 3. QUALIDADE DE SERVIÇO
- 3.1. QoS Básico
- 3.2. Traffic Shaping

### 4. ALTA DISPONIBILIDADE
- 4.1. Load Balancing
- 4.2. Failover e Redundância
- 4.3. ECMP (Equal-Cost Multi-Path)

### 5. SEGURANÇA
- 5.1. Firewall Stateless
- 5.2. Firewall Stateful
- 5.3. Proteção contra DDoS
- 5.4. Port Security

### 6. MONITORAMENTO E TELEMETRIA
- 6.1. Coleta de Estatísticas
- 6.2. sFlow/NetFlow
- 6.3. Análise de Tráfego
- 6.4. Dashboard em Tempo Real

### 7. OTIMIZAÇÕES E RECURSOS AVANÇADOS
- 7.1. Fast Failover Groups
- 7.2. Multicast
- 7.3. Network Slicing

### 8. VALIDAÇÃO EM OPENWRT
- **8.1. Preparação do Hardware**
  - 8.1.1. Adaptações para Hardware Real
  - 8.1.2. Configuração de Interfaces
  - 8.1.3. Conexão Controlador-Switch

- **8.2. Testes de Performance**
  - 8.2.1. Throughput
  - 8.2.2. Latência
  - 8.2.3. Jitter
  - 8.2.4. Packet Loss
  - 8.2.5. Convergência

- **8.3. Comparação Mininet vs OpenWRT**
  - 8.3.1. Métricas de Performance
  - 8.3.2. Comportamento Real vs Simulado
  - 8.3.3. Limitações Identificadas
  - 8.3.4. Análise Crítica

## JUSTIFICATIVA

### 1. CONTEXTUALIZAÇÃO E RELEVÂNCIA

As redes definidas por software (SDN - Software-Defined Networking) representam um paradigma fundamental na evolução das infraestruturas de rede modernas, permitindo a separação entre o plano de controle e o plano de dados. Este trabalho propõe a implementação de uma infraestrutura SDN completa utilizando o protocolo OpenFlow em hardware de baixo custo, democratizando o acesso a tecnologias que tradicionalmente requerem equipamentos enterprise de alto valor.

A escolha por hardware de baixo custo, especificamente dispositivos compatíveis com OpenWRT, fundamenta-se em três pilares:

**Acessibilidade Técnica**: Equipamentos como roteadores TP-Link, Ubiquiti e similares (custando entre R$ 200-800) possibilitam que instituições de ensino, pequenas empresas e profissionais independentes implementem e estudem SDN sem investimentos proibitivos em switches comerciais (US$ 5.000-50.000).

**Aplicabilidade Real**: A validação em hardware real elimina a lacuna entre simulação e produção, expondo limitações de recursos (CPU, memória, throughput) que não aparecem em ambientes virtualizados como Mininet, tornando o estudo mais próximo de cenários reais de implantação.

**Relevância Profissional**: Profissionais formados em Engenharia da Computação e com formação técnica em eletrônica possuem as competências necessárias para trabalhar tanto no nível de software (controladores Python/C) quanto no nível de hardware (configuração de dispositivos, análise de performance), tornando este trabalho uma convergência natural de habilidades.

### 2. JUSTIFICATIVA DA ESTRUTURA PROPOSTA

#### Fundamentos
O aprendizado de endereços MAC (L2) e roteamento IP (L3) constituem a base essencial de qualquer rede. A implementação destes fundamentos em SDN demonstra como a programabilidade pode replicar e superar funcionalidades de switches/roteadores tradicionais, estabelecendo o conhecimento necessário para recursos avançados.

#### Recursos Intermediários
QoS, traffic shaping, load balancing e redundância são requisitos críticos em ambientes de produção. Sua implementação via OpenFlow demonstra a flexibilidade do SDN em adaptar-se dinamicamente às necessidades da rede, superando limitações de configurações estáticas em equipamentos convencionais.

#### Segurança
A implementação de firewalls stateless/stateful, proteção DDoS e port security em SDN oferece granularidade e velocidade de resposta superiores a soluções tradicionais. A capacidade de programar regras de segurança centralizadamente e aplicá-las instantaneamente em toda a infraestrutura representa uma vantagem estratégica significativa.

#### Observabilidade
Monitoramento em tempo real, telemetria e dashboards são essenciais para operação e troubleshooting. A implementação destes recursos demonstra a capacidade do SDN de fornecer visibilidade completa do tráfego, fundamental para otimização e detecção de anomalias.

#### Recursos Avançados
Fast failover, multicast e network slicing representam o estado da arte em SDN, preparando a infraestrutura para casos de uso modernos como streaming, IoT e virtualização de funções de rede (NFV).

### 3. DIFERENCIAL: VALIDAÇÃO EM HARDWARE REAL

A Seção 8 constitui o diferencial crítico deste trabalho. Enquanto a maioria dos estudos sobre SDN permanece no domínio da simulação (Mininet, ns-3), este trabalho propõe:

**Validação Prática**: Implementação em dispositivos OpenWRT reais expõe desafios práticos como latência de processamento, limitações de memória para tabelas de fluxo, e impacto do overhead do protocolo OpenFlow em links de capacidade limitada.

**Métricas Comparativas**: A comparação sistemática entre ambiente simulado (Mininet) e real (OpenWRT) quantifica as diferenças de performance, fornecendo dados objetivos sobre viabilidade e limitações de hardware de baixo custo para SDN.

**Contribuição Técnica**: A documentação de adaptações necessárias, otimizações de código e configurações específicas para hardware limitado constitui conhecimento aplicável imediatamente em projetos reais.

### 4. APLICABILIDADE E IMPACTO

Este trabalho possui aplicabilidade direta em:

- **Educação**: Laboratórios de redes em instituições de ensino com orçamento limitado
- **Pequenas Empresas**: Implementação de redes programáveis sem investimento enterprise
- **Ambientes de Teste**: Prototipagem de soluções SDN antes de implantação em larga escala
- **IoT e Edge Computing**: Infraestrutura de rede programável para ambientes distribuídos
- **Pesquisa Aplicada**: Base para estudos de otimização, novos protocolos e aplicações SDN

### 5. ALINHAMENTO COM COMPETÊNCIAS TÉCNICAS

O trabalho alinha-se perfeitamente com o perfil de um Engenheiro da Computação com formação técnica em eletrônica:

- **Programação (Python/C)**: Desenvolvimento de controladores e aplicações SDN
- **Eletrônica**: Compreensão do hardware subjacente, limitações físicas e otimizações
- **Redes**: Implementação de protocolos e análise de performance
- **Sistemas Embarcados**: Trabalho com OpenWRT em dispositivos de recursos limitados

### 6. CONCLUSÃO

A proposta de implementar uma infraestrutura SDN completa em hardware de baixo custo preenche uma lacuna significativa entre teoria e prática, oferecendo uma solução viável e acessível para democratizar o acesso a tecnologias de rede programáveis. A validação sistemática em hardware real, comparada com simulação, constitui uma contribuição técnica relevante, gerando conhecimento aplicável tanto em contextos acadêmicos quanto profissionais.