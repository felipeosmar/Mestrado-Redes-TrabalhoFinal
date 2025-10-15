# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Infraestrutura SDN Programável em Hardware de Baixo Custo com OpenFlow**

This is an academic project implementing a complete SDN (Software-Defined Networking) infrastructure using the OpenFlow protocol on low-cost hardware (OpenWRT-compatible routers). The project aims to demonstrate the viability of SDN technology on resource-constrained devices and compare simulated vs. real hardware performance.

**Key Objectives:**
- Implement comprehensive SDN controllers in Python (and C for performance-critical components)
- Deploy on low-cost OpenWRT hardware (TP-Link, Ubiquiti routers)
- Compare Mininet simulation with real hardware (OpenWRT) performance
- Validate practical viability of SDN on embedded devices

**Target Hardware:**
- OpenWRT-compatible routers (TP-Link, Ubiquiti)
- CPU: 580 MHz - 1.2 GHz (typical)
- RAM: 128 MB - 512 MB
- Limited flow table space (~1024 entries)

## Project Structure

The project is organized into 8 major implementation phases:

1. **SDN Fundamentals** - L2 learning switch, flow analysis
2. **Routing and Segmentation** - L3 routing, VLANs
3. **Quality of Service** - QoS, traffic shaping
4. **High Availability** - Load balancing, failover, ECMP
5. **Security** - Firewalls (stateless/stateful), DDoS protection, port security
6. **Monitoring and Telemetry** - Statistics collection, sFlow/NetFlow, real-time dashboard
7. **Advanced Features** - Fast failover groups, multicast, network slicing
8. **OpenWRT Validation** - Hardware deployment, performance testing, comparison analysis

### Expected Directory Structure

```
/
├── controllers/          # SDN controller modules
│   ├── core/            # Core controller (event handling, flow management, topology)
│   ├── l2/              # L2 learning switch
│   ├── l3/              # L3 routing
│   ├── vlan/            # VLAN management
│   ├── qos/             # Quality of Service
│   ├── ha/              # High availability (load balancing, failover, ECMP)
│   ├── security/        # Security features (firewalls, DDoS protection)
│   └── advanced/        # Advanced features (fast failover, multicast, slicing)
├── monitoring/          # Monitoring system
├── tests/               # Automated tests
├── topologies/          # Mininet topologies
├── openwrt/             # OpenWRT scripts and configs
├── benchmarks/          # Performance benchmarking scripts
└── docs/                # Technical documentation
```

## Development Workflow

### Standard Development Cycle for Each Module

1. **Design** - Specify functionality, define APIs, identify dependencies
2. **Implement (Mininet)** - Develop in Python, test in simulation
3. **Test (Automated)** - Unit tests (pytest), integration tests, performance tests
4. **Validate (Mininet)** - Test in complex topology, measure metrics
5. **Port (OpenWRT)** - Adapt for embedded hardware, optimize for limited resources
6. **Deploy (Hardware)** - Install on real devices, configure parameters
7. **Measure (Benchmark)** - Collect performance metrics, compare with Mininet
8. **Optimize** - Tune parameters, resolve bottlenecks, document trade-offs
9. **Document** - Update docs, provide usage examples, note limitations

### Key Principle: Simulation First, Hardware Second

Always implement and validate in Mininet before deploying to OpenWRT hardware. This reduces hardware debugging time and allows focus on algorithmic correctness first.

## Common Commands

### Development Environment Setup

```bash
# Install Mininet (simulation environment)
sudo apt-get install mininet

# Install Python dependencies
pip install -r requirements.txt

# Install Ryu SDN controller framework
pip install ryu

# Install testing tools
sudo apt-get install iperf3 hping3 tcpdump wireshark
```

### Running the Controller

```bash
# Start Ryu controller with specific application
ryu-manager controllers/l2/learning.py

# Start controller with multiple modules
ryu-manager controllers/l2/learning.py controllers/l3/routing.py

# Start with API server
ryu-manager --observe-links controllers/core/controller.py

# Start with verbose logging
ryu-manager --verbose controllers/l2/learning.py
```

### Running Mininet Topologies

```bash
# Start basic topology
sudo python topologies/basic.py

# Start with specific controller IP
sudo python topologies/basic.py --controller 192.168.1.100

# Clean up Mininet
sudo mn -c
```

