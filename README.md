# EXP 5: Comparing Prompting Techniques Through Engineering Problem-Solving Scenarios

### DATE: 24-11-2026

### REGISTER NUMBER : 212224060156

# 1. AIM

To design, architect, implement, test, and document an automated **IoT-Enabled RFID Attendance Management System** using **Prompt Chaining**. This lab exercise demonstrates how breaking a complex, multi-layered hardware and software engineering problem into sequential, interconnected prompts—augmented with targeted prompt engineering techniques—reduces hallucinations, enforces strict latency and reliability constraints, and produces modular, production-ready code and documentation.

---

# 2. SCENARIO / PROBLEM STATEMENT

Universities, colleges, and large corporate campuses frequently rely on manual roll calls, paper sign-in sheets, or basic barcode scanners to track daily attendance. In a campus environment with 5,000+ students and dozens of concurrent sessions, these legacy methods create severe operational bottlenecks:

1. **Instructional Time Loss:** Manual roll calls consume 10–15 minutes per lecture, resulting in thousands of lost teaching hours across an academic semester.
2. **Proxy Attendance ("Buddy Punching"):** Paper registers lack automated identity verification, making it easy for students to sign in on behalf of absent peers.
3. **Data Entry Errors & Administrative Delays:** Manually transcribing paper sheets into central ERP spreadsheets introduces human error and delays attendance shortage alerts.
4. **Network Vulnerability:** Cloud-dependent attendance terminals fail completely during campus Wi-Fi outages, causing lost records and long queues at classroom entrances.

To resolve these challenges, the institution requires an **RFID-Based Smart Attendance System**. Every student is issued a unique 13.56 MHz passive RFID card. When tapped against a classroom reader, the system must authenticate the card UID, prevent accidental double-taps (debouncing), classify the scan as `PRESENT` or `LATE` based on the scheduled session start time, trigger immediate audio-visual feedback (LED and buzzer), and buffer records locally in non-volatile memory whenever the network disconnects.

Rather than prompting an LLM to build the entire system in one massive query, you will execute an **8-Stage Prompt Chain**, where the structured output of Stage $N$ becomes the direct context for Stage $N+1$.

### Prompt Chain Workflow
```text
Problem ──▶ Requirement Analysis ──▶ Architecture ──▶ Algorithm ──▶ Flowchart ──▶ Python Code ──▶ Testing ──▶ Documentation
```

---

# 3. PROMPT ENGINEERING TECHNIQUES USED

| Technique | Applied In | Purpose |
| :--- | :--- | :--- |
| **Prompt Chaining** | All 8 Stages | Decomposes a full IoT software lifecycle into sequential stages where Output $N$ feeds directly into Prompt $N+1$. |
| **Persona Pattern** | Stage 1 & Stage 6 | Anchors the model in specific domain expertise (IoT Solutions Architect, Senior Python Backend Engineer). |
| **Tabular / Output Format Prompting** | Stage 2 | Enforces a structured, traceable Markdown table separating Functional and Non-Functional requirements with priorities. |
| **Constraint Prompting** | Stage 3 | Restricts the architecture to realistic edge hardware (ESP32 + MFRC522), sub-second latency, and offline fault tolerance. |
| **Chain-of-Thought (CoT)** | Stage 4 | Forces explicit step-by-step logical and mathematical reasoning for debouncing, late-entry classification, and offline sync. |
| **Structured Output Prompting** | Stage 5 | Directs the model to generate valid Mermaid.js flowchart syntax that renders natively on GitHub. |
| **Few-Shot Prompting** | Stage 7 | Provides concrete unit-test examples to enforce consistent `unittest` structure across all edge cases. |
| **Audience-Targeted Summarization** | Stage 8 | Tailors the final operational documentation specifically for campus IT administrators and junior developers. |

---

# 4. STEP-BY-STEP PROMPT CHAIN EXECUTION

### STAGE 1: PROBLEM DEFINITION
**Technique Used:** Persona Pattern + Context Prompting

