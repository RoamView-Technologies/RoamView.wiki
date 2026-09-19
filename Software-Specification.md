# Use Cases
| ID | Diagram | Use Case | Actor(s) | Relationship | Related ID | Related Specification ID |
|---|---|---|---|---|---|---|
| UC-GU01 | GU | Live Walkthrough | User, On-Site Admin, Admins | Include | UC-GU08 | SP-GU01 |
| UC-GU02 | GU | Auth | User, On-Site Admin, Admins | — | — | — |
| UC-GU03 | GU | Load publicly available Meshes | User, On-Site Admin, Admins | — | — | — |
| UC-GU04 | GU | Load authorized private Meshes | User, On-Site Admin, Admins | Extend | UC-GU06 | — |
| UC-GU05 | GU | Load mesh scans history | User, On-Site Admin, Admins | Extend | UC-GU07 | — |
| UC-GU06 | GU | Compare mesh version | User, On-Site Admin, Admins | — | — | — |
| UC-GU07 | GU | Send Video Stream | Robot | — | — | — |
| UC-GU08 | GU | Send Video Recording | Robot | — | — | — |
| UC-GU09 | GU | Compare mesh version | Robot | — | — | — |
| UC-GU10 | GU | Send 3D mesh | Robot | — | — | — |
| UC-GU11 | GU | Annotate Generated Mesh | User, On-Site Admin, Admins | Extend | UC-GU03, UC-GU04 | — |
| UC-OA01 | OA | Schedule Inspections | On-Site Admin | Include | UC-OA02 | — |
| UC-OA02 | OA | Auth | On-Site Admin | — | — | — | — |
| UC-OA03 | OA | Load Generated Meshes | On-Site Admin | Include | UC-OA04 | — |

# Specifications

**Title: Example - End-to-End Tour Load Latency**<br>
**Date last modified: Sept 13, 2026**

| | | |
|---|---|---|
| **Card** | **Requirement(s)** | - A Remote Viewer selecting a tour from the landing page shall see the 3D reconstruction begin rendering without a frustrating wait<br>- System must remain usable over standard consumer wifi/4G, not just on a local network |
| | **Specification** | The web client shall begin rendering the first 3D tile of a selected tour within 3 seconds of tour selection, measured on a 10 Mbps connection |
| **Conversation (details)** | **Derivation** | UX research suggests users abandon a load after ~3s of blank/spinner state; Cesium 3D Tiles supports progressive/streamed loading, so "first tile visible" is used instead of "fully loaded" as the meaningful threshold |
| | **Conditions / assumptions** | Tour has already been processed and published (tiles exist in storage); client has a stable connection ≥10 Mbps; cold cache (no CDN/browser cache warm-up) |
| **Confirmation** | **Quantity / units / precision** | Latency: seconds (s)<br>Precision: 0.1 s |
| | **Verification** | Test: From the landing page, select a published tour and start a stopwatch/browser performance timer on click; stop on first tile render (captured via browser dev tools Network/Performance tab). Repeat 10x on throttled 10 Mbps connection (Chrome DevTools network throttling) and confirm average and worst-case are under 3s. |

**Title: SP-GU01 - Live Walkthrough Tour High Responsivity**<br>
**Date last modified: Sept 18, 2026**

| | | |
|---|---|---|
| **Card** | **Requirement(s)** | - A Remote Viewer should be able to send commands to the robot and the robot move appropriately within reasonable delays<br>- System must remain usable over standard consumer wifi/4G, not just on a local network |
| | **Specification** | The web client shall begin rendering the first 3D tile of a selected tour within 3 seconds of tour selection, measured on a 10 Mbps connection |
| **Conversation (details)** | **Derivation** | UX research suggests users abandon a load after ~3s of blank/spinner state; Cesium 3D Tiles supports progressive/streamed loading, so "first tile visible" is used instead of "fully loaded" as the meaningful threshold |
| | **Conditions / assumptions** | Tour has already been processed and published (tiles exist in storage); client has a stable connection ≥10 Mbps; cold cache (no CDN/browser cache warm-up) |
| **Confirmation** | **Quantity / units / precision** | Latency: seconds (s)<br>Precision: 0.1 s |
| | **Verification** | Test: From the landing page, select a published tour and start a stopwatch/browser performance timer on click; stop on first tile render (captured via browser dev tools Network/Performance tab). Repeat 10x on throttled 10 Mbps connection (Chrome DevTools network throttling) and confirm average and worst-case are under 3s. |