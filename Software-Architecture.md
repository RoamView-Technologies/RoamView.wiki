# 5.4 Software Architecture / System Overview

## High-Level Diagram
<img width="75%" height="50%" alt="image" src="https://github.com/user-attachments/assets/e04e9bcd-a05d-496a-8738-a69e4a593081" />

## Backend System Diagram
<img width="75%" height="50%" alt="image" src="https://github.com/user-attachments/assets/41bac4ca-a1d9-4ada-b90f-3f496a9ad72c" />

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
  - [Processing Service](Processing-Service)
- Data Stores
  - [App DB](App-DB) · [repo](https://github.com/RoamView-Technologies/roamview-app-db)

---

## Deployment Diagram

```mermaid
flowchart LR
    subgraph EDGE["On site / user devices"]
        direction TB
        ROBOT["«device» Robot — Raspberry Pi 5 (4 GB)<br/>«execution env» Ubuntu + ROS 2<br/>«artifact» ROS 2 nodes (SLAM · Nav2 · camera)<br/>«artifact» Session uploader<br/>«artifact» Local buffer 64 GB"]
        CLIENT["«device» Client<br/>«execution env» Web browser / iOS / Android<br/>«artifact» React app · React Native app<br/>(Three.js / Cesium viewer)"]
    end

    subgraph CLOUD["«cloud» RoamView cloud (VPC)"]
        direction LR
        subgraph APPNODE["«device» App server (CPU)"]
            direction TB
            GW["«container» API Gateway"]
            IOT["«container» IoT Gateway"]
            STR["«container» Streaming Service"]
            INGC["«container» Ingestion Service (Node.js)"]
        end

        subgraph DATA["Data tier"]
            direction TB
            REDIS[("«device» Queue node<br/>«container» Redis")]
            PG[("«device» Managed PostgreSQL")]
            OBJ[("«device» S3-compatible object storage<br/>raw · work · assets · media")]
            CDN["«device» CDN edge"]
        end

        GPU["«device» GPU processing node (autoscaled 0…N)<br/>«execution env» Docker + NVIDIA Container Toolkit (CUDA)<br/>«container» roamview-processor<br/>«artifact» Processing Service: COLMAP · OpenMVS · 3D Tiles tool<br/>«artifact» Scratch NVMe ≥ 100 GB"]
    end

    ROBOT -- "WSS / MQTT-TLS: control, telemetry, video" --> IOT
    ROBOT -- "HTTPS REST: upload session" --> INGC
    ROBOT -- "HTTPS pre-signed PUT" --> OBJ
    CLIENT -- "HTTPS / WSS" --> GW
    CLIENT -- "HTTPS signed URLs" --> CDN
    CDN --> OBJ
    IOT --> STR
    GW --> STR
    GW --> IOT
    GW -- "SQL/TLS" --> PG
    INGC -- "SQL/TLS" --> PG
    INGC -- "enqueue" --> REDIS
    REDIS -- "dequeue" --> GPU
    GPU -- "S3 API / HTTPS" --> OBJ
    GPU -- "SQL/TLS" --> PG
    GPU -- "status callback HTTPS" --> GW
```

### Nodes

| Node                       | Runs                                                           | Notes                                                                                                                     |
| -------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Robot (Raspberry Pi 5)** | ROS 2 nodes, session uploader                                  | Buffers about 15 inspections locally if Wi-Fi drops. Uploads straight to object storage using pre-signed URLs             |
| **Client**                 | React web app, React Native app                                | Loads meshes and tiles from the CDN using signed URLs                                                                     |
| **App server**             | API Gateway, IoT Gateway, Streaming Service, Ingestion Service | CPU only. Always on                                                                                                       |
| **Queue node**             | Redis                                                          | Holds processing jobs between the Ingestion Service and the GPU workers                                                   |
| **Managed PostgreSQL**     | Metadata DB                                                    | Schema in [Data Model & Storage](Data-Model-and-Storage#data-model--storage)                                              |
| **Object storage + CDN**   | Four buckets                                                   | Private buckets. Encrypted at rest                                                                                        |
| **GPU processing node**    | `roamview-processor` Docker image                              | Starts when jobs are waiting and shuts down when the queue is empty, so the team pays for the GPU only while it's working |

### GPU / hardware requirements (GPU processing node)

| Resource     | Minimum                                            | Recommended                      | Why                                                                                                                                                                                                                                                     |
| ------------ | -------------------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GPU          | NVIDIA, CUDA-capable, 8 GB VRAM                    | 16 GB VRAM (e.g. T4 / RTX-class) | COLMAP SIFT extraction and matching run much faster on GPU. OpenMVS `DensifyPointCloud` has an optional CUDA build. COLMAP's own dense stereo requires CUDA, but the dense step here uses OpenMVS, so a CPU-only fallback is possible, just much slower |
| CPU          | 8 vCPU                                             | 16 vCPU                          | Meshing and texturing (`ReconstructMesh`, `TextureMesh`) run mostly on the CPU                                                                                                                                                                          |
| RAM          | 32 GB                                              | 64 GB                            | Dense reconstruction of about 900 4K frames. Can be lowered with `--resolution-level 1` (half resolution)                                                                                                                                               |
| Scratch disk | 100 GB NVMe                                        | 200 GB NVMe                      | Raw capture (~2.5 GB), undistorted images, depth maps, dense cloud, mesh                                                                                                                                                                                |
| Software     | Docker, NVIDIA driver + Container Toolkit, CUDA 12 | —                                | COLMAP, OpenMVS and the tiling tool are packaged in one image                                                                                                                                                                                           |

These are estimates for a 30-minute inspection (900 keyframes, see the capacity section of [Data Model & Storage](Data-Model-and-Storage#data-model--storage)). They should be confirmed by timing one real run on the chosen GPU node.