> **Prompt 1:**  
> *"Act as an IoT Solutions Architect. Define the core operational problems of manual attendance tracking in a 5,000-student university campus. Detail 4 major pain points (time loss, proxy attendance, administrative overhead, and lack of real-time alerts) and formulate a clear, measurable engineering objective for an RFID-Based Smart Attendance System."*

**Output 1 (Detailed Problem Definition):**  
Manual attendance tracking across a large university campus introduces four critical failure points:
* **Time Loss:** Calling out names in a 60-student lecture hall consumes roughly 10 minutes per class, reducing effective instruction time by up to 15%.
* **Proxy Attendance:** Paper sign-in sheets cannot verify physical presence, allowing peers to forge signatures for absent students.
* **Administrative Overhead:** Faculty and clerical staff spend hours manually entering attendance sheets into institutional databases, introducing transcription errors.
* **Lack of Real-Time Visibility:** Chronic absenteeism is only detected during monthly audits, preventing timely academic intervention.

**Engineering Objective:** Design and implement an automated, fault-tolerant RFID Attendance System that authenticates passive 13.56 MHz RFID tags in $\le 500\text{ ms}$, classifies arrivals as `PRESENT` or `LATE` against a configurable grace period, prevents duplicate scans via a 60-second debounce window, and guarantees zero data loss during Wi-Fi outages via local offline buffering.

---

### STAGE 2: REQUIREMENT ANALYSIS
**Technique Used:** Context Injection (from Stage 1) + Tabular Format Prompting

> **Prompt 2:**  
> *"Using the problem definition from Stage 1, generate a comprehensive Requirement Analysis for the RFID Attendance System. Output a Markdown table with columns: Req ID, Category (Functional / Non-Functional), Priority (High/Medium), and Description. Include 6 Functional Requirements and 4 Non-Functional Requirements."*

**Output 2:**

| Req ID | Category | Priority | Description |
| :--- | :--- | :--- | :--- |
| **FR-01** | Functional | High | Read unique 13.56 MHz RFID tag UIDs and authenticate them against a registered student/employee directory. |
| **FR-02** | Functional | High | Enforce a **Debounce Window** (default: 60 seconds) to ignore accidental double-taps from the same RFID card. |
| **FR-03** | Functional | High | Automatically classify attendance as `PRESENT` (within grace period) or `LATE` (after grace period). |
| **FR-04** | Functional | High | Provide instant hardware feedback: Green LED + 1 short beep (Success), Yellow LED + 1 beep (Duplicate), Red LED + 2 long beeps (Unregistered). |
| **FR-05** | Functional | High | Buffer attendance records locally in non-volatile storage when the network is offline and auto-sync upon reconnection. |
| **FR-06** | Functional | Medium | Compute individual attendance percentages and generate session summary reports (Present, Late, Absent counts). |
| **NFR-01** | Non-Functional | High | **Latency:** End-to-end scan-to-feedback response time must be $\le 500\text{ ms}$. |
| **NFR-02** | Non-Functional | High | **Security:** All tag UIDs and timestamps must be transmitted over TLS/HTTPS or encrypted MQTT (TLS 1.2+). |
| **NFR-03** | Non-Functional | High | **Reliability:** System must maintain $99.9\%$ uptime with zero lost attendance events during temporary Wi-Fi drops. |
| **NFR-04** | Non-Functional | Medium | **Scalability:** Backend ingestion service must handle at least 100 concurrent classroom readers during peak class transitions. |

---

### STAGE 3: SYSTEM ARCHITECTURE
**Technique Used:** Constraint Prompting

> **Prompt 3:**  
> *"Based on the requirements in Stage 2, design a 4-layer IoT System Architecture for the RFID Attendance System. Constraints: (1) Use low-cost edge hardware (ESP32 + MFRC522), (2) Explicitly explain how offline caching and synchronization work, (3) Ensure encrypted communication, and (4) Detail both hardware and software components for each layer."*

**Output 3:**

