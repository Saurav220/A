# 🛡️ IncidentAI - Autonomous Incident Response Agent

## Capstone Project Documentation

**Project Name:** Autonomous Incident Response Agent  
**Technology Stack:** HTML5, CSS3, JavaScript (ES6+)  
**Architecture Pattern:** Class-based State Machine with Event-Driven Simulation

---

## 📋 Project Overview

IncidentAI is an interactive web-based simulation that demonstrates how an **Autonomous AI Agent** can detect, analyze, and remediate production system incidents. The agent operates with **bounded autonomy** - it can analyze situations and propose solutions but requires human approval before executing critical actions.

### Key Concepts Demonstrated
- **Multi-phase Decision Loop** (Monitor → Hypothesize → Query → Remediate)
- **Confidence-based Decision Making**
- **Human-in-the-Loop Pattern** (bounded autonomy)
- **Real-time Metric Visualization**
- **Event-driven Architecture**

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         index.html                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────────┐  │
│  │  Monitoring │  │   Agent     │  │    Knowledge Base       │  │
│  │    Panel    │  │   Panel     │  │       Panel             │  │
│  │  - Metrics  │  │ - Loop View │  │  - Runbooks             │  │
│  │  - Alerts   │  │ - Logs      │  │  - Past Incidents       │  │
│  └─────────────┘  │ - Hypotheses│  │  - Proposed Actions     │  │
│                   └─────────────┘  └─────────────────────────┘  │
└───────────────────────────┬─────────────────────────────────────┘
                            │ DOM Events
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                       agent.js                                   │
│               IncidentResponseAgent Class                        │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ State Object                                              │   │
│  │  - isRunning, currentPhase, confidence                   │   │
│  │  - hypotheses[], alerts[], metrics{}                     │   │
│  └──────────────────────────────────────────────────────────┘   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │ Core Methods                                              │   │
│  │  - startSimulation() → simulateOutage() → runAgentLoop() │   │
│  │  - executeRemediation() → Recovery                        │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📁 File Structure

```
incident-response-agent/
├── index.html      # UI structure with 3 main panels
├── styles.css      # Modern styling with animations
├── agent.js        # Core agent logic (IncidentResponseAgent class)
└── DOCUMENTATION.md # This file
```

---

# 🔄 Execution Flow: 5 Steps Explained

## Step 1: Initialization (`constructor()` → `init()`)

**When:** Immediately when the page loads  
**What Happens:** The agent bootstraps itself and prepares for simulation

### Function Call Chain:
```
DOMContentLoaded Event
       │
       ▼
new IncidentResponseAgent()
       │
       ├──► constructor() [Line 5-17]
       │         │
       │         ├──► Sets initial state object
       │         │    {
       │         │      isRunning: false,
       │         │      currentPhase: null,
       │         │      confidence: 0,
       │         │      hypotheses: [],
       │         │      alerts: [],
       │         │      metrics: { cpu: 45, memory: 62, latency: 125, errorRate: 0.1 },
       │         │      escalationThreshold: 40
       │         │    }
       │         │
       │         └──► Calls this.init()
       │
       └──► init() [Line 19-23]
                │
                ├──► bindElements() [Line 25-52]
                │    Caches all DOM element references into this.els object
                │    (Avoids repeated DOM queries for performance)
                │
                ├──► bindEvents() [Line 54-60]
                │    Attaches click listeners:
                │    - startBtn → startSimulation()
                │    - resetBtn → reset()
                │    - Modal buttons → closeModal()
                │
                └──► updateMetricsUI() [Line 119-142]
                     Renders initial metric values to the UI
```

### Key Code Snippet:
```javascript
// Line 411-413: Entry Point
document.addEventListener('DOMContentLoaded', () => {
    window.agent = new IncidentResponseAgent();
});
```

---

## Step 2: Outage Simulation (`startSimulation()` → `simulateOutage()`)

**When:** User clicks "▶ Simulate Outage" button  
**What Happens:** Metrics degrade simulating a real production incident

