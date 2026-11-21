# 5.4 Software Architecture / System Overview

## High-Level Diagram
<img width="75%" height="50%" alt="image" src="https://github.com/user-attachments/assets/e04e9bcd-a05d-496a-8738-a69e4a593081" />

## Components
- **Robot Software:** runs onboard (ROS 2 nodes, SLAM, Nav2)
- **Ingestion Service:** receives session data/video/map uploads from robot
- **Object Storage:** raw 3D maps, video, images
- **Processing Service:** turns raw scans into usable 3D tiles/reports
- **Web / Mobile Application:** client-facing teleoperation + dashboard

## Key Frameworks & Libraries
See [External Libraries](External-Libraries) for the full list (ROS 2, Nav2, SLAM framework, COLMAP, OpenMVS, Three.js, Cesium 3D Tiles, React, React Native, PostgreSQL, Node.js).

## Detailed Pages
- [Use Cases](Use-Cases)
- [Data Model & Storage](Data-Model-and-Storage)
- Services
  - [API Gateway](API-Gateway) · [repo](https://github.com/RoamView-Technologies/roamview-api-gateway)
  - [IoT Gateway](IoT-Gateway) · [repo](https://github.com/RoamView-Technologies/roamview-iot-gateway)
  - [Streaming Service](Streaming-Service) · [repo](https://github.com/RoamView-Technologies/roamview-streaming-service)
  - [Ingestion Service](Ingestion-Service) · [repo](https://github.com/RoamView-Technologies/roamview-ingestion-service)
  - [Processing Service](Processing-Service) · [repo](https://github.com/RoamView-Technologies/roamview-processing-service)
  - [Web Application](Web-Application) · [repo](https://github.com/RoamView-Technologies/roamview-web)
- Data Stores
  - [App DB](App-DB)

---

## Deployment Diagram
<img width="75%" height="50%" alt="image" src="https://github.com/user-attachments/assets/340e3437-5ce5-467b-b769-f06c47bedf90" />