* **Layer 1: Edge Hardware & Perception Layer**
  * **RFID Reader Module:** MFRC522 (13.56 MHz) connected via SPI to read passive MIFARE Classic cards/keyfobs.
  * **Microcontroller:** ESP32 Wi-Fi/BLE MCU handling SPI polling, local debounce checks, RTC timestamping, and peripheral control.
  * **Feedback Peripherals:** Tri-color status LED (Green/Yellow/Red), active piezo buzzer, and a 0.96-inch I2C OLED display showing student name and attendance status.
* **Layer 2: Edge Storage & Network Transport Layer**
  * **Offline Buffer:** ESP32 LittleFS/SPIFFS flash storage (or local SQLite on a Raspberry Pi gateway) storing unsent JSON attendance payloads as a FIFO queue during Wi-Fi outages.
  * **Secure Transport:** MQTT over TLS (port 8883) or HTTPS REST APIs with JWT/API-key authentication for real-time transmission and background batch syncing.
* **Layer 3: Application & Business Logic Layer**
  * **Ingestion Service:** Python-based backend service validating UIDs, applying session schedules, computing `PRESENT`/`LATE` status, and deduplicating synced offline logs.
  * **Database:** Relational database (PostgreSQL) storing user profiles, classroom schedules, and immutable attendance logs.
* **Layer 4: Presentation & Analytics Layer**
  * **Admin & Faculty Dashboard:** Web portal displaying live classroom occupancy, late-arrival trends, automated low-attendance alerts ($<75\%$), and CSV/PDF export tools.

---

### STAGE 4: ALGORITHM DESIGN
**Technique Used:** Chain-of-Thought (CoT) Prompting

> **Prompt 4:**  
> *"Design the core attendance processing algorithm for the Ingestion & Edge Control Logic. Think step-by-step: First define the inputs and state variables, then handle unregistered card rejection, then apply the debounce check, then show the mathematical rule for PRESENT vs. LATE classification, and finally detail the online-commit vs. offline-buffer logic."*

**Output 4:**
1. **Inputs & State:**
   * Incoming scan event: `(uid, scan_time)` where $t_{\text{scan}}$ is the scan timestamp.
   * Registered directory: `Users` mapping `uid -> name`.
   * Session parameters: session start time $t_{\text{start}}$, grace period $T_{\text{grace}}$ (e.g., $15\text{ minutes} = 900\text{ seconds}$), and debounce window $W_{\text{debounce}}$ (e.g., $60\text{ seconds}$).
   * State dictionaries: `last_scan_time[uid]` ($t_{\text{last}}$), `attendance_log`, `offline_queue`, and boolean `network_online`.
2. **Step 1 (Authentication Check):**
   * If `uid` is not in `Users`, reject the scan immediately, return status `UNREGISTERED`, and trigger Red LED + 2 long beeps.
3. **Step 2 (Debounce Check):**
   * If `uid` exists in `last_scan_time`, calculate elapsed time $\Delta t = t_{\text{scan}} - t_{\text{last}}$.
   * If $\Delta t < W_{\text{debounce}}$, ignore the scan, return status `DUPLICATE_IGNORED`, and trigger Yellow LED.
4. **Step 3 (Attendance Classification):**
   * Compute arrival delay $D = t_{\text{scan}} - t_{\text{start}}$.
   * Classify status using the piecewise rule:

$$
\text{Status} = \begin{cases} \text{PRESENT} & \text{if } D \le T_{\text{grace}} \\ \text{LATE} & \text{if } D > T_{\text{grace}} \end{cases}
$$

5. **Step 4 (Persistence & Offline Fault Tolerance):**
   * Update `last_scan_time[uid] = scan_time`.
   * Construct record $R = \{\text{uid}, \text{name}, \text{timestamp}, \text{status}\}$.
   * If `network_online == True`, commit $R$ directly to `attendance_log` (cloud database) and trigger Green LED + 1 short beep.
   * If `network_online == False`, append $R$ to `offline_queue` and mark as `CACHED_OFFLINE` while still giving Green LED feedback so student flow is uninterrupted.
