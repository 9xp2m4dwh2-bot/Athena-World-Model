# Athena v2 — Model Architecture

> "I give the model an environment, and the model learns to think."

- **Project:** pang-w1
- **Version:** v2 (2026-11-16)
- **Status:** Design Phase

---

## Components

| Component | Role |
|---|---|
| **Learning Space** | Experimental testbed where scenes are presented (exists only when the Helper or a human intervenes) |
| **Universe** | The world as understood by Athena; both physical and social phenomena are inscribed as "numbers" |
| **Athena** | The core agent that observes → predicts → inscribes knowledge into the Universe |
| **Helper** | Early-stage visual encoder ("eyes") and learning guide (e.g., JEPA, though not limited to JEPA) |
| **Monitor Model** | A separate world model that monitors Athena's Universe |
| **Final Arbiter** | External ground truth (simulators, real-world data) |

---

## Learning Flow

```text
① Early Stage (Helper-Assisted Period)
   Present a scene in the Learning Space (Human / Helper)
     → Athena predicts the outcome
     → Inscribe validated concepts into the Universe as "numbers" (minimal compute)
     → Verify understanding
         ├─ Continue reasoning within the Universe & make new predictions
         └─ Re-test under different scenarios in the Learning Space

② Helper Exit
   Athena can operate autonomously
   + No objections from the Helper on the n-th inscription → Exit

③ Mid-to-Late Stage (Autonomous Period ≈ v1)
   ├─ Continuously learn the real world from video
   └─ Curiosity-driven RL within the Universe
        (Curiosity = exploring unsolved problems)
```

---

## Expansion Order

```text
Science (Physics) → Society & Language (Learn from video → inscribe into the Universe as "numbers")
```

- **Early social learning:** The Helper guides "what is allowed vs. not allowed" (to prevent the Noisy TV problem).

---

## Novel Law Discovery Loop

```text
Explore unverified regions in the Universe
  → Directly generate a test scene in the Learning Space
  → Run experiment (monitored by the Monitor Model)
  → Verify against the Final Arbiter
  → Inscribe into the Universe
  → Explore again ↺
```

---

## First Experiment

1. Provide only the numerical position data of a falling ball → autonomously discover the governing equation.
2. Accurately predict outcomes at unseen heights and velocities.
3. Upon success → extract variables directly from video (attaching "eyes").

---

## Open Problems

- [ ] **Translator:** Video → Variables → "Numbers"
- [ ] **Learning objective function:** `L_Athena = ?`
- [ ] **Perception ("Eyes")** after the Helper exits
- [ ] **Helper exit criteria**
- [ ] **Final Arbiter** (for problems difficult to verify experimentally)
- [ ] **Role of the Monitor Model**
- [ ] **Information loss** when encoding social phenomena as "numbers"

---

## Version History

| Version | Date | Key Changes |
|---|---|---|
| v1 | ~2026-11-15 | Autonomous discovery and inscription via curiosity-driven RL in a simulated universe governed by the four fundamental forces |
| v2 | 2026-11-16 | Added an early Helper-assisted stage (to address the cold-start problem and the Noisy TV problem). Mid-to-late stages remain similar to v1 |

---

> **Note on AI Assistance:** While Claude was used for convenience to assist in writing and structuring this document, all core concepts and architectural ideas are entirely my own.
