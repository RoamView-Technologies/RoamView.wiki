The most up to date version of the use case diagrams [can be viewed here](https://online.visual-paradigm.com/share.jsp?id=333938323731352d3133). Please contact [@RealBJr](https://github.com/RealBJr) for editing access to this artifact.

## General User Operations (Dashboard)
<img width="100%" height="45%" alt="image" src="https://github.com/user-attachments/assets/eff4d567-ae64-4f68-bec6-b729c609a9f9" />

## On-Site Admin Operations
<img width="100%" height="40%" alt="image" src="https://github.com/user-attachments/assets/cf264bbc-a01d-4afc-a1a9-f586cbc8891f" />

## User-Facing Use Cases

Limited to use cases the actors (User / On-Site Admin) directly interact with in the RoamView application layer; backend service internals (Processing Service, Ingestion Service) excluded. Good base set for sequence diagrams and scenarios.

**Diagrams:** GU = General User Operations &nbsp;|&nbsp; OA = On-Site Admin Operations
**Actors:** User, On-Site Admin

| ID | Diagram | Use Case | Actor(s) | Relationship | Related ID |
|---|---|---|---|---|---|
| UC-GU01 | GU | Live Walkthrough | User, On-Site Admin | Include | UC-GU03 |
| UC-GU02 | GU | Setup Remote Control | — | — | — |
| UC-GU03 | GU | Auth | — | — | — |
| UC-GU04 | GU | Load publicly available Meshes | — | — | — |
| UC-GU05 | GU | Load authorized private Meshes | — | Extend | UC-GU06 |
| UC-GU06 | GU | Load mesh scans history | — | Extend | UC-GU07 |
| UC-GU07 | GU | Compare mesh version | — | — | — |
| UC-OA01 | OA | Schedule Inspections | On-Site Admin | Include | UC-OA02 |
| UC-OA02 | OA | Auth | — | — | — |
| UC-OA03 | OA | Load Generated Meshes | On-Site Admin | Include | UC-OA04 |
| UC-OA04 | OA | Annotate Generated Mesh | — | — | — |