6. **Step 5 (Auto-Sync on Reconnection):**
   * When `network_online` transitions from `False` to `True`, flush all records from `offline_queue` in FIFO order into `attendance_log` and clear the queue.

---

### STAGE 5: FLOWCHART
**Technique Used:** Structured Output Prompting (Mermaid Syntax)

> **Prompt 5:**  
> *"Convert the Step-by-Step Algorithm from Stage 4 into a clean Mermaid.js flowchart (`flowchart TD`) that includes authentication, debouncing, late classification, and offline buffering."*

**Output 5:**
```mermaid
flowchart TD
    A[RFID Card Tapped: Read UID & Timestamp] --> B{UID Registered in Database?}
    B -- No --> C[Trigger Red LED + 2 Long Beeps]
    C --> D[Log Unauthorized Attempt & End]
    B -- Yes --> E{Elapsed Time < 60s Debounce?}
    E -- Yes --> F[Trigger Yellow LED: Ignore Duplicate]
    F --> D
    E -- No --> G{Scan Time <= Session Start + Grace Period?}
    G -- Yes --> H[Classify Status: PRESENT]
    G -- No --> I[Classify Status: LATE]
    H --> J[Update Last Scan Timestamp]
    I --> J
    J --> K{Network Online?}
    K -- Yes --> L[Commit Record to Cloud Database]
    K -- No --> M[Append Record to Local Offline Queue]
    L --> N[Trigger Green LED + 1 Short Beep]
    M --> N
    N --> O[Display Name & Status on OLED]
```

---

### STAGE 6: PYTHON CODE IMPLEMENTATION
**Technique Used:** Persona Pattern + Modular Constraint Prompting

> **Prompt 6:**  
> *"Act as a Senior Python Backend Engineer. Implement the Stage 4 algorithm as a clean, modular Python class `RFIDAttendanceSystem`. Constraints: Use standard Python libraries only (`datetime`, `typing`), include full type hints, support offline buffering and `sync_offline_records()`, and include a `generate_session_report()` method."*

**Output 6:**
```python
from datetime import datetime, timedelta
from typing import Dict, List


class RFIDAttendanceSystem:
    def __init__(
        self,
        registered_users: Dict[str, str],
        session_start: datetime,
        grace_period_minutes: int = 15,
        debounce_seconds: int = 60,
    ) -> None:
        self.registered_users: Dict[str, str] = registered_users
        self.session_start: datetime = session_start
        self.grace_period: timedelta = timedelta(minutes=grace_period_minutes)
        self.debounce_window: timedelta = timedelta(seconds=debounce_seconds)

        self.network_online: bool = True
        self.last_scan_times: Dict[str, datetime] = {}
        self.cloud_records: List[Dict[str, str]] = []
        self.offline_queue: List[Dict[str, str]] = []

    def set_network_status(self, is_online: bool) -> int:
        """Updates network status and auto-syncs buffered records when back online."""
        self.network_online = is_online
        if self.network_online and self.offline_queue:
            return self.sync_offline_records()
        return 0

    def process_scan(self, uid: str, scan_time: datetime) -> Dict[str, str]:
        """Processes an incoming RFID card tap with auth, debounce, and offline fallback."""
        # 1. Authentication Check
        if uid not in self.registered_users:
            return {
                "uid": uid,
                "status": "UNREGISTERED",
                "feedback": "RED_LED_2_BEEPS",
                "storage": "NONE",
            }

        # 2. Debounce Check
        if uid in self.last_scan_times:
            elapsed = scan_time - self.last_scan_times[uid]
            if elapsed < self.debounce_window:
                return {
                    "uid": uid,
                    "name": self.registered_users[uid],
                    "status": "DUPLICATE_IGNORED",
                    "feedback": "YELLOW_LED_1_BEEP",
                    "storage": "NONE",
                }

        # 3. Attendance Classification (PRESENT vs LATE)
        deadline = self.session_start + self.grace_period
        attendance_status = "PRESENT" if scan_time <= deadline else "LATE"

        # 4. Build Record & Update Debounce State
        self.last_scan_times[uid] = scan_time
        record = {
            "uid": uid,
            "name": self.registered_users[uid],
            "timestamp": scan_time.isoformat(),
            "status": attendance_status,
        }

        # 5. Online Commit vs Offline Buffering
        if self.network_online:
            self.cloud_records.append(record)
            storage_mode = "CLOUD_SYNCED"
        else:
            self.offline_queue.append(record)
            storage_mode = "OFFLINE_CACHED"

        return {
            "uid": uid,
            "name": self.registered_users[uid],
            "status": attendance_status,
            "feedback": "GREEN_LED_1_BEEP",
            "storage": storage_mode,
        }

    def sync_offline_records(self) -> int:
        """Flushes all locally buffered records to cloud storage in FIFO order."""
        if not self.network_online:
            return 0
        synced_count = len(self.offline_queue)
        self.cloud_records.extend(self.offline_queue)
        self.offline_queue.clear()
        return synced_count

    def generate_session_report(self) -> Dict[str, object]:
        """Generates a summary of Present, Late, and Absent users for the session."""
        recorded_uids = {rec["uid"]: rec["status"] for rec in self.cloud_records}
        present_count = sum(1 for s in recorded_uids.values() if s == "PRESENT")
        late_count = sum(1 for s in recorded_uids.values() if s == "LATE")
        absent_users = [
            name for uid, name in self.registered_users.items() if uid not in recorded_uids
        ]

        return {
            "total_registered": len(self.registered_users),
            "present": present_count,
            "late": late_count,
            "absent": len(absent_users),
            "absent_list": absent_users,
            "pending_offline_sync": len(self.offline_queue),
        }
```

