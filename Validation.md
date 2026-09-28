<html><head></head><body><h1><span>Validation</span></h1><p><span>This page documents how RoamView’s software specifications will be verified through measurable, repeatable tests, preferably before final deployment.</span></p><p><span>For each specification, the test procedure defines:</span></p><ul><li><p><strong><span>Setup and tools:</span></strong><span> The environment and equipment needed.</span></p></li><li><p><strong><span>Steps:</span></strong><span> Instructions for executing the test.</span></p></li><li><p><strong><span>Measurements:</span></strong><span> The quantities, units and precision used.</span></p></li><li><p><strong><span>Pass/fail criteria:</span></strong><span> The results required to satisfy the specification.</span></p></li><li><p><strong><span>Risks and intermediate tests:</span></strong><span> Missing information, testing limitations and methods for testing before full integration.</span></p></li></ul><p><span>Each test references its corresponding specification in the </span><a href="https://github.com/Capstone-Performative-Entrepreneurs/RoamView/wiki/Software-Requirement-Specification"><span>Software Requirement Specification</span></a><span>. Any changes to a specification or its verification method must be reflected in the Requirement–Specification Tracing table.</span></p>
</body></html>

# Verification Matrix

| Specification ID | Test ID | Verification |
|---|---|---|
| SP-4.1.1 | VT-4.1.1 | Live Walkthrough Latency |
| SP-4.1.2 | VT-4.1.2 | Live Walkthrough Robot Access Authorization |
| SP-4.1.3 | VT-4.1.3 | Live Walkthrough Control Lease |
| SP-4.1.4 | VT-4.1.4 | Live Walkthrough Requests Limitation |
| SP-4.1.5 | VT-4.1.5 | Live Walkthrough Minimum Stream Resolution |
| SP-4.1.6 | VT-4.1.6 | IoT Gateway Video Relay Capacity |
| SP-4.1.7 | VT-4.1.7 | Streaming Service Transcoding Capacity |
| SP-4.1.8 | VT-4.1.8 | API Gateway Relay Capacity |
| SP-4.1.9 | VT-4.1.9 | RoamView App Playback Capacity |

<h1 data-pm-slice="1 3 []"><span>SP-4.1.1 — Live Walkthrough Latency</span></h1><p><strong><span>Test ID:</span></strong><span> VT-4.1.1</span><br><strong><span>Date last modified:</span></strong><span> Sept 27, 2026</span></p>
Section | Field | Description
-- | -- | --
Test definition | Objective | Measure the time between sending a control command from the App and registration of that command at the robot-side receiver.
  | Setup and tools | Running App, API Gateway, IoT Gateway and robot-side receiver or mock. Use an automated command sender, unique command IDs and timestamped logs. Configure the network conditions specified in SP-4.1.1.
Procedure | Steps | 1. Establish an authorized session and start a mock tour.2. Record the network configuration and confirm the receiver is ready.3. Send 30 commands at a permitted rate, each with a unique ID.4. Record each command’s send time and matching receiver-registration time.5. Calculate the delay for each command and report the mean, maximum and any missing commands.6. Repeat under each specified network condition.
Confirmation | Quantity / units / precision | Command-registration latency: ms. Network bandwidth: Mbps. Record timestamp resolution and clock-synchronization uncertainty; both must support comparison against the specified latency limit.
  | Pass/fail criteria | All commands are registered within the latency limit defined in SP-4.1.1. Missing commands count as failures. The numerical limit remains TBD in the specification.
Feasibility | Risks / required clarification | Finalize the latency formula and its input values. A gateway response alone does not prove robot registration. Timestamps from different devices require synchronized clocks with measured uncertainty.
  | Intermediate / integrated test | Use an instrumented mock receiver before robot integration. Repeat with the real robot receiver and representative network conditions.



# SP-4.1.2 — Live Walkthrough Robot Access Authorization

**Test ID:** VT-4.1.2  
**Date last modified:** Sept 27, 2026

