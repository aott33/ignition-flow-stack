# Ignition Flow Stack

Docker-based industrial data stack using Ignition, Timebase, and Flow Software. A learning project comparing industrial analytics platforms.

## Overview

This stack collects data from Ignition's Dairy Simulator, stores it in Timebase historian, and analyzes it with Flow Software. The architecture mirrors the PI ecosystem (PI Interfaces, PI Data Archive, PI AF) but uses modern alternatives.

```mermaid
graph LR
    FCT[Flow Config Tool<br/>Windows Desktop]
    FE[Flow Engine<br/>Docker Container]
    TB[Timebase<br/>Docker Container]
    IGN[Ignition<br/>Docker Container]

    FCT -->|Configure models<br/>& connections| FE
    FE -->|Query historical data| TB
    TB -->|Timebase Module| IGN

    style FCT fill:#cce5ff,stroke:#0066cc,stroke-width:2px,color:#000
    style FE fill:#cce5ff,stroke:#0066cc,stroke-width:2px,color:#000
    style TB fill:#ffcccc,stroke:#cc0000,stroke-width:2px,color:#000
    style IGN fill:#ccffcc,stroke:#00cc00,stroke-width:2px,color:#000
```

## Components

| Component | Deployment | Port | Purpose |
|-----------|------------|------|---------|
| Ignition Gateway | Docker | 8088 | Data collection, Dairy Simulator |
| Timebase Historian | Docker | 4511 | Time-series storage |
| Flow Engine | Docker | 5000 | Analytics runtime |
| Flow Config Tool | Windows | - | Asset modeling, configuration |
| Portainer | Docker | 9443 | Container management |

## Prerequisites

- Docker with Portainer
- Windows machine for Flow Config Tool
- Timebase Module for Ignition (free download from Flow Software)

## Setup

### 1. Deploy Containers

Deploy Ignition, Timebase, and Flow Engine containers through Portainer.

- Ignition: [Docker Hub](https://hub.docker.com/r/inductiveautomation/ignition)
- Timebase: [Quick Start Guide](https://timebase.flow-software.com/en/knowledge-base/quick-start-for-docker)

### 2. Configure Ignition

1. Install the Timebase Module in Ignition Gateway
2. Create a Timebase Historian instance (Services > Historians)
3. Enable tag history on Dairy Simulator tags with Timebase as the storage provider

### 3. Configure Flow

1. Install Flow Config Tool on Windows
2. Connect to Flow Engine
3. Build asset model with ISA-95 hierarchy
4. Connect to Timebase as data source
5. Define KPI calculations

## Asset Model Example

```
Dairy_Plant (Enterprise)
└── Main_Facility (Site)
    ├── Refrigeration (Area)
    │   ├── Compressor_01
    │   ├── Compressor_02
    │   └── Chiller_Tank_01
    └── Processing (Area)
        ├── Pasteurizer_01
        └── Storage_Tank_01
```

## Platform Comparison

| Platform | Category | PI Equivalent |
|----------|----------|---------------|
| Timebase | Historian | PI Data Archive |
| Flow Software | Analytics | PI Asset Framework |
| HighByte | Contextualization | (optional layer) |

## Resources

- [Flow Software](https://flowsoftware.com/)
- [Timebase Module for Ignition](https://timebase.flow-software.com/en/knowledge-base/timebase-module-for-ignition)
- [Flow Software Training](https://www.flow-software.com/training)
- [Ignition Docker Image](https://hub.docker.com/r/inductiveautomation/ignition)