---

### STAGE 7: TESTING & VALIDATION
**Technique Used:** Few-Shot Prompting

> **Prompt 7:**  
> *"Write a Python `unittest` suite for `RFIDAttendanceSystem` from Stage 6. Follow this exact style:*  
> *Example:*  
> `def test_unregistered_card_rejected(self): ...`  
> *Generate 5 additional tests covering: (1) On-time PRESENT scan, (2) LATE arrival after grace period, (3) Duplicate tap within 60s debounce window, (4) Offline caching and automatic sync on reconnection, and (5) Session report accuracy."*

**Output 7:**
```python
import unittest
from datetime import datetime, timedelta


class TestRFIDAttendanceSystem(unittest.TestCase):
    def setUp(self) -> None:
        self.session_start = datetime(2026, 12, 8, 9, 0, 0)
        self.users = {
            "UID_101": "Arjun Kumar",
            "UID_102": "Priya Sharma",
            "UID_103": "Karthik Raj",
        }
        self.system = RFIDAttendanceSystem(
            registered_users=self.users,
            session_start=self.session_start,
            grace_period_minutes=15,
            debounce_seconds=60,
        )

    def test_unregistered_card_rejected(self) -> None:
        res = self.system.process_scan("UID_999", self.session_start + timedelta(minutes=2))
        self.assertEqual(res["status"], "UNREGISTERED")
        self.assertEqual(res["feedback"], "RED_LED_2_BEEPS")

    def test_on_time_present_scan(self) -> None:
        res = self.system.process_scan("UID_101", self.session_start + timedelta(minutes=5))
        self.assertEqual(res["status"], "PRESENT")
        self.assertEqual(res["storage"], "CLOUD_SYNCED")

    def test_late_arrival_after_grace_period(self) -> None:
        res = self.system.process_scan("UID_102", self.session_start + timedelta(minutes=20))
        self.assertEqual(res["status"], "LATE")
        self.assertEqual(res["storage"], "CLOUD_SYNCED")

    def test_duplicate_tap_within_debounce_window(self) -> None:
        t1 = self.session_start + timedelta(minutes=3)
        t2 = t1 + timedelta(seconds=30)
        self.system.process_scan("UID_101", t1)
        res = self.system.process_scan("UID_101", t2)
        self.assertEqual(res["status"], "DUPLICATE_IGNORED")
        self.assertEqual(res["feedback"], "YELLOW_LED_1_BEEP")

    def test_offline_caching_and_auto_sync(self) -> None:
        self.system.set_network_status(False)
        res = self.system.process_scan("UID_103", self.session_start + timedelta(minutes=10))
        self.assertEqual(res["storage"], "OFFLINE_CACHED")
        self.assertEqual(len(self.system.offline_queue), 1)
        self.assertEqual(len(self.system.cloud_records), 0)

        synced = self.system.set_network_status(True)
        self.assertEqual(synced, 1)
        self.assertEqual(len(self.system.offline_queue), 0)
        self.assertEqual(len(self.system.cloud_records), 1)

    def test_session_report_accuracy(self) -> None:
        self.system.process_scan("UID_101", self.session_start + timedelta(minutes=5))   # PRESENT
        self.system.process_scan("UID_102", self.session_start + timedelta(minutes=25))  # LATE
        report = self.system.generate_session_report()
        self.assertEqual(report["present"], 1)
        self.assertEqual(report["late"], 1)
        self.assertEqual(report["absent"], 1)
        self.assertIn("Karthik Raj", report["absent_list"])


if __name__ == "__main__":
    unittest.main()
```