| Section | Field | Description |
|---|---|---|
| **Test definition** | **Objective** | |
| | **Setup and tools** | |
| **Procedure** | **Steps** | |
| **Confirmation** | **Quantity / units / precision** | |
| | **Pass/fail criteria** | |
| **Feasibility** | **Risks / required clarification** | |
| | **Intermediate / integrated test** | |

# SP-4.1.3 — Live Walkthrough Control Lease

**Test ID:** VT-4.1.3  
**Date last modified:** Sept 27, 2026

| Section | Field | Description |
|---|---|---|
| **Test definition** | **Objective** | |
| | **Setup and tools** | |
| **Procedure** | **Steps** | |
| **Confirmation** | **Quantity / units / precision** | |
| | **Pass/fail criteria** | |
| **Feasibility** | **Risks / required clarification** | |
| | **Intermediate / integrated test** | |

# SP-4.1.4 — Live Walkthrough Requests Limitation

**Test ID:** VT-4.1.4  
**Date last modified:** Sept 27, 2026

| Section | Field | Description |
|---|---|---|
| **Test definition** | **Objective** | |
| | **Setup and tools** | |
| **Procedure** | **Steps** | |
| **Confirmation** | **Quantity / units / precision** | |
| | **Pass/fail criteria** | |
| **Feasibility** | **Risks / required clarification** | |
| | **Intermediate / integrated test** | |

# SP-4.1.5 — Live Walkthrough Minimum Stream Resolution

**Test ID:** VT-4.1.5  
**Date last modified:** Sept 27, 2026

| Section | Field | Description |
|---|---|---|
| **Test definition** | **Objective** | |
| | **Setup and tools** | |
| **Procedure** | **Steps** | |
| **Confirmation** | **Quantity / units / precision** | |
| | **Pass/fail criteria** | |
| **Feasibility** | **Risks / required clarification** | |
| | **Intermediate / integrated test** | |

# SP-4.1.6 — IoT Gateway Video Relay Capacity

**Test ID:** VT-4.1.6  
**Date last modified:** Sept 27, 2026

| Section | Field | Description |
|---|---|---|
| **Test definition** | **Objective** | |
| | **Setup and tools** | |
| **Procedure** | **Steps** | |
| **Confirmation** | **Quantity / units / precision** | |
| | **Pass/fail criteria** | |
| **Feasibility** | **Risks / required clarification** | |
| | **Intermediate / integrated test** | |

# SP-4.1.7 — Streaming Service Transcoding Capacity

**Test ID:** VT-4.1.7  
**Date last modified:** Sept 27, 2026

| Section | Field | Description |
|---|---|---|
| **Test definition** | **Objective** | |
| | **Setup and tools** | |
| **Procedure** | **Steps** | |
| **Confirmation** | **Quantity / units / precision** | |
| | **Pass/fail criteria** | |
| **Feasibility** | **Risks / required clarification** | |
| | **Intermediate / integrated test** | |

# SP-4.1.8 — API Gateway Relay Capacity

**Test ID:** VT-4.1.8  
**Date last modified:** Sept 27, 2026

| Section | Field | Description |
|---|---|---|
| **Test definition** | **Objective** | |
| | **Setup and tools** | |
| **Procedure** | **Steps** | |
| **Confirmation** | **Quantity / units / precision** | |
| | **Pass/fail criteria** | |
| **Feasibility** | **Risks / required clarification** | |
| | **Intermediate / integrated test** | |

# SP-4.1.9 — RoamView App Playback Capacity

**Test ID:** VT-4.1.9  
**Date last modified:** Sept 27, 2026

| Section | Field | Description |
|---|---|---|
| **Test definition** | **Objective** | |
| | **Setup and tools** | |
| **Procedure** | **Steps** | |
| **Confirmation** | **Quantity / units / precision** | |
| | **Pass/fail criteria** | |
| **Feasibility** | **Risks / required clarification** | |
| | **Intermediate / integrated test** | |