# Use Cases
| ID | Diagram | Use Case | Actor(s) | Relationship | Related ID | Related Specification ID(s) |
|---|---|---|---|---|---|---|
| UC-GU01 | GU | Live Walkthrough | User, On-Site Admin, Admins | Include | UC-GU08 | **SP-GU01.01**,<br>**SP-GU01.02**,<br>**SP-GU01.03** |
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

# <u>SP-GU01.01</u> - Live Walkthrough Latency (performance)
**Date last modified: Sept 19, 2026**

| | | |
|---|---|---|
| **Card** | **Requirement(s)** | User should send decelerating command within `result formula for calculating braking seconds with X, Y and Z before the robot hits the wall` seconds when approaching a wall at top speed of X m/s to come to a complete stop (v = 0 m/s) before hitting the wall. |
| | **Specification** | The robot must register the command within `result of formula for calculating the time for the robot to register command with X, Y and Z` ms. |
| **Conversation (details)** | **Derivation** | `formula for calculating the time for registry with X, Y and Z` |
| | **Conditions / assumptions** | Indoor tour;<br>Flat ground;<br>Robot Top Speed: **X**;<br>Robot Acceleration: **Y**;<br>Hand-eye reaction: **Z**;<br>Network Speed: **R**|
| **Confirmation** | **Quantity / units / precision** | Robot Top Speed: m/s, Precision: ±**X'** m/s;<br>Robot Acceleration: m/s², Precision ±**Y'** m/s²;<br>Hand-eye reaction: ms, Precision: ±**Z'** ms;<br>Network Speed: Mbps, Precision: ±**R'** Mbps|
| | **Verification** | Test: After starting a mock tour view, send request to IOT gateway and in the Dev Tools, send a command and assert that its response came within `result of formula for calculating the time for the robot to register command with X, Y and Z`|

# <u>SP-GU01.02</u> - Live Walkthrough Robot Authorization (security)
**Date last modified: Sept 19, 2026**

| | | |
|---|---|---|
| **Card** | **Requirement(s)** | Only 1 legitimate, and currently authorized session can send control commands to the robot.|
| | **Specification** | The system shall reject 100% of control commands whose session token is absent, malformed, expired, revoked, or tampered with, and shall not forward any rejected command to the robot. |
| **Conversation (details)** | **Derivation** | `0 accepted requests from illegitimate, and non authorized sessions → 0% accepted invalid requests → 100% - 0% accepted requests = 100% rejected invalid requests` |
| | **Conditions / assumptions** | Attacker is on same network;<br>Attacker has no physical access to robot;<br>Network encrypts packets through TLS<br>Adaptive CPA (i.e: attacker knows encryption algorithm, but doesn't have access to secret key)|
| **Confirmation** | **Quantity / units / precision** | Rejection rate: % over 50 forged or expired requests, Precision: ±1%|
| | **Verification** | Test: After starting a mock tour view, send 10 commands in each category: no token, malformed token, expired token, revoked token (from a session that has released control), and a valid token with one altered byte. Confirm every response is a rejection and the API gateway as well as the IOT Gateway logs shows none reached the robot. Also send 10 valid commands and confirm they are accepted.|

# <u>SP-GU01.03</u> - Live Walkthrough Control Lease (security)
**Date last modified: Sept 19, 2026**

| | | |
|---|---|---|
| **Card** | **Requirement(s)** | Control is released when the holder is inactive for T_idle s, or has held it for T_max s regardless of activity.|
| | **Specification** | The system shall release control after 300 s without a valid control command, and after [X] s total regardless of activity, and shall reject 100% of control commands from non-controlling sessions. |
| **Conversation (details)** | **Derivation** | `0 accepted requests from illegitimate, and non authorized sessions → 0% accepted invalid requests → 100% - 0% accepted requests = 100% rejected invalid requests` |
| | **Conditions / assumptions** | |
| **Confirmation** | **Quantity / units / precision** | Rejection rate: % over 50 forged or expired requests, Precision: ±0.01%;<br>Inactivity time: mins, Precision ±0.01 min;<br>Requests Per Seconds: rps, Precision ±1|
| | **Verification** | Test: After starting a mock tour view, send 10 commands in each category: no token, malformed token, expired token, revoked token (from a session that has released control), and a valid token with one altered byte. Confirm every response is a rejection and the API gateway as well as the IOT Gateway logs shows none reached the robot. Also send 10 valid commands and confirm they are accepted.|