---

### STAGE 8: TECHNICAL DOCUMENTATION
**Technique Used:** Audience-Targeted Summarization

> **Prompt 8:**  
> *"Write a concise, practical operational guide for campus IT administrators and junior developers covering system overview, LED/buzzer feedback codes, offline recovery behavior, and how to run the unit test suite."*

**Output 8:**
* **System Overview:** `RFIDAttendanceSystem` automates classroom attendance using 13.56 MHz passive RFID cards, enforcing a 15-minute grace period for `PRESENT` vs. `LATE` classification and a 60-second debounce window to block accidental double-scans.
* **Hardware Feedback Reference:**
  * **Green LED + 1 Short Beep:** Attendance recorded (`PRESENT` or `LATE`).
  * **Yellow LED + 1 Beep:** Duplicate tap ignored within the 60-second debounce window.
  * **Red LED + 2 Long Beeps:** Unregistered RFID card rejected.
* **Offline Fault Tolerance:** If campus Wi-Fi drops, scans are seamlessly queued in local flash storage (`offline_queue`) so student entry is never blocked. Once connectivity returns, `set_network_status(True)` automatically flushes all queued records to the cloud database in FIFO order.
* **Running Automated Tests:**
  ```bash
  python -m unittest test_rfid_attendance.py
  ```

---

# 5. OBSERVATION & EVALUATION

| Evaluation Metric | Single-Shot Prompting (Baseline) | 8-Stage Prompt Chaining (This Lab) |
| :--- | :--- | :--- |
| **Requirement Traceability** | Low (frequently omits debouncing or offline caching) | High (every architectural layer and method maps to FR/NFRs) |
| **Code Modularity & Safety** | Monolithic script with hardcoded values | Clean, typed Python class with fault-tolerant offline sync |
| **Edge-Case Coverage** | Minimal; rarely includes duplicate-tap or outage tests | Comprehensive 6-test `unittest` suite covering all edge cases |
| **Debugging & Iteration** | Difficult to isolate errors without regenerating everything | Easy to refine any individual stage independently |

---

# 6. CONCLUSION

By applying an **8-Stage Prompt Chain** alongside Persona, Tabular, Constraint, Chain-of-Thought, Structured Output, and Few-Shot prompting, we transformed a high-level campus attendance problem into a fully specified, fault-tolerant IoT software system. Prompt chaining ensured that critical non-functional requirements—such as sub-second feedback, debounce protection, and offline caching—were preserved consistently from the initial requirement table all the way through the Python implementation and automated unit tests.

---

# 7. RESULT

The **IoT-Enabled RFID Attendance Management System** was successfully designed, architected, coded, tested, and documented using **Prompt Chaining**, demonstrating superior modularity, requirement traceability, and edge-case reliability compared to single-shot prompting.