### Function Call Chain:
```
User clicks "Simulate Outage" button
       │
       ▼
startSimulation() [Line 241-249]
       │
       ├──► Sets isRunning = true
       ├──► Records startTime
       ├──► Disables start button
       ├──► Logs "Starting incident simulation..."
       ├──► updateStatus('Monitoring', 'active')
       │
       └──► simulateOutage() [Line 251-273]
                │
                ├──► sleep(1000) - Initial delay
                │
                ├──► FOR LOOP (5 iterations) [Line 257-263]
                │    Each iteration:
                │    - metrics.errorRate += 1.2
                │    - metrics.latency += 50
                │    - metrics.cpu += 8
                │    - updateMetricsUI()
                │    - sleep(400)
                │
                ├──► addAlert('Error Rate Spike...', ..., 'warning')
                │        └──► Updates alerts[] array
                │        └──► Renders alert to alertsContainer
                │        └──► Updates alertCount badge
                │
                ├──► addAlert('API Latency Degradation...', ...)
                │
                ├──► addAlert('Database Connection Pool Warning...', 'critical')
                │
                └──► runAgentLoop() ← Transitions to Step 3
```

### Metric Degradation Visualization:
```
Before:  CPU: 45% │ Memory: 62% │ Latency: 125ms │ Error: 0.1%
After:   CPU: 85% │ Memory: 62% │ Latency: 375ms │ Error: 6.1%
                ↑ Critical Zone         ↑              ↑
```

---

## Step 3: Agent Decision Loop (`runAgentLoop()`)

**When:** Called after metrics degrade in `simulateOutage()`  
**What Happens:** The AI agent processes through 4 phases: Monitor → Hypothesize → Query → Remediate

### Function Call Chain:
```
runAgentLoop() [Line 275-337]
       │
       ▼
┌──────────────────────────────────────────────────────────────┐
│ PHASE 1: MONITOR [Lines 276-286]                             │
│                                                              │
│  setPhase('monitor', 'Analyzing incoming telemetry...')     │
│  activateStage('monitor')                                    │
│  updateStatus('Analyzing', 'warning')                        │
│  log('📊 Anomaly detected in error_rate (+500%)...')         │
│  log('📊 Correlated anomaly in api_latency (+180%)...')      │
│  log('📊 Database metrics show connection pool...')          │
│  completeStage('monitor')                                    │
│                                                              │
└──────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────┐
│ PHASE 2: HYPOTHESIS [Lines 288-303]                          │
│                                                              │
│  setPhase('hypothesis', 'Forming hypotheses...')             │
│  activateStage('hypothesis')                                 │
│  updateConfidence(65)                                        │
│  log('💡 Generating hypotheses based on correlation...')     │
│                                                              │
│  updateHypotheses([                                          │
│    { text: 'DB connection pool exhaustion...', confidence: 78 },│
│    { text: 'Memory leak in application...', confidence: 42 },│
│    { text: 'Upstream service timeout...', confidence: 31 }   │
│  ])                                                          │
│                                                              │
│  completeStage('hypothesis')                                 │
│  updateConfidence(78)                                        │
│                                                              │
└──────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────┐
│ PHASE 3: QUERY KNOWLEDGE BASE [Lines 305-322]                │
│                                                              │
│  setPhase('query', 'Querying knowledge base...')             │
│  activateStage('query')                                      │
│  log('🔍 Searching runbooks for "database connection"...')   │
│  highlightRunbook('db-connection')                           │
│  log('🔍 Found matching runbook: Database Connection Issues')│
│                                                              │
│  log('🔍 Searching past incidents...')                       │
│  highlightIncident('INC-2024-0142')                          │
│  log('🔍 Found similar incident: INC-2024-0142')             │
│  log('🔍 Previous resolution: Increased pool + killed queries')│
│                                                              │
│  updateConfidence(87) ← Confidence increased!                │
│  completeStage('query')                                      │
│                                                              │
└──────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────┐
│ PHASE 4: PROPOSE REMEDIATION [Lines 324-337]                 │
│                                                              │
│  setPhase('action', 'Proposing remediation...')              │
│  activateStage('action')                                     │
│  updateStatus('Ready to Remediate', 'warning')               │
│  log('⚡ Confidence threshold met (87% > 40%)...')           │
│                                                              │
│  showAction(                                                 │
│    'Restart Database Connection Pool',                       │
│    'Based on runbook RB-DB-001 and incident INC-2024-0142...',│
│    87  ← Confidence percentage                               │
│  )                                                           │
│  ↓                                                           │
│  Creates "Approve & Execute" and "Reject" buttons            │
│  Attaches click handlers:                                    │
│    - Approve → executeRemediation()                          │
│    - Reject → escalate()                                     │
│                                                              │
│  log('⚡ Awaiting operator approval...')                     │
│  *** WAITS FOR HUMAN INPUT ***                               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Confidence Score Progression:
```
Phase 1 (Monitor):     0% → 0%     (observing)
Phase 2 (Hypothesis): 0% → 78%    (primary hypothesis formed)
Phase 3 (Query):      78% → 87%   (runbook + past incident match)
Phase 4 (Action):     87%         (above 40% threshold → can propose)
```

---

## Step 4: Execute Remediation (`executeRemediation()`)

**When:** User clicks "Approve & Execute" button  
**What Happens:** Agent executes the fix and metrics return to normal

### Function Call Chain:
```
User clicks "Approve & Execute" button
       │
       ▼
