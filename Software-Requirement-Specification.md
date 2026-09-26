This page documents the system's non-functional requirements (NFRs). That is, the quantified, testable thresholds that define how well the system must perform its functions, as opposed to what those functions are (see the User Stories page for the latter). Each requirement is tied to one or more use cases and is derived through a Card-Conversation-Confirmation format: an informal ask, its formalized requirement and the reasoning and assumptions used to derive it, and the objective test used to verify compliance. Requirements are organized by quality attribute (Performance, Security, Scalability, Capacity, Usability) and are traceable back to their originating use case via the Specification ID.

# Non-Functional Requirements and Deployable Architecture
<img width="75%" height="35%" alt="image" src="https://github.com/user-attachments/assets/64162d57-77db-43cd-a1e8-253e79a1a6bb" />

# Specifications Matrix
| Requirement | Specification ID | Subsystem(s)                | Related Card(s) |
| ----------- | ---------------- | --------------------------- | --------------- |
|             | UC-GU01          | User, On-Site Admin, Admins |                 |
|             | UC-GU02          | User, On-Site Admin, Admins |                 |
|             | UC-GU03          | User, On-Site Admin, Admins |                 |
|             | UC-GU04          | User, On-Site Admin, Admins |                 |
|             | UC-GU05          | User, On-Site Admin, Admins |                 |
|             | UC-GU06          | User, On-Site Admin, Admins |                 |
|             | UC-GU07          | Robot                       |                 |
|             | UC-GU08          | Robot                       |                 |
|             | UC-GU09          | User, On-Site Admin, Admins |                 |
|             | UC-OA01          | On-Site Admin               |                 |
|             | UC-OA02          | On-Site Admin               |                 |
|             | UC-OA03          | On-Site Admin               |                 |

# <u>SP-GU01.01</u> - Live Walkthrough Latency (Performance)
**Date last modified: Sept 19, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                    |
| -------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Card**                   | **Requirement(s)**               | User should send decelerating command within `result formula for calculating braking seconds with X, Y and Z before the robot hits the wall` seconds when approaching a wall at top speed of X m/s to come to a complete stop (v = 0 m/s) before hitting the wall. |
|                            | **Specification**                | The robot must register the command within `result of formula for calculating the time for the robot to register command with X, Y and Z` ms.                                                                                                                      |
| **Conversation (details)** | **Derivation**                   | `formula for calculating the time for registry with X, Y and Z`                                                                                                                                                                                                    |
|                            | **Conditions / assumptions**     | Indoor tour;<br>Flat ground;<br>Robot Top Speed: **X**;<br>Robot Acceleration: **Y**;<br>Hand-eye reaction: **Z**;<br>Network Speed: **R**                                                                                                                         |
| **Confirmation**           | **Quantity / units / precision** | Robot Top Speed: m/s, Precision: ±**X'** m/s;<br>Robot Acceleration: m/s², Precision ±**Y'** m/s²;<br>Hand-eye reaction: ms, Precision: ±**Z'** ms;<br>Network Speed: Mbps, Precision: ±**R'** Mbps                                                                |
|                            | **Verification**                 | Test: After starting a mock tour view, send request to IOT gateway and in the Dev Tools, send a command and assert that its response came within `result of formula for calculating the time for the robot to register command with X, Y and Z`                    |