### Running Tests

```bash
# Run all tests
pytest tests/

# Run specific test file
pytest tests/unit/test_l2_learning.py

# Run with coverage report
pytest --cov=controllers tests/

# Run performance benchmarks
python benchmarks/compare_mininet_openwrt.py
```

### OpenWRT Deployment

```bash
# Install Open vSwitch on OpenWRT
ssh root@192.168.1.1 < openwrt/setup/install_ovs.sh

# Configure interfaces
ssh root@192.168.1.1 < openwrt/setup/configure_interfaces.sh

# Check Open vSwitch status
ssh root@192.168.1.1 "ovs-vsctl show"
```

## Architecture Considerations

### Controller Architecture

The controller uses a **modular architecture**:
- **Core Module**: Handles OpenFlow events, topology discovery, flow table management
- **Feature Modules**: Independent modules for L2, L3, QoS, security, etc.
- **API Layer**: REST API for external control and monitoring
- **State Management**: Redis for ephemeral state, SQLite for persistent configuration

### Resource Constraints (OpenWRT Hardware)

When developing for OpenWRT deployment:
- **Flow Table Size**: Limited to ~1024 entries (vs. 16K+ in simulation)
- **CPU**: Single core, 580 MHz - 1.2 GHz
- **Memory**: 128-512 MB total
- **Throughput**: Expect ~50-100 Mbps max

**Optimization Strategies:**
- Use proactive flows when possible
- Implement flow aggregation (wildcards)
- Set appropriate idle/hard timeouts
- Consider rewriting performance-critical paths in C

### Testing Strategy

**Phase 1: Mininet Development**
- Implement feature in Python
- Test in simple Mininet topology
- Validate in complex topology
- Measure baseline performance metrics

**Phase 2: OpenWRT Deployment**
- Adapt code for resource constraints
- Deploy to hardware
- Run same test scenarios
- Compare metrics with Mininet baseline

## Language and Documentation Conventions

- **Code Comments**: Portuguese (for academic context consistency)
- **Technical Terms**: English (OpenFlow, SDN, QoS, VLAN, etc.)
- **Documentation**: Portuguese for academic deliverables, English for code docs
- **Variable Names**: English (following Python conventions)

## Performance Metrics to Track

When implementing or testing any module, collect these metrics:

1. **Throughput**: Mbps achieved (iperf3)
2. **Latency**: Min/Avg/Max/StdDev (ping, hping3)
3. **Jitter**: Variation in latency (iperf3 UDP mode)
4. **Packet Loss**: Percentage
5. **Convergence Time**: Time to recover from failure (ms)
6. **Flow Table Usage**: Number of entries used
7. **CPU Utilization**: Percentage on controller and switch
8. **Memory Usage**: MB consumed

**Always compare**: Mininet vs. OpenWRT for each metric.

## Visual Artifacts

When solicited to generate mind maps, diagrams, or visual artifacts, use diagrams made in Excalidraw. Documentation: https://docs.excalidraw.com/docs

## Important Files

- `PLANO_IMPLEMENTACAO.md` - Detailed 22-week implementation plan with tasks, timelines, and deliverables
- `MAPA_MENTAL.md` - Visual architecture, data flow diagrams, and module relationships
- `Trabalho-Felipe Osmar de Aviz.md` - Original project proposal and justification

## Development Priorities

1. **Correctness** - Must work correctly in Mininet first
2. **Modularity** - Each feature is independent and testable
3. **Performance** - Optimize for OpenWRT constraints
4. **Observability** - Include monitoring and logging in all modules
5. **Documentation** - Document APIs, limitations, and comparisons

## Quick Start for New Features

When adding a new SDN feature:

1. Read the corresponding section in `PLANO_IMPLEMENTACAO.md`
2. Review architecture in `MAPA_MENTAL.md`
3. Create module in appropriate `controllers/` subdirectory
4. Implement in Python with proper docstrings (Portuguese)
5. Write unit tests in `tests/unit/`
6. Test in Mininet, measure baseline metrics
7. Adapt for OpenWRT (if deploying to hardware)
8. Document findings and performance comparison

---

**Project Status**: Planning/Initial Development
**Target Completion**: 22 weeks from start
**Last Updated**: 2025-10-15