executeRemediation() [Line 339-380]
       │
       ├──► log('✅ Operator approved remediation. Executing...')
       │
       ├──► Clear actions container (show "Executing...")
       │
       ├──► REMEDIATION STEPS (with delays):
       │    log('🔧 Draining active connections...')
       │    log('🔧 Terminating long-running queries (2 found)...')
       │    log('🔧 Reinitializing connection pool manager...')
       │    log('🔧 Verifying new connections...')
       │
       ├──► RECOVERY LOOP (5 iterations) [Line 354-360]
       │    Each iteration:
       │    - metrics.errorRate -= 1.3 (min 0.1)
       │    - metrics.latency -= 55 (min 120)
       │    - metrics.cpu -= 9 (min 42)
       │    - updateMetricsUI()
       │    - sleep(400)
       │
       ├──► Reset metrics to healthy state:
       │    { cpu: 42, memory: 58, latency: 118, errorRate: 0.08 }
       │
       ├──► updateMetricsUI()
       ├──► completeStage('action')
       ├──► log('✅ Remediation successful!')
       ├──► updateStatus('Resolved', 'active')
       ├──► updateConfidence(95)
       │
       ├──► Calculate duration: (Date.now() - startTime) / 1000
       │
       ├──► Populate success modal with stats:
       │    - Time to Resolution
       │    - Final Confidence (87%)
       │    - Runbooks Used (1)
       │    - Past Incidents Matched (1)
       │
       └──► showModal('success')
```

### Metric Recovery Visualization:
```
Degraded: CPU: 85% │ Latency: 375ms │ Error: 6.1%
                      ↓ Remediation ↓
Recovered: CPU: 42% │ Latency: 118ms │ Error: 0.08%
```

---

## Step 5: Reset (`reset()`)

**When:** User closes success modal OR clicks "↻ Reset" button  
**What Happens:** Agent returns to initial idle state ready for new simulation

### Function Call Chain:
```
User clicks "Close" button on success modal
  OR
User clicks "↻ Reset" button
       │
       ▼
closeModal('success') [Line 219-223]
       │
       └──► Calls reset()
              │
              ▼
reset() [Line 382-407]
       │
       ├──► Reset state object to initial values:
       │    {
       │      isRunning: false,
       │      currentPhase: null,
       │      confidence: 0,
       │      hypotheses: [],
       │      alerts: [],
       │      metrics: { cpu: 45, memory: 62, latency: 125, errorRate: 0.1 },
       │      escalationThreshold: 40
       │    }
       │
       ├──► Enable start button
       ├──► updateMetricsUI()
       ├──► updateStatus('Agent Idle', '')
       ├──► updateConfidence(0) → display shows '--'
       ├──► setPhase(null, 'Waiting for trigger...')
       │
       ├──► Reset UI elements:
       │    - alertCount → '0 Alerts'
       │    - alertsContainer → "No active alerts"
       │    - logsContainer → Initial log message
       │    - hypothesisList → "No active hypotheses"
       │    - actionsContainer → "No pending actions"
       │
       ├──► Remove 'active' class from all runbooks/incidents
       │
       └──► Remove 'active'/'completed' from all stage elements
              │
              ▼
       *** Agent ready for next simulation ***
