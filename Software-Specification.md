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

# SP-GU01 - Live Walkthrough Responsivity and Latency
**Date last modified: Sept 19, 2026**

| | | |
|---|---|---|
| **Card** | **Requirement(s)** | User should send decelerating command within `result formula for calculating braking seconds with X, Y and Z before the robot hits the wall` seconds when approaching a wall at top speed of X m/s to come to a complete stop (v = 0 m/s) before hitting the wall. |
| | **Specification** | The robot must register the command within `result of formula for calculating the time for the robot to register command with X, Y and Z` ms. |
| **Conversation (details)** | **Derivation** | `formula for calculating the time for registry with X, Y and Z` |
| | **Conditions / assumptions** | Indoor tour;<br>Flat ground;<br>Robot Top Speed **X**;<br>Robot Acceleration **Y**;<br>Hand-eye reaction **Z**;<br>Network Speed **R**|
| **Confirmation** | **Quantity / units / precision** | Robot Top Speed: m/s, Precision: ±**X'** m/s;<br>Robot Acceleration: m/s^2, Precision ±**Y'** m/s²;<br>Hand-eye reaction: ms, Precision: ±**Z'** ms;<br>Network Speed: Mbps, Precision: ±**R'** Mbps|
| | **Verification** | Test: After starting a mock tour view, send request to IOT gateway and in the Dev Tools, send a command and assert that its response came within `result of formula for calculating the time for the robot to register command with X, Y and Z`|