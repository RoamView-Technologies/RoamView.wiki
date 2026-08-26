# 5.4 Software Architecture / System Overview

## High-Level Diagram
> Insert Figure: Robot (Robot Software) → Ingestion Service → Object Storage / General Storage (Metadata) → Processing Service → Web Application / Mobile Application

## Components
- **Robot Software:** runs onboard (ROS 2 nodes, SLAM, Nav2)
- **Ingestion Service:** receives session data/video/map uploads from robot
- **Object Storage:** raw 3D maps, video, images
- **Processing Service:** turns raw scans into usable 3D tiles/reports
- **Web / Mobile Application:** client-facing teleoperation + dashboard

## Key Frameworks & Libraries
See [External Libraries](External-Libraries) for the full list (ROS 2, Nav2, SLAM framework, COLMAP, OpenMVS, Three.js, Cesium 3D Tiles, React, React Native, PostgreSQL, Node.js).

The most up to date version of the use case diagrams [can be viewed here](https://online.visual-paradigm.com/share.jsp?id=333938323731352d3133). Please contact [@RealBJr](https://github.com/RealBJr) for editing access to this artifact.

## User Operations (Dashboard)
<img width="100%" height="45%" alt="image" src="https://github.com/user-attachments/assets/eff4d567-ae64-4f68-bec6-b729c609a9f9" />

## On-Site Admin Operations
<img width="100%" height="40%" alt="image" src="https://github.com/user-attachments/assets/cf264bbc-a01d-4afc-a1a9-f586cbc8891f" />

## User-Facing Use Cases

Limited to use cases the actors (User / On-Site Admin) directly interact with in the RoamView application layer — backend service internals (Processing Service, Ingestion Service) excluded. Good base set for sequence diagrams and scenarios.

**Diagrams:** GU = General User Operations &nbsp;|&nbsp; OA = On-Site Admin Operations
**Actors:** User, On-Site Admin

| ID | Diagram | Use Case | Actor(s) | Relationship | Related ID |
|---|---|---|---|---|---|
| UC-GU01 | GU | Live Walkthrough | User, On-Site Admin | Include | UC-GU02 |
| UC-GU01 | GU | Live Walkthrough | User, On-Site Admin | Include | UC-GU03 |
| UC-GU02 | GU | Setup Remote Control | — | — | — |
| UC-GU03 | GU | Auth | — | — | — |
| UC-GU04 | GU | Browse Meshes | On-Site Admin | Include | UC-GU05 |
| UC-GU04 | GU | Browse Meshes | On-Site Admin | Include | UC-GU08 |
| UC-GU05 | GU | Load authorized private Meshes | — | Extend | UC-GU06 |
| UC-GU06 | GU | Load mesh scans history | — | Extend | UC-GU07 |
| UC-GU07 | GU | Compare mesh version | — | — | — |
| UC-GU08 | GU | Load publicly available Meshes | — | — | — |
| UC-GU09 | GU | Handle Live Feed | — | — | — |
| UC-OA01 | OA | Schedule Inspections | On-Site Admin | Include | UC-OA02 |
| UC-OA01 | OA | Schedule Inspections | On-Site Admin | Include | UC-OA03 |
| UC-OA02 | OA | Autonomous Walkthrough | — | — | — |
| UC-OA03 | OA | Auth | — | — | — |
| UC-OA04 | OA | Load Generated Meshes | On-Site Admin | Include | UC-OA03 |
| UC-OA04 | OA | Load Generated Meshes | On-Site Admin | Extend | UC-OA05 |
| UC-OA05 | OA | Annotate Generated Mesh | — | — | — |