```

---

## 📊 Complete Method Reference

| Method | Purpose | Called By |
|--------|---------|-----------|
| `constructor()` | Initialize state and call `init()` | `DOMContentLoaded` |
| `init()` | Setup DOM bindings and events | `constructor()` |
| `bindElements()` | Cache DOM element references | `init()` |
| `bindEvents()` | Attach click handlers | `init()` |
| `startSimulation()` | Entry point for simulation | Start button click |
| `simulateOutage()` | Degrade metrics, add alerts | `startSimulation()` |
| `runAgentLoop()` | Execute 4-phase decision process | `simulateOutage()` |
| `executeRemediation()` | Fix the incident, recover metrics | Approve button click |
| `reset()` | Return to initial state | Reset button / modal close |
| `updateMetricsUI()` | Render metrics to display | Multiple |
| `updateConfidence(val)` | Update confidence display | Multiple |
| `setPhase(phase, text)` | Update phase indicator | Multiple |
| `activateStage(stage)` | Highlight current loop stage | `runAgentLoop()` |
| `completeStage(stage)` | Mark stage as done | `runAgentLoop()` |
| `addAlert(title, meta, severity)` | Add alert to feed | `simulateOutage()` |
| `updateHypotheses(list)` | Render hypothesis list | `runAgentLoop()` |
| `highlightRunbook(id)` | Highlight matching runbook | `runAgentLoop()` |
| `highlightIncident(id)` | Highlight matching incident | `runAgentLoop()` |
| `showAction(title, desc, conf)` | Display action proposal | `runAgentLoop()` |
| `showModal(type)` | Show escalation/success modal | Multiple |
| `closeModal(type)` | Hide modal | Modal button clicks |
| `escalate(reason)` | Trigger human escalation | Reject button / low confidence |
| `log(message, type)` | Add entry to reasoning log | Multiple |
| `updateStatus(text, class)` | Update header status | Multiple |
| `getTimestamp()` | Generate formatted time | `log()` |
| `sleep(ms)` | Async delay utility | Multiple |

---

## 🔑 Key Design Patterns Used

### 1. **State Machine Pattern**
The agent maintains a central state object that tracks:
- `isRunning`: Boolean for simulation status
- `currentPhase`: Current decision loop phase
- `confidence`: Probability score (0-100)
- `metrics`: Real-time system values

### 2. **Observer Pattern (simplified)**
UI updates are pushed reactively when state changes via dedicated `update*()` methods.

### 3. **Human-in-the-Loop**
Despite being "autonomous," the agent adheres to **bounded autonomy**:
- Can analyze and propose solutions independently
- **Cannot execute** without human approval
- Will escalate if confidence drops below threshold (40%)

### 4. **Async/Await for Sequential Animation**
Uses `sleep()` utility for realistic timing:
```javascript
async sleep(ms) {
    return new Promise(resolve => setTimeout(resolve, ms));
}
```

---

## 🎓 Capstone Presentation Tips

1. **Start with the Problem**: "Production incidents cost companies millions. What if AI could help?"

2. **Demo the Flow**: Run the simulation live, narrating each phase.

3. **Highlight Bounded Autonomy**: "The agent proposes but doesn't act without approval - this is critical for trust."

4. **Discuss Confidence Score**: "The agent uses a confidence-based system, similar to how ML models express uncertainty."

5. **Connect to Real Systems**: "In production, this would integrate with Prometheus, PagerDuty, and Kubernetes."

---

## 📚 Further Reading

- [Autonomous Systems in Production](https://sre.google/sre-book/automation-at-google/)
- [Human-in-the-Loop AI Patterns](https://pair.withgoogle.com/)
- [Incident Management Best Practices](https://response.pagerduty.com/)

---

*Generated for SAURAV's Capstone Project - February 2026*
