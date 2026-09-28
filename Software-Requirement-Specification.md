This page documents the system's non-functional requirements (NFRs). That is, the quantified, testable thresholds that define how well the system must perform its functions, as opposed to what those functions are (see the User Stories page for the latter). Each requirement is tied to one or more use cases and is derived through a Card-Conversation-Confirmation format: an informal ask, its formalized requirement and the reasoning and assumptions used to derive it, and the objective test used to verify compliance. Requirements are organized by quality attribute (Performance, Security, Scalability, Capacity, Usability) and are traceable back to their originating use case via the Specification ID.

# Non-Functional Requirements and Deployable Architecture
<img width="75%" height="35%" alt="image" src="https://github.com/user-attachments/assets/64162d57-77db-43cd-a1e8-253e79a1a6bb" />

# Specifications Matrix
| Requirement | Specification ID | Subsystem(s)                                              | Related Card(s)                                                                        |
| ----------- | ---------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------- |
|             | SP-4.1.1         | RoamView App, API Gateway, Streaming Service, IOT Gateway | [Story-4.1](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/issues/27) |
|             | SP-4.1.2         | API Gateway                                               | [Story-4.1](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/issues/27) |
|             | SP-4.1.3         | RoamView App, API Gateway, Streaming Service              | [Story-4.1](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/issues/27) |
|             | SP-4.1.4         | API Gateway                                               | [Story-4.1](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/issues/27) |
|             | SP-4.1.5         | Streaming Service, IOT Gateway                            | [Story-4.1](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/issues/27) |
|             | SP-4.1.6         | Streaming Service, IOT Gateway                            | [Story-4.1](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/issues/27) |
|             | SP-4.1.7         | IOT Gateway                                               | [Story-4.1](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/issues/27) |
|             | SP-4.1.8         | Streaming Service                                         | [Story-4.1](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/issues/27) |
|             | SP-4.1.9         | API Gateway                                               | [Story-4.1](https://github.com/Capstone-Performative-Entrepreneurs/RoamView/issues/27) |
|             | UC-GU05          | User, On-Site Admin, Admins                               |                                                                                        |
|             | UC-GU06          | User, On-Site Admin, Admins                               |                                                                                        |
|             | UC-GU07          | Robot                                                     |                                                                                        |
|             | UC-GU08          | Robot                                                     |                                                                                        |
|             | UC-GU09          | User, On-Site Admin, Admins                               |                                                                                        |
|             | UC-OA01          | On-Site Admin                                             |                                                                                        |
|             | UC-OA02          | On-Site Admin                                             |                                                                                        |
|             | UC-OA03          | On-Site Admin                                             |                                                                                        |

# <u>SP-4.1.1</u> - Live Walkthrough Command Latency (Performance)
**Date last modified: Sept 27, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| -------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | Users, on-site admins and admins expect their live walkthrough experience to be responsive and have low latency. Specifically, a user who sees a wall while the robot approaches at top speed and issues a stop command should be able to bring the robot to a complete stop before hitting it.                                                                                                                                                                                                                                                                                                                                                                 |
|                            | **Specification**                | A control command sent from the app must be registered by the robot, passing through the API Gateway, Streaming Service and IOT Gateway, within 100 ms (95th percentile).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **Conversation (details)** | **Derivation**                   | Distance covered while the command is in flight, plus braking distance, must fit within the distance D at which the user must be able to stop:<br>`X × (L_video + Z + L_cmd) + X² / (2Y) ≤ D`<br>→ `L_cmd ≤ (D − X² / (2Y)) / X − L_video − Z`<br><br>`X = 0.5 m/s`, `Y = 1 m/s²`, `D = 0.45 m`, `L_video = 0.30 s`, `Z = 0.25 s`<br>`X² / (2Y) = 0.25 / 2 = 0.125 m` (braking distance)<br>`(0.45 − 0.125) / 0.5 = 0.65 s` (total time budget)<br>`L_cmd ≤ 0.65 − 0.30 − 0.25 = 0.10 s = 100 ms`                                                                                                                                                               |
|                            | **Conditions / assumptions**     | Indoor tour;<br>Flat ground;<br>Robot top speed, X = 0.5 m/s (hardware spec);<br>Braking deceleration, Y = 1 m/s² (hardware spec worked example), applied as soon as the command is registered;<br>Distance to stop, D = 0.45 m: **design decision**, same distance the LiDAR obstacle-detection spec is defined for;<br>Video delay, L_video = 300 ms: glass-to-glass target from the hardware spec (live video latency);<br>Hand-eye reaction, Z = 250 ms: **design assumption**, typical simple visual reaction time;<br>Network: local 802.11ac Wi-Fi, no cloud relay;<br>Command packets are tiny, so network latency matters here, not throughput (Mbps). |
| **Confirmation**           | **Quantity / units / precision** | Robot top speed: m/s, Precision ±0.05 m/s;<br>Braking deceleration: m/s², Precision ±0.1 m/s²;<br>Distance to stop, D: m, Precision ±0.05 m;<br>Video delay: ms, Precision ±20 ms;<br>Hand-eye reaction: ms, Precision ±50 ms;<br>Command latency: ms, Precision ±10 ms                                                                                                                                                                                                                                                                                                                                                                                         |
|                            | **Verification**                 | Test: After starting a mock tour view, send 50 stop commands from the app and record the time from send to registration at the IOT Gateway. Pass if the 95th percentile is ≤ 100 ms.                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

# <u>SP-4.1.2</u> - Live Walkthrough Robot Access Authorization (Security)
**Date last modified: Sept 27, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                                                                                                                                           |
| -------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | When doing live walkthroughs, only 1 legitimate, and currently authorized session can send control commands to the robot to avoid mismatching command which would negatively impact user experience.                                                                                                                                                                                                      |
|                            | **Specification**                | The API Gateway shall reject 100% of control commands whose session token is absent, malformed, expired, revoked, or tampered with, and shall not forward any rejected command to the robot.                                                                                                                                                                                                              |
| **Conversation (details)** | **Derivation**                   | `0 accepted requests from illegitimate, and non authorized sessions → 0% accepted invalid requests → 100% - 0% accepted requests = 100% rejected invalid requests`                                                                                                                                                                                                                                        |
|                            | **Conditions / assumptions**     | Attacker is on same network;<br>Attacker has no physical access to robot;<br>Network encrypts packets through TLS<br>Adaptive CPA (i.e: attacker knows encryption algorithm, but doesn't have access to secret key)                                                                                                                                                                                       |
| **Confirmation**           | **Quantity / units / precision** | Rejection rate: % over 50 forged or expired requests, Precision: ±1%                                                                                                                                                                                                                                                                                                                                      |
|                            | **Verification**                 | Test: After starting a mock tour view, send 10 commands in each category: no token, malformed token, expired token, revoked token (from a session that has released control), and a valid token with one altered byte. Confirm every response is a rejection and the API gateway as well as the IOT Gateway logs shows none reached the robot. Also send 10 valid commands and confirm they are accepted. |

# <u>SP-4.1.3</u> - Live Walkthrough Control Lease Scheduling (Scalability)
**Date last modified: Sept 27, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Card**                   | **Requirement(s)**               | Users want to reserve control of the robot at a known time in advance, and expect that no single person can take all the available time, so that everyone gets a turn. On-site admins expect to decide when the robot is available and how much of it each user can book, and to adjust the schedule as needed.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
|                            | **Specification**                | The system shall let an authorized user reserve control-lease blocks within the operable hours set by the On-Site Admin, reject any reservation that overlaps an existing block, and limit each user to B_max blocks per day, where a cancelled block still counts against B_max but frees its slot. Control shall be granted only during the holder's block and released at the end of the block, or after T_idle s without a valid control command. The On-Site Admin shall be able to change the operable hours, the block length and B_max, and to modify or remove existing blocks, without being subject to B_max. A reservation affected by an On-Site Admin change shall be cancelled without counting against the user's B_max.                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Conversation (details)** | **Derivation**                   | `T_idle = k × P = 1.5 × 120 s = 180 s`;<br>`T_block = m × T_room + T_handover = 1.2 × 300 + 60 = 420 s` (default, set by the On-Site Admin);<br>`N_slots = floor(H_op / T_block) = floor(28,800 / 420) = 68 blocks/day`;<br>`B_max = max(1, floor(N_slots / U_day)) = floor(68 / 20) = 3 blocks/user/day` (default, set by the On-Site Admin)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|                            | **Conditions / assumptions**     | Amount of robots: 1<br>Leasable hours, H_op = 8 h/day (default, set by the On-Site Admin; excludes charging and maintenance)<br>Expected control users, U_day = 20 users/day (traffic assumption, not measured)<br>Room inspection time, T_room ≈ 300 s<br>Longest legitimate pause, P ≈ 120 s (design assumption, not measured)<br>Handover time between blocks, T_handover = 60 s (design decision)<br>Idle safety factor, k = 1.5 (design decision)<br>Block margin factor, m = 1.2 (design decision)<br>A cancelled block counts against B_max (design decision)<br>On-Site Admin bookings and changes are exempt from B_max (design decision)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| **Confirmation**           | **Quantity / units / precision** | T_room: s, Precision ±30 s<br>T_idle: s, Precision ±30 s<br>T_block: s, Precision ±30 s<br>H_op: h, Precision ±0.5 h<br>U_day: users, Precision ±5<br>N_slots, B_max: integers, exact                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|                            | **Verification**                 | 1. Booking limit: as one user, reserve B_max blocks and confirm they are accepted; reserve one more and confirm it is rejected. Cancel one block, confirm the same user still cannot reserve another, and confirm a different user can take the freed slot.<br>2. Overlap: reserve a block as one user, try the same block as another user, and confirm it is rejected.<br>3. Admin controls: as On-Site Admin, change the operable hours, the block length and B_max, and modify an existing block, and confirm the schedule reflects each change. Confirm a regular user cannot do any of these.<br>4. Admin changes: as a user, reserve blocks up to B_max; as On-Site Admin, change the hours so one of them no longer fits. Confirm it is cancelled and the user can still reserve up to B_max blocks.<br>5. Admin exemption: as On-Site Admin, reserve more than B_max blocks and confirm they are accepted.<br>6. Block window: confirm a command sent outside the holder's block is rejected, and control is released at the end of the block despite continuous activity.<br>7. Idle: acquire control at the start of a block, send nothing for 300 s, and confirm control is released. |

# <u>SP-4.1.4</u> - Live Walkthrough Requests Limitation (Security)
**Date last modified: Sept 27, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------------------------- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | Users expect the robot to remain responsive throughout their scheduled block, and do not expect a denial-of-service (DoS) condition or degraded response time due to excessive or malicious request loads.                                                                                                                                                                                                                                                                                                                                                                                                                 |
|                            | **Specification**                | The API Gateway shall enforce a per-session rate limit of N_max requests per T_window seconds, for every session whether or not it holds the current block; any request beyond this limit shall be rejected with a 429 response and shall not be forwarded to the IOT Gateway or robot.                                                                                                                                                                                                                                                                                                                                    |
| **Conversation (details)** | **Derivation**                   | `N_max = c × f_control` where `f_control` = the maximum legitimate command rate a single user session can generate (bounded by human reaction time), and `c` = safety margin factor to tolerate bursts (e.g., double-tapping, network retries) without penalizing legitimate use.<br>`f_control = 1 / Z = 1 / 0.25 s = 4 requests/s` (Z from SP-4.1.1)<br>`N_max = c × (T_window / Z) = 2 × (1 / 0.25) = 8 requests per 1 s`                                                                                                                                                                                               |
|                            | **Conditions / assumptions**     | Control is granted to one block holder at a time (per SP-4.1.3);<br>Legitimate commands originate from human input (not scripted/automated at the client);<br>Reaction time, Z = 250 ms, carried over from SP-4.1.1;<br>Window, T_window = 1 s: **design decision**;<br>Burst factor, c = 2: **design decision**, chosen to accommodate UI retries/double sends;<br>Attacker may hold a valid session (insider) or attempt to flood without a valid token (rejection of invalid tokens is handled separately by SP-4.1.2).                                                                                                 |
| **Confirmation**           | **Quantity / units / precision** | T_window: s, Precision ±0.1 s;<br>Z: ms, Precision ±50 ms (per SP-4.1.1);<br>Burst factor c: unitless, Precision ±0.1;<br>N_max: requests, Precision ±1 request                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|                            | **Verification**                 | 1. Legitimate load: as the block holder, send commands at the human-paced rate (4 per second) for 60 s and confirm 0% are rejected.<br>2. Flood: from a single session, send requests at 5 × N_max (40 per second) for 10 s. Confirm every request beyond N_max in each window returns 429 and none reach the IOT Gateway (check the gateway logs).<br>3. Stability: during test 2, confirm the block holder's commands are still registered within the SP-4.1.1 latency budget (250 ms), so the flood doesn't degrade other sessions.                                                                                     |  |
|                            | **Verification**                 | Test 1 (legitimate load): Simulate a user session sending commands at the expected human-paced rate for T_window; confirm 0% of requests are rejected.<br>Test 2 (flood/DoS): From a single valid session, send requests at 5× N_max for T_window; confirm all requests beyond N_max return 429 and none reach the IOT Gateway (check gateway + IOT Gateway logs).<br>Test 3 (system stability): During Test 2, confirm the API Gateway's response time to *other* sessions/requests does not degrade beyond baseline latency (SP-4.1.1 threshold), demonstrating the flood doesn't cause cross-session denial of service. |

# <u>SP-4.1.5</u> - Live Walkthrough Minimum Stream Resolution (Performance)
**Date last modified: Sept 27, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | The user should be able to visually distinguish an average-size box from another box at a distance of 12 meters, 12 m being the assumed longest room dimension in scope, and this should still hold while the robot is moving.                                                                                                                                                                                                                                                                                    |
|                            | **Specification**                | The stream must be encoded and rendered at a minimum resolution of 426×240 pixels (derived floor: 277×156 px, rounded up to the next standard 16:9 tier) at a minimum of 50 fps.                                                                                                                                                                                                                                                                                                                                  |
| **Conversation (details)** | **Derivation**                   | **Resolution** (angular-resolution / Johnson-criteria style):<br>`θ_feature (rad) ≈ d / R`<br>`θ_pixel (rad) = FOV_h(rad) / Res_W`<br>Resolvability: `θ_feature / θ_pixel ≥ N_min` → `Res_W ≥ N_min × FOV_h(rad) × R / d`<br>`FOV_h = 66° = 1.152 rad` (Pi Camera Module 3, datasheet)<br>`R = 12 m`, `d = 0.3 m`, `N_min = 6 px`<br>→ `Res_W ≥ 6 × 1.152 × 12 / 0.3 ≈ 277 px`<br>`Res_H = Res_W × 9/16 ≈ 156 px` (native sensor is 4608×2592, exactly 16:9)<br>Next standard 16:9 tier above the floor: 426×240. |
|                            | **Conditions / assumptions**     | Camera: Raspberry Pi Camera Module 3 (standard): 66° HFOV / 41° VFOV, 4608×2592 native;<br>`R = 12 m`: assumed longest room dimension;<br>`d = 0.3 m`: assumed average box edge;<br>`N_min = 6 px`: design decision, recognition-level threshold;<br>`X_speed = 0.5 m/s`, `R_min = 0.45 m`: robot max speed and LiDAR obstacle-detection distance from the hardware spec;                                                                                                                                         |
| **Confirmation**           | **Quantity / units / precision** | d: 0.3 m, Precision ±0.05 m (pending confirmation);<br>R: 12 m, Precision ±0.5 m;<br>FOV_h: 66°, Precision ±1°;<br>N_min: 6 px, integer;<br>Res_W × Res_H: 426×240 px (floor 277×156 px);<br>FR: 50 fps, Precision ±1 fps                                                                                                                                                                                                                                                                                         |
|                            | **Verification**                 | Test: Place two 0.3 m boxes at 12 m with a known gap in a mock room. Stream at 426×240 and have 5 test subjects independently confirm they can distinguish the two boxes as separate objects. Pass if ≥90% succeed. Repeat at 256×144 (one tier below) to confirm it fails.                                                                                                                                                                                                                                       |

# <u>SP-4.1.6</u> - IOT Gateway Video Relay Capacity (Performance)
**Date last modified: Sept 27, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | The IOT Gateway must relay the robot's video feed to the Streaming Service without becoming a bottleneck, at the resolution/frame rate required for the user to distinguish objects (per SP-4.1.5).                                                                                                                                                                                                                                                                                            |
|                            | **Specification**                | The IOT Gateway must sustain ingress + egress bandwidth of `BW_gw` Mbps and hold no more than `M_gw` of buffer RAM, with negligible transcoding CPU (pass-through only).                                                                                                                                                                                                                                                                                                                       |
| **Conversation (details)** | **Derivation**                   | `D_raw = Res_W × Res_H × FR × bits_per_pixel` (uncompressed rate, from SP-4.1.5's Res/FR)<br>`D_encoded = D_raw / compression_ratio` (post-robot-side encoding, codec-dependent)<br>`BW_gw = D_encoded × (1 + O)` — O = protocol/network overhead margin (TLS, retransmits)<br>Since the Gateway only relays (no re-encode), ingress ≈ egress: `BW_gw` applies to both directions.<br>`M_gw = frame_size_encoded × N_buffer_frames` — small jitter buffer only, not a full frame-buffer stack. |
|                            | **Conditions / assumptions**     | Codec used by robot's onboard encoder: `Codec` (e.g., H.264);<br>Compression ratio: `compression_ratio` (codec/content-dependent, empirical);<br>Overhead margin, `O`: design decision;<br>Buffered frames, `N_buffer_frames`: kept minimal (1–2) to protect the latency budget in SP-4.1.1;<br>No transcoding at this hop — Gateway is pure relay (if this assumption changes, CPU budget must be added here).                                                                                |
| **Confirmation**           | **Quantity / units / precision** | BW_gw: Mbps, Precision ±`BW_gw'` Mbps;<br>M_gw: MB, Precision ±`M_gw'` MB;<br>N_buffer_frames: integer, ≤2                                                                                                                                                                                                                                                                                                                                                                                     |
|                            | **Verification**                 | Test: Run a mock tour at target Res/FR; measure actual ingress/egress throughput at the IOT Gateway under sustained load. Confirm 0 dropped frames and that added Gateway-hop latency stays within the budget allotted by SP-4.1.1 (i.e., relay itself isn't consuming the latency margin).                                                                                                                                                                                                    |

# <u>SP-4.1.7</u> - Streaming Service Transcoding Capacity (Performance)
**Date last modified: Sept 27, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| -------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | The Streaming Service must process and forward the video feed to the App without degrading resolution, frame rate, or introducing lag, at sustained load.                                                                                                                                                                                                                                                                                             |
|                            | **Specification**                | The Streaming Service must provide `P_ss` compute capacity and `M_ss` RAM to transcode/package the stream at target Res/FR, and sustain `BW_ss` Mbps outbound to the API Gateway.                                                                                                                                                                                                                                                                     |
| **Conversation (details)** | **Derivation**                   | `P_ss = encode_cost_per_frame(Res, Codec_out) × FR` — compute cost scales with resolution and chosen output codec<br>`M_ss = (frame_buffer_size × N_buffered_frames) + codec_working_set`, where `frame_buffer_size` derives from Res_W × Res_H × bits_per_pixel<br>`BW_ss = D_encoded_out × (1 + O)`, using the Streaming Service's own output encoding rate (may differ from the robot's if re-encoding to a different codec/bitrate for delivery). |
|                            | **Conditions / assumptions**     | Output codec: `Codec_out` (may match or differ from robot's ingest codec);<br>Buffered frames, `N_buffered_frames`: traded off against SP-4.1.1 latency budget;<br>Single viewer (per current scope) — no fan-out multiplier needed; revisit if concurrent viewing is added later;<br>Compute measured as sustained (steady-state), not burst/peak.                                                                                                   |
| **Confirmation**           | **Quantity / units / precision** | P_ss: vCPU cores or cycles/s, Precision ±`P_ss'`;<br>M_ss: MB, Precision ±`M_ss'` MB;<br>BW_ss: Mbps, Precision ±`BW_ss'` Mbps                                                                                                                                                                                                                                                                                                                        |
|                            | **Verification**                 | Test: Run a sustained mock tour at target Res/FR; monitor Streaming Service CPU and RAM utilization over the full duration (not just start-up spikes). Confirm both stay within budget and confirm 0 dropped/degraded frames at the API Gateway boundary.                                                                                                                                                                                             |

# <u>SP-4.1.8</u> - API Gateway Relay Capacity (Performance)
**Date last modified: Sept 27, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                               |
| -------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | The API Gateway must forward the stream (and session-authenticated control commands) to the App without adding perceptible delay or dropping data, at sustained load.                                                                                                                         |
|                            | **Specification**                | The API Gateway must sustain `BW_api` Mbps outbound to the App, handle `Conn_max` concurrent connections (stream + control channel), with `P_api`/`M_api` compute/RAM sufficient for auth-check and relay overhead only (no transcoding).                                                     |
| **Conversation (details)** | **Derivation**                   | `BW_api ≈ BW_ss` (pass-through of the Streaming Service's output, plus control-channel overhead, which is small relative to video)<br>`P_api`, `M_api` derived from per-connection auth/session-validation cost (per SP-4.1.2's token check) × active connections, not from video processing. |
|                            | **Conditions / assumptions**     | Single viewer, single robot in current scope → `Conn_max` = 1 stream connection + 1 control connection;<br>Auth check cost per request: from SP-4.1.2's verification logic;<br>No video re-encoding at this hop.                                                                              |
| **Confirmation**           | **Quantity / units / precision** | BW_api: Mbps, Precision ±`BW_api'` Mbps;<br>Conn_max: integer connections;<br>P_api/M_api: Precision ±`P_api'`/±`M_api'`                                                                                                                                                                      |
|                            | **Verification**                 | Test: Run a mock tour with simultaneous control commands (per SP-4.1.4) and stream relay active; confirm API Gateway CPU/RAM stay within budget and outbound stream bandwidth to the App matches BW_ss with no added drop rate.                                                               |

# <u>SP-4.1.9</u> - RoamView App Playback Capacity (Performance)
**Date last modified: Sept 27, 2026**

|                            |                                  |                                                                                                                                                                                                                                                                                                                                                                                                                   |
| -------------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Card**                   | **Requirement(s)**               | The user's device must be able to decode and render the incoming stream at the target resolution/frame rate smoothly, without stutter or dropped frames, for the client hardware the App is expected to run on.                                                                                                                                                                                                   |
|                            | **Specification**                | The App must run on client hardware providing at least `P_app` decode-capable compute and `M_app` RAM, and must sustain `BW_app` Mbps inbound without buffering beyond `N_client_buffer` frames.                                                                                                                                                                                                                  |
| **Conversation (details)** | **Derivation**                   | `P_app = decode_cost_per_frame(Res, Codec_out) × FR` — decode is typically cheaper than encode for the same codec, but still resolution/FR-dependent<br>`M_app = (frame_buffer_size × N_client_buffer) + decoder_working_set + render_buffer`<br>`BW_app ≈ BW_api` (inbound matches Gateway's outbound).                                                                                                          |
|                            | **Conditions / assumptions**     | Target client device class: `Device_class` (needs to be stated — e.g., "modern smartphone/laptop browser," "dedicated tablet") since decode capability varies widely;<br>Hardware-accelerated decode assumed available for `Codec_out` (if not, CPU cost rises significantly — flag as a risk if unconfirmed);<br>Client buffer, `N_client_buffer`: traded off against the end-to-end latency budget in SP-4.1.1. |
| **Confirmation**           | **Quantity / units / precision** | P_app: Precision ±`P_app'`;<br>M_app: MB, Precision ±`M_app'` MB;<br>BW_app: Mbps, Precision ±`BW_app'` Mbps;<br>N_client_buffer: integer frames                                                                                                                                                                                                                                                                  |
|                            | **Verification**                 | Test: On the minimum-spec target device (per `Device_class`), run a sustained mock tour at target Res/FR; monitor device CPU/RAM and confirm playback shows 0 dropped/stuttered frames over the tour duration, and end-to-end latency (device receipt to render) stays within the SP-4.1.1 budget.                                                                                                                |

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