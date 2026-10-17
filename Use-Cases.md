## Use Cases
The most up to date version of the use case diagrams [can be viewed here](https://online.visual-paradigm.com/share.jsp?id=333938323731352d3133). Please contact [@RealBJr](https://github.com/RealBJr) for editing access to this artifact.

## General User Operations
<img width="75%" height="40%" alt="image" src="https://github.com/user-attachments/assets/f9c01dff-45c7-4328-a595-ecc19c1e3bc4" />

## On-Site Admin Operations
<img width="75%" height="33.5%" alt="image" src="https://github.com/user-attachments/assets/0c668828-ef9a-4d8e-b7d4-6a3eb3beaf2a" />

## System Admin Operations
<img width="75%" height="35%" alt="image" src="https://github.com/user-attachments/assets/2a2f384a-730b-4598-91ca-216bcad7c63b" />

## Critical Use Cases
Limited to use cases the actors (User / On-Site Admin) directly interact with in the RoamView application layer; backend service internals (Processing Service, Ingestion Service) excluded. See [this diagram](https://online.visual-paradigm.com/share.jsp?id=333938323731352d3132) for more details. Specific requirement details are available in the [**Software Specification section**](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/wiki/Software-Specification).

**Diagrams:** GU = General User Operations &nbsp;|&nbsp; OA = On-Site Admin Operations &nbsp;|&nbsp; SA = System Admin<br>
**Actors:** User, On-Site Admin, Admin(System Admin)

| ID      | Diagram | Use Case                       | Actor(s)                           | Relationship | Related Use Case(s) | Related Card(s) |
| ------- | ------- | ------------------------------ | ---------------------------------- | ------------ | ------------------- | --------------- |
| UC-GU01 | GU      | Live Walkthrough               | User, On-Site Admin, System Admins | Include      | UC-GU08             | —               |
| UC-GU02 | GU      | Auth                           | User, On-Site Admin, System Admins | —            | —                   | —               |
| UC-GU03 | GU      | Load publicly available Meshes | User, On-Site Admin, System Admins | —            | —                   | —               |
| UC-GU04 | GU      | Load authorized private Meshes | User, On-Site Admin, System Admins | Extend       | UC-GU06             | —               |
| UC-GU05 | GU      | Load mesh scans history        | User, On-Site Admin, System Admins | Extend       | UC-GU07             | —               |
| UC-GU06 | GU      | Compare mesh version           | User, On-Site Admin, System Admins | —            | —                   | —               |
| UC-GU07 | GU      | Send Video Stream              | Robot                              | —            | —                   | —               |
| UC-GU08 | GU      | Send Video Recording           | Robot                              | —            | —                   | —               |
| UC-GU09 | GU      | Compare mesh version           | Robot                              | —            | —                   | —               |
| UC-GU10 | GU      | Send 3D mesh                   | Robot                              | —            | —                   | —               |
| UC-GU11 | GU      | Annotate Generated Mesh        | User, On-Site Admin, System Admins | Extend       | UC-GU03, UC-GU04    | —               |
| UC-OA01 | OA      | Schedule Inspections           | On-Site Admin                      | Include      | UC-OA02             | —               |
| UC-OA02 | OA      | Auth                           | On-Site Admin                      | —            | —                   | —               |
| UC-OA03 | OA      | Load Generated Meshes          | On-Site Admin                      | Include      | UC-OA04             | —               |
| UC-SA01 | SA      | Load Stats and Historical Data | System Admins                      | —            | —                   | —               |
| UC-SA02 | SA      | Privatize Meshes               | System Admins                      | —            | —                   | —               |
| UC-SA03 | SA      | Load Stats and Historical Data | Manage Accounts                    | —            | —                   | —               |
### Implementation Details
#### UC-GU01: Live Walkthrough
<img width="75%" height="45%" alt="image" src="https://github.com/user-attachments/assets/023a48d7-cc2f-490e-81d7-cbdc1dc3a76d" />

#### UC-GU03: Load publicly available meshes
<img width="75%" height="52.5%" alt="image" src="https://github.com/user-attachments/assets/a9b8b399-bf4f-4829-8c35-92fa6a0a2d85" />

#### UC-GU04: Load authorized private Meshes
<img width="75%" height="52.5%" alt="image" src="https://github.com/user-attachments/assets/409edcc5-6c93-43b0-902a-7b2d52e292bc" />

#### UC-GU08: Send Video Recording
<img width="75%" height="37.5%" alt="image" src="https://github.com/user-attachments/assets/2e965caf-fd74-4ed7-b857-b29269b17f47" />

#### UC-OA01: Schedule Inspections
<img width="75%" height="45%" alt="image" src="https://github.com/user-attachments/assets/bf9e24b4-f07d-498d-b6b4-9753c93a60d0" />

#### UC-OA03: Load Generated Meshes
<img width="75%" height="63%" alt="image" src="https://github.com/user-attachments/assets/fc0ce82d-dc01-43ac-97fa-bef86d841eb1" />

