
Welcome to the OIQ_Central_Wiki!
The single documentation hub for all repositories across the OIQ software stack. This page provides navigation, standards, common workflows, and cross-repo guidelines so every team member can find information quickly and contribute consistently.

Repository Index
image
Architecture Overview
image
Interface Contracts (HAL / APIs)
WAN ↔ Edge
MQTT Publish Topics

LTE/5G Starlink status

Link quality, RSRP/RSRQ/SINR

Switching decisions and reasons

WAN ↔ RL-Agent
Input metrics (signal parameters, latency, loss)

RL decision confidence → WAN

Edge ↔ Cloud
Telemetry forwarding

OTA events (future)

Common Interface Rules

Must compile in isolation (header-only contract)

Must expose Doxygen-approved documentation

No repository should assume runtime presence of another unless defined explicitly

Development Standards (Common to ALL Repos)
Branching Strategy
main — production stable

develop — active integration

feature/ — new features

hotfix/ — urgent fixes

Code Standards
image
Testing Strategy (Unified)
Bench Tests
Connectivity boot test

Modem detection + AT passthrough

GNSS lock check

MQTT end-to-end publishing

Switching simulation with mocked signals

Drive Tests
Real TN/NTN switching

Latency/throughput KPI

GNSS signal stability

Starlink acquisition + mobility pattern

AI Tests
RL-agent input consistency

Switching confidence matches expected behaviour

Planned Additions (Future)
WAN Management 3.0 (multi-modem support)

Unified HAL for all hardware types

Bench automation test system

AI continuous training pipeline