# Welcome to the OIQ_Central_Wiki!

The single documentation hub for all repositories across the OIQ software stack.
This page provides navigation, standards, common workflows, and cross-repo guidelines so every team member can find information quickly and contribute consistently.

 ## Repository Index

<img width="458" height="263" alt="image" src="https://github.com/user-attachments/assets/d7fdb4d7-9ff0-4ee7-81da-5401639b834d" />

## Architecture Overview 

<img width="328" height="321" alt="image" src="https://github.com/user-attachments/assets/f944b8c6-ee3f-49e2-b94c-969ef9747ce6" />


## Interface Contracts (HAL / APIs)
### WAN ↔ Edge

MQTT Publish Topics

LTE/5G Starlink status

Link quality, RSRP/RSRQ/SINR

Switching decisions and reasons

### WAN ↔ RL-Agent

Input metrics (signal parameters, latency, loss)

RL decision confidence → WAN

### Edge ↔ Cloud

Telemetry forwarding

OTA events (future)

Common Interface Rules

Must compile in isolation (header-only contract)

Must expose Doxygen-approved documentation

No repository should assume runtime presence of another unless defined explicitly

## Development Standards (Common to ALL Repos)
### Branching Strategy

main — production stable

develop — active integration

feature/<topic> — new features

hotfix/<issue> — urgent fixes


## Code Standards

<img width="488" height="130" alt="image" src="https://github.com/user-attachments/assets/9f8757f0-9f1c-48d8-9145-aa354aeaaf5a" />

## Testing Strategy (Unified)
### Bench Tests

Connectivity boot test

Modem detection + AT passthrough

GNSS lock check

MQTT end-to-end publishing

Switching simulation with mocked signals

### Drive Tests

Real TN/NTN switching

Latency/throughput KPI

GNSS signal stability

Starlink acquisition + mobility pattern

### AI Tests

RL-agent input consistency

Switching confidence matches expected behaviour

## Planned Additions (Future)

WAN Management 3.0 (multi-modem support)

Unified HAL for all hardware types

Bench automation test system

AI continuous training pipeline




