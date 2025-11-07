# DPDK and VPP Learning Journey

This repository contains step-by-step examples to understand DPDK (Data Plane Development Kit) and VPP (Vector Packet Processing).

## Table of Contents

1. [DPDK Basics](#dpdk-basics)
2. [DPDK Examples](#dpdk-examples)
3. [VPP Architecture](#vpp-architecture)
4. [VPP with DPDK](#vpp-with-dpdk)

## DPDK Basics

### What is DPDK?

DPDK is a set of libraries and drivers for fast packet processing. It enables applications to:
- Bypass the kernel network stack
- Process packets in userspace
- Achieve line-rate packet processing with minimal CPU overhead
- Use poll-mode drivers (PMD) instead of interrupts

### Key DPDK Concepts

1. **EAL (Environment Abstraction Layer)**: Initializes DPDK environment, manages cores, memory, and devices
2. **PMD (Poll Mode Drivers)**: Drivers that poll for packets instead of using interrupts
3. **Mbuf**: Memory buffer structure for storing packets
4. **Mempool**: Pre-allocated memory pool for mbufs
5. **Rx/Tx Queues**: Receive and transmit queues for network interfaces

### Installation Prerequisites

```bash
# Install dependencies (Ubuntu/Debian)
sudo apt-get update
sudo apt-get install -y build-essential meson ninja-build python3-pyelftools \
    libnuma-dev libpcap-dev pkg-config python3-pip

# Install DPDK
wget http://fast.dpdk.org/rel/dpdk-23.11.tar.xz
tar xf dpdk-23.11.tar.xz
cd dpdk-23.11
meson build
cd build
ninja
sudo ninja install
sudo ldconfig
```

## Directory Structure

```
VPP/
├── 01-dpdk-basics/
│   ├── hello-dpdk.c          # Basic DPDK initialization
│   ├── packet-forward.c       # Simple packet forwarding
│   └── mempool-example.c      # Memory management
├── 02-dpdk-advanced/
│   ├── l2-forward.c           # Layer 2 forwarding
│   └── multi-core.c           # Multi-core packet processing
├── 03-vpp-basics/
│   ├── vpp-setup.md           # VPP installation and setup
│   └── vpp-architecture.md    # VPP architecture overview
├── 04-vpp-plugins/
│   ├── simple-plugin/         # Basic VPP plugin
│   └── packet-processor/      # Packet processing plugin
└── 05-integration/
    └── vpp-dpdk-example/      # VPP using DPDK
```

## Learning Path

### Step 1: DPDK Fundamentals
Start with `01-dpdk-basics/` to understand:
- How to initialize DPDK EAL
- Basic packet I/O
- Memory management with mempools

### Step 2: DPDK Advanced
Move to `02-dpdk-advanced/` to learn:
- Multi-core packet processing
- Layer 2/3 forwarding
- Performance optimization

### Step 3: VPP Basics
Explore `03-vpp-basics/` to understand:
- VPP architecture and graph nodes
- How VPP uses DPDK underneath
- VPP CLI and configuration

### Step 4: VPP Plugin Development
Work through `04-vpp-plugins/` to create:
- Custom VPP plugins
- Packet processing nodes
- Integration with VPP graph

### Step 5: VPP-DPDK Integration
Finally, `05-integration/` shows:
- How VPP leverages DPDK
- Performance comparisons
- Best practices

## Quick Start

```bash
# Compile a DPDK example
cd 01-dpdk-basics
make hello-dpdk

# Run with DPDK arguments
sudo ./hello-dpdk -l 0-1 -n 4

# For VPP examples
cd 03-vpp-basics
# Follow vpp-setup.md instructions
```

## Resources

- [DPDK Documentation](https://doc.dpdk.org/)
- [VPP Documentation](https://fd.io/)
- [DPDK Sample Applications](https://doc.dpdk.org/guides/sample_app_ug/)
- [VPP Wiki](https://wiki.fd.io/)

## Prerequisites Knowledge

- C programming
- Basic networking concepts (Ethernet, IP, TCP/UDP)
- Linux command line
- Understanding of memory management

## Next Steps

Start with `01-dpdk-basics/hello-dpdk.c` to see your first DPDK application!
# dpdkvpp
