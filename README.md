# Remote Access Control for Estancia Entrances

Remote vehicle access-control solution for rural properties and industrial sites where gates, roads, and checkpoints need to be monitored from a central location.

The system combines field cameras, local network equipment, VPN connectivity, automatic vehicle detection, license-plate recognition, and an operator dashboard. It is designed to register vehicle movements at site entrances and exits, provide visual evidence for every detection, and help operators verify whether each vehicle is authorized.

## Project Context

Many estancias and remote facilities rely on manual supervision at access points. This creates visibility gaps when vehicles enter or leave outside staffed hours, when connectivity is limited, or when several gates must be monitored at the same time.

This project addresses that problem with a camera-based remote monitoring architecture:

- Cameras are installed at entrance and exit points.
- A local communications cabinet connects cameras and network devices.
- Video streams and detection metadata are sent through a VPN to central infrastructure.
- A dashboard records every detected vehicle movement.
- Operators can review plates, vehicle type, direction, timestamp, and evidence images.
- Reports can be filtered and exported for audit or operational follow-up.

## Demo

### Field Installation

The field setup includes pole-mounted cameras positioned over the access road, a communications cabinet, and network hardware for remote connectivity.

![Field installation showing entrance cameras and communications equipment](assets/field-installation.png)

### Monitoring Dashboard

The dashboard lists vehicle detections and allows operators to filter by date range or license plate. Each record includes the camera, recognized plate, vehicle type, direction, timestamp, registration status, and links to the detection evidence.

![Dashboard demo showing vehicle detections, license plates, and camera evidence](assets/dashboard-demo.png)

## Core Capabilities

- **Vehicle detection:** identifies vehicles passing through monitored access points.
- **License-plate recognition:** captures and stores plate crops for verification.
- **Direction tracking:** records whether a vehicle is entering or leaving the site.
- **Vehicle classification:** labels common vehicle types such as truck, pickup, SUV/MPV, buggy, or van.
- **Remote monitoring:** sends video and metadata to centralized software through VPN connectivity.
- **Evidence capture:** stores both the full detection image and the license-plate image.
- **Registration check:** marks whether a detected vehicle is registered or requires review.
- **Filtering and reporting:** supports lookup by date range and plate number, with PDF export for reporting.

## System Flow

1. A vehicle approaches the estancia entrance or exit.
2. Field cameras capture the vehicle and its license plate.
3. Local network equipment forwards video and metadata through the VPN.
4. The backend receives the detection event and stores the relevant evidence.
5. The dashboard displays the event in a searchable access log.
6. Operators review the record and verify whether the vehicle is registered.
7. Reports can be exported for traceability and operational control.

## Data Captured Per Event

Each access-control event is represented with:

- Camera name
- License plate
- Vehicle type
- Movement direction
- Date and time
- License-plate image
- Full detection image
- Registration status
- Operator review action

## Architecture Overview

```mermaid
flowchart LR
    Vehicle["Vehicle at entrance/exit"]
    Cameras["Field cameras"]
    Cabinet["Network cabinet"]
    VPN["VPN connection"]
    Backend["Storage + software infrastructure"]
    Dashboard["Operator dashboard"]
    Reports["PDF reports"]

    Vehicle --> Cameras
    Cameras --> Cabinet
    Cabinet --> VPN
    VPN --> Backend
    Backend --> Dashboard
    Dashboard --> Reports
```

## Intended Use Cases

- Remote monitoring of estancia entrances and exits
- Vehicle access logs for rural properties
- Audit trail for authorized and unauthorized movements
- Centralized supervision of multiple access points
- Evidence-backed operational reporting

## Status

This repository documents the access-control solution and will serve as the project base for future implementation, documentation, and demo material.