# <u>SP-GU01.02</u> - Live Walkthrough Robot Access Authorization (Security)
**Date last modified: Sept 19, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                                                                                                                                           |
| -------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | Only 1 legitimate, and currently authorized session can send control commands to the robot.                                                                                                                                                                                                                                                                                                               |
|                            | **Specification**                | The system shall reject 100% of control commands whose session token is absent, malformed, expired, revoked, or tampered with, and shall not forward any rejected command to the robot.                                                                                                                                                                                                                   |
| **Conversation (details)** | **Derivation**                   | `0 accepted requests from illegitimate, and non authorized sessions → 0% accepted invalid requests → 100% - 0% accepted requests = 100% rejected invalid requests`                                                                                                                                                                                                                                        |
|                            | **Conditions / assumptions**     | Attacker is on same network;<br>Attacker has no physical access to robot;<br>Network encrypts packets through TLS<br>Adaptive CPA (i.e: attacker knows encryption algorithm, but doesn't have access to secret key)                                                                                                                                                                                       |
| **Confirmation**           | **Quantity / units / precision** | Rejection rate: % over 50 forged or expired requests, Precision: ±1%                                                                                                                                                                                                                                                                                                                                      |
|                            | **Verification**                 | Test: After starting a mock tour view, send 10 commands in each category: no token, malformed token, expired token, revoked token (from a session that has released control), and a valid token with one altered byte. Confirm every response is a rejection and the API gateway as well as the IOT Gateway logs shows none reached the robot. Also send 10 valid commands and confirm they are accepted. |

# <u>SP-GU01.03</u> - Live Walkthrough Control Lease (Scalability)
**Date last modified: Sept 20, 2026**

|                            |                                  |                                                                                                                                                                                                                                  |
| -------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | Control is released when the holder is inactive for T_idle s, or has held it for T_max s regardless of activity.                                                                                                                 |
|                            | **Specification**                | The system shall release control after T_idle s without a valid control command, and after T_max s total regardless of activity.                                                                                                 |
| **Conversation (details)** | **Derivation**                   | `T_idle = k × P = 1.5 × 120 s = 180 s`;<br>`T_max = m × T_room = 1.2 × 300 s = 360 s`                                                                                                                                            |
|                            | **Conditions / assumptions**     | Amount of robots: 1<br>Room inspection time, T ≈ 300s<br>Longest legitimate pause, P ≈ 120 s (design assumption, not measured)<br>Idle safety factor, k = 1.5 (design decision)<br>Tour margin factor, m = 1.2 (design decision) |
| **Confirmation**           | **Quantity / units / precision** | Room inspection time, T_room: s, Precision ±30 s<br>T_max: s, Precision ±30 s<br> T_idle: s,  Precision ±30 s                                                                                                                    |
|                            | **Verification**                 | 1. Idle: acquire control, send nothing for 300 s. Confirm the control is released.<br>2. Cap: Confirm control is released at 360 s despite continuous activity.                                                                  |

# <u>SP-GU01.04</u> - Live Walkthrough Requests Limitation (Security)
**Date last modified: Sept 20, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU02.01</u> - Auth Limitation (Security)
**Date last modified: Sept 19, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU02.02</u> - Auth Data Capacity (Capacity)
**Date last modified: Sept 20, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU03-GU04.01</u> - Mesh Load Speed (Usability)
**Date last modified: Sept 20, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU03-GU04.02</u> - Mesh Reload Speed (Usability)
**Date last modified: Sept 20, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU05.01</u> - Mesh History Loading Speed (Usability)
**Date last modified: Sept 20, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU05.02</u> - Mesh History Reloading Speed (Usability)
**Date last modified: Sept 22, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU05.03</u> - Mesh History Storing Limitation (Capacity)
**Date last modified: Sept 22, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU06.01</u> - Compare Mesh Version Loading Speed (Usability)
**Date last modified: Sept 22, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU06.02</u> - Compare Mesh Version Reloading Speed (Usability)
**Date last modified: Sept 22, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU07.01</u> - Send Video Stream Latency (Performance)
**Date last modified: Sept 22, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU07.02</u> - Send Video Stream Bit Rate (Performance)
**Date last modified: Sept 22, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU08.01</u> - Save Video Recording (Capacity)
**Date last modified: Sept 22, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU08.02</u> - Save Video Recording Job Max Time (Usability)
**Date last modified: Sept 22, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |

# <u>SP-GU09.01</u> - Annotate Generated Mesh Latency (Performance)
**Date last modified: Sept 22, 2026**

|                            |                                  |     |
| -------------------------- | -------------------------------- | --- |
| **Card**                   | **Requirement(s)**               | ... |
|                            | **Specification**                | ... |
| **Conversation (details)** | **Derivation**                   | ... |
|                            | **Conditions / assumptions**     | ... |
| **Confirmation**           | **Quantity / units / precision** | ... |
|                            | **Verification**                 | ... |