# AgentForge Management UI Design Specification

*Comprehensive dashboard for managing autonomous agent IT organization*

---

## 1. UI Architecture & Philosophy

### Design Principles

| Principle | Application |
|-----------|-------------|
| **Human-in-the-loop first** | Every autonomous action visible; approval gates prominent |
| **Observability by default** | Real-time state, not periodic polls |
| **Progressive disclosure** | Executive summary → Team lead detail → Agent debug |
| **Action-oriented** | One-click interventions (pause, reassign, escalate) |
| **Audit-ready** | Every view exportable as evidence |

### Tech Stack Recommendation

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Frontend** | React 18 + TypeScript + Vite | Modern, performant, type-safe |
| **State** | TanStack Query + Zustand | Server state + client state separation |
| **Real-time** | Socket.io / Server-Sent Events | Live agent heartbeats, workflow updates |
| **Charts** | Recharts + D3 (custom) | Accessible, themeable, performant |
| **Components** | Radix UI + Tailwind CSS | Accessible primitives, utility-first |
| **Backend API** | FastAPI (existing) + GraphQL (complex queries) | REST for mutations, GraphQL for dashboards |
| **Auth** | OIDC (Keycloak) + RBAC | Enterprise SSO, fine-grained permissions |

---

## 2. Information Architecture

### Primary Navigation (Left Sidebar)

```
🏠  Dashboard (Executive)
📁  Projects
   ├─ All Projects
   ├─ My Projects
   └─ Templates
👥  Agents
   ├─ Agent Registry
   ├─ Active Agents
   ├─ Agent Cards (A2A)
   └─ Skill Registry
⚙️  Workflows
   ├─ Active Workflows
   ├─ Workflow Templates
   ├─ Executions
   └─ Schedules
✅  Approvals
   ├─ Pending (My)
   ├─ All Pending
   ├─ History
   └─ Delegations
📊  Monitoring
   ├─ System Health
   ├─ SLO Dashboard
   ├─ Cost Tracking
   ├─ Incident Board
   └─ Audit Trail
🔧  Admin (CTO/DelHead only)
   ├─ Policies (OPA)
   ├─ Tenants
   ├─ Integrations
   └─ System Config
```

### Role-Based Views

| Role | Default Landing | Key Permissions |
|------|-----------------|-----------------|
| **CEO/CFO** | Executive Dashboard | Read all; approve budget/charter |
| **CTO** | Architecture + Policies | Approve architecture; manage policies |
| **BizHead** | Portfolio Dashboard | Approve project charter; prioritize |
| **DelHead** | Delivery Dashboard | Approve releases; manage capacity |
| **PO** | Project Backlog | Manage requirements; UAT sign-off |
| **TL** | Sprint Dashboard | Assign tasks; manage sprint |
| **Auditor** | Audit Trail | Read-only; export evidence |

---

## 3. Core Screens - Detailed Specifications

### 3.1 Executive Dashboard (CEO/CFO/BizHead)

```tsx
// Component Structure
<ExecutiveDashboard>
  <Header>
    <OrgHealthScore />           // 0-100 composite
    <ActiveProjectsCount />
    <TotalAgentsRunning />
    <MonthlyBurnRate />
  </Header>
  
  <Grid cols={12}>
    // Portfolio Overview (span 8)
    <PortfolioTimeline 
      projects={projects}
      view="quarterly"
      milestones={true}
      riskIndicators={true}
    />
    
    // Key Metrics (span 4)
    <MetricCard 
      title="Delivery Predictability" 
      value="±12%" 
      trend="+3%" 
      target="±15%"
      sparkline={data}
    />
    <MetricCard 
      title="Defect Escape Rate" 
      value="1.8%" 
      trend="-0.4%" 
      target="<2%"
    />
    <MetricCard 
      title="Agent Utilization" 
      value="78%" 
      trend="+5%" 
      target="70-85%"
    />
    <MetricCard 
      title="Cost per Story Point" 
      value="$420" 
      trend="-$30" 
      target="<$500"
    />
    
    // Risk Heatmap (span 6)
    <RiskHeatmap 
      projects={projects}
      dimensions={["timeline", "budget", "technical", "team"]}
    />
    
    // Approval Queue (span 6)
    <ApprovalQueue 
      filter="executive"
      groupBy="urgency"
      showSLA={true}
    />
  </Grid>
</ExecutiveDashboard>
```

**Real-time Elements:**
- OrgHealthScore: WebSocket, updates every 30s
- ActiveProjectsCount: SSE from Project Service
- ApprovalQueue: Live count badge, click → modal

---

### 3.2 Project Detail View (PO/TL/DelHead)

```
┌─────────────────────────────────────────────────────────────────┐
│ Project: Customer Portal Redesign          [● Active] [v2.3.0] │
├─────────────────────────────────────────────────────────────────┤
│ 📋 Overview      📦 Requirements      🏃 Sprints      🚀 Releases │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─ PROJECT HEALTH ────────────────┐  ┌─ TEAM COMPOSITION ────┐ │
│  │ ● On Track    │ ⚠ At Risk       │  │ Role           Count  │ │
│  │ Timeline: 67% │ Budget: 72%     │  │ ───────────────────── │ │
│  │ Scope: +12%   │ Quality: 94%    │  │ Senior Dev        3   │ │
│  └────────────────────────────────┘  │ Senior Tester     2   │ │
│                                      │ DevOps Engineer   1   │ │
│  ┌─ CURRENT SPRINT ────────────────┐  │ Report Developer  1   │ │
│  │ Sprint 4 (Day 7/14)            │  │ Prod Support      2   │ │
│  │ ████████░░ 52% complete         │  │ ───────────────────── │ │
│  │ 23/44 pts  │ 3 blocked          │  │ ControlRoomAgent  1   │ │
│  │ [View Board] [Burndown]         │  └────────────────────────┘ │
│  └────────────────────────────────┘                              │
│                                                                 │
│  ┌─ AGENT STATUS ────────────────────────────────────────────┐  │
│  │ 🟢 agent_srdev_001  Senior Dev    Task: API Auth  2h left │  │
│  │ 🟢 agent_srdev_002  Senior Dev    Task: UI State   4h left │  │
│  │ 🟡 agent_srtest_001 Senior Test   Task: E2E Tests  WAIT   │  │
│  │ 🟢 agent_devops_001 DevOps        Idle                    │  │
│  │ 🔴 agent_srdev_003  Senior Dev    ERROR: OOM (restarting) │  │
│  │ [Pause Team] [Reassign] [View Logs] [Scale Up]            │  │
│  └────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

**Key Interactions:**
- Click agent → slide-over with: current task, context window, token usage, logs, actions
- "Pause Team" → confirms, sends A2A cancel_task to all, preserves context
- "Reassign" → opens skill match modal with ranked candidates
- Real-time: agent status badges update via WebSocket

---

### 3.3 Agent Registry & Live View (TL/DevOps)

```
┌─────────────────────────────────────────────────────────────────┐
│ 👥 Agent Registry                    [+ Create Agent] [Import]  │
├─────────────────────────────────────────────────────────────────┤
│ Filter: [Tenant ▼] [Project ▼] [Role ▼] [Status ▼] [Search...]  │
├─────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ AGENT CARD VIEW (A2A Standard)                              │ │
│ ├─────────────────────────────────────────────────────────────┤ │
│ │ agent_srdev_003  │  Senior Developer  │  🟢 Active         │ │
│ │ tenant_xyz / proj_abc123                                       │ │
│ │ ──────────────────────────────────────────────────────────── │ │
│ │ Skills: ⑤ typescript:react (Expert ●●●●● 0.94)               │ │
│ │         ④ graphql:apollo (Senior ●●●●○ 0.87)                 │ │
│ │         ③ testing:pytest (Expert ●●●●● 0.96)                 │ │
│ │ ──────────────────────────────────────────────────────────── │ │
│ │ Workload: 2/3 tasks  │  Cost: $1,250/$5,000  │  Uptime: 99.8% │ │
│ │ Last heartbeat: 12s ago  │  A2A: Connected  │  MCP: 12 tools │ │
│ │ [View AgentCard.json] [View Logs] [Pause] [Restart] [Delete] │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ agent_srtest_001  │  Senior Tester      │  🟡 Waiting       │ │
│ │ ...                                                                    │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

**Agent Detail Modal (click row):**
```
┌─ Agent: agent_srdev_003 ──────────────────────────────────────┐
│ [Overview] [Tasks] [Skills/Evidence] [Memory] [Logs] [Config]  │
├────────────────────────────────────────────────────────────────┤
│ OVERVIEW                                                         │
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌────────────┐ │
│ │ Status      │ │ Current Task│ │ Token Usage │ │ Cost/hr    │ │
│ │ 🟢 Active   │ │ task_042    │ │ 45K/500K    │ │ $2.50/hr   │ │
│ │ Uptime 99.8%│ │ 2h 13m left │ │ (9% used)   │ │ $1,250 tot │ │
│ └─────────────┘ └─────────────┘ └─────────────┘ └────────────┘ │
│                                                                 │
│ CURRENT CONTEXT (Ephemeral Memory)                              │
│ ┌────────────────────────────────────────────────────────────┐  │
│ │ Working on: POST /api/orders validation                     │  │
│ │ Files open: orders.py, validators.py, test_orders.py        │  │
│ │ Recent decisions:                                           │  │
│ │   • Chose Pydantic v2 over marshmallow (perf)              │  │
│ │   • Added idempotency key for Stripe                        │  │
│ │   • Deferred webhook handling to separate PR               │  │
│ └────────────────────────────────────────────────────────────┘  │
│                                                                 │
│ SKILLS & EVIDENCE                                               │
│ ┌────────────────────────────────────────────────────────────┐  │
│ │ Skill              │ Level   │ Score │ Evidence (3)         │  │
│ │ typescript:react   │ Expert  │ 0.94  │ [Bench] [PR#234] [Prod]│  │
│ │ graphql:apollo     │ Senior  │ 0.87  │ [Bench] [PR#189]     │  │
│ │ testing:pytest     │ Expert  │ 0.96  │ [Bench] [PR#234] [Prod]│  │
│ └────────────────────────────────────────────────────────────┘  │
│                                                                 │
│ [Pause Agent] [Restart] [Reassign Tasks] [View Decision Trace] │
└────────────────────────────────────────────────────────────────┘
```

---

### 3.4 Workflow Execution Monitor (TL/DelHead)

```
┌─────────────────────────────────────────────────────────────────┐
│ ⚙️ Workflow: Sprint 4 Execution                    [▶ Running]  │
├─────────────────────────────────────────────────────────────────┤
│ LangGraph Visualization (Interactive DAG)                       │
│                                                                 │
│  ┌─────────┐     ┌─────────┐     ┌─────────┐     ┌─────────┐  │
│  │ PLAN    │────▶│ DEV     │────▶│ TEST    │────▶│ DEPLOY  │  │
│  │ ✓ Done  │     │ 🟢 Run  │     │ ⏳ Wait │     │ ⏸ Pending│  │
│  │ 2h 14m  │     │ 4h 32m  │     │         │     │         │  │
│  └─────────┘     └─────────┘     └─────────┘     └─────────┘  │
│        │            │            │            │                 │
│        ▼            ▼            ▼            ▼                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ HUMAN GATES                                              │   │
│  │ ⬜ Sprint Commitment (TL, PO) - APPROVED 2h ago         │   │
│  │ ⬜ Release to Staging (DevOps, SrTest) - PENDING         │   │
│  │ ⬜ Release to Prod (DelHead, CTO, ProdSupp) - BLOCKED    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│ TASK PROGRESS (Real-time)                                       │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ task_041  API Auth      🟢 Done     agent_srdev_001  3h    │ │
│ │ task_042  Order Submit  🟢 Running  agent_srdev_003  2h    │ │
│ │ task_043  Payment Int.  🟡 Blocked  agent_srdev_002  WAIT  │ │
│ │ task_044  E2E Tests     ⏳ Queued   agent_srtest_001  -    │ │
│ │ task_045  Load Test     ⏳ Queued   agent_srtest_001  -    │ │
│ └─────────────────────────────────────────────────────────────┘ │
│                                                                 │
│ [Pause Workflow] [Retry Failed] [View Checkpoints] [Export]    │
└─────────────────────────────────────────────────────────────────┘
```

**Interactive Features:**
- Click node → shows: input/output, agent assigned, logs, duration
- Drag to reorder (with validation)
- "Retry Failed" → creates new checkpoint, resumes from failure
- Checkpoint slider → time-travel debug

---

### 3.5 Approval Center (All Human Roles)

```
┌─────────────────────────────────────────────────────────────────┐
│ ✅ Approval Center                              [Delegations ▼] │
├─────────────────────────────────────────────────────────────────┤
│ Tabs: [My Pending (3)] [Team Pending (12)] [All (47)] [History] │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ ┌─ URGENT: Release to Production ────────────────────────────┐ │
│ │ Project: Customer Portal Redesign (proj_abc123)            │ │
│ │ Requested by: agent_devops_001  │  2h ago                  │ │
│ │ Type: release_to_production  │  Severity: Standard         │ │
│ │ Deadline: 4h (auto-escalates to CEO)                       │ │
│ │ ────────────────────────────────────────────────────────── │ │
│ │ Evidence Package:                                          │ │
│ │  ☑ Test Report (94% coverage)     ☑ Security Scan (clean)  │ │
│ │  ☑ Performance (p95 180ms)        ☑ Rollback Plan (<5min)  │ │
│ │  ☑ Canary Plan (5→25→100%)        ☑ Runbooks Updated       │ │
│ │ ────────────────────────────────────────────────────────── │ │
│ │ Required Approvers:                                        │ │
│ │  ✅ DelHead (you)          ⏳ CTO           ⏳ ProdSupp Lead │ │
│ │ ────────────────────────────────────────────────────────── │ │
│ │ [Approve] [Reject] [Delegate] [Request Info] [View Full]   │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                 │
│ ┌─ Sprint 5 Commitment ──────────────────────────────────────┐ │
│ │ Project: Customer Portal Redesign                           │ │
│ │ Requested by: user_tl_001  │  30m ago                       │ │
│ │ Scope: 34 points, 5 stories                                 │ │
│ │ [Approve] [Reject] [Modify Scope]                           │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                 │
│ ┌─ Architecture Decision: Event Sourcing ────────────────────┐ │
│ │ Project: Payment Service                                    │ │
│ │ Requested by: agent_srdev_001  │  4h ago                    │ │
│ │ Risk: High  │  CTO Required                                 │ │
│ │ [View ADR] [Approve] [Request Changes]                     │ │
│ └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

**Mobile-Responsive:** Cards stack vertically; swipe actions (approve/reject); push notifications via PWA.

---

### 3.6 Skill Registry Browser (TL/DevOps/CTO)

```
┌─────────────────────────────────────────────────────────────────┐
│ 🎯 Skill Registry                                    [+ Add]    │
├─────────────────────────────────────────────────────────────────┤
│ Search: [____________]  Category: [All ▼]  Verified: [Yes ▼]   │
├─────────────────────────────────────────────────────────────────┤
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ typescript:react                    ⑧ Expert Available: 12 │ │
│ │ Frontend development with React, TypeScript, hooks, perf    │ │
│ │ ──────────────────────────────────────────────────────────── │ │
│ │ Benchmark: 94th percentile  │  Avg verification: 0.89       │ │
│ │ Evidence required: 3 pieces (bench, PR, prod)               │ │
│ │ ──────────────────────────────────────────────────────────── │ │
│ │ AGENTS WITH THIS SKILL:                                      │ │
│ │  🟢 agent_srdev_001 (Expert 0.96)  proj_abc123               │ │
│ │  🟢 agent_srdev_002 (Expert 0.94)  proj_xyz789               │ │
│ │  🟡 agent_srdev_005 (Senior 0.82)  proj_abc123  [Stale 95d] │ │
│ │  🔴 agent_srdev_008 (Unverified)    -        [Needs evidence]│ │
│ │ [View Benchmark] [Run Verification] [Assign to Project]     │ │
│ └─────────────────────────────────────────────────────────────┘ │
│                                                                 │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ security:owasp                       ④ Senior Available: 5 │ │
│ │ OWASP Top 10, secure coding, threat modeling               │ │
│ │ ──────────────────────────────────────────────────────────── │ │
│ │ ⚠️ GAP: Only 2 agents verified for 'critical' projects     │ │
│ │ [Create Training Plan] [Hire/Contract] [Auto-Create Agent] │ │
│ └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

**Gap Analysis View:** Toggle → shows skill gaps across active projects with "Auto-Create Agent" button that triggers DEPART loop.

---

### 3.7 Incident Command Center (ProdSupp/DevOps)

```
┌─────────────────────────────────────────────────────────────────┐
│ 🚨 Incident Command                          [New Incident]     │
├─────────────────────────────────────────────────────────────────┤
│ Filter: [P0 (2)] [P1 (5)] [P2 (12)] [Resolved (47)] [My Team]  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ ┌─ INC-2026-0121-001  P0  Stripe Timeout  🟢 MITIGATING ──────┐ │
│ │ Started: 14:32  │  Commander: agent_prodsupp_001            │ │
│ │ Impact: 2,500 users  │  Revenue risk: $15K/hr               │ │
│ │ SLO Breach: Availability < 99.9%                             │ │
│ │ ──────────────────────────────────────────────────────────── │ │
│ │ TIMELINE (Live)                                              │ │
│ │ 14:32  Alert: stripe_payment_timeout > 5%                   │ │
│ │ 14:34  Incident created, commander assigned                  │ │
│ │ 14:35  🟢 agent_srdev_003 joined  │  🟢 agent_devops_001     │ │
│ │ 14:38  Root cause: Stripe API v2 deprecation                 │ │
│ │ 14:42  Hotfix deployed to staging                            │ │
│ │ 14:47  Canary 5% → monitoring                                │ │
│ │ ──────────────────────────────────────────────────────────── │ │
│ │ WAR ROOM: [Join Slack] [View Logs] [Metrics] [Runbook]       │ │
│ │ ACTIONS: [Mitigate] [Resolve] [Escalate] [Postmortem]        │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                 │
│ ┌─ INC-2026-0121-002  P1  Memory Leak  🟡 INVESTIGATING ──────┐ │
│ │ ...                                                         │ │
└─────────────────────────────────────────────────────────────────┘
```

**War Room Integration:** One-click → opens Slack/Teams channel with context pre-filled; auto-invites assigned agents.

---

### 3.8 Cost & Utilization Dashboard (CFO/DelHead)

```
┌─────────────────────────────────────────────────────────────────┐
│ 💰 Cost & Utilization                          [Export CSV]     │
├─────────────────────────────────────────────────────────────────┤
│ Period: [Last 30d ▼]  Group by: [Project ▼] [Agent ▼] [Tenant] │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────┐ │
│ │ Total Spend  │ │ Budget Used  │ │ Cost/Story   │ │ Savings  │ │
│ │ $47,230      │ │ 78%          │ │ $420         │ │ $12,400  │ │
│ │ +12% MoM     │ │ +5% MoM      │ │ -$30 MoM     │ │ (caching)│ │
│ └──────────────┘ └──────────────┘ └──────────────┘ └──────────┘ │
│                                                                 │
│ ┌─ COST BREAKDOWN ────────────────────────────────────────────┐ │
│ │ ████████████████████████████  Senior Dev (45%)  $21,253    │ │
│ │ ████████████████░░░░░░░░░░  Senior Test (22%)  $10,390     │ │
│ │ ██████████░░░░░░░░░░░░░░░░  DevOps (15%)      $7,084       │ │
│ │ ████████░░░░░░░░░░░░░░░░░░  Report Dev (8%)   $3,778       │ │
│ │ ██████░░░░░░░░░░░░░░░░░░░░  Prod Support (6%) $2,834       │ │
│ │ ██░░░░░░░░░░░░░░░░░░░░░░░  ControlRoom (4%)  $1,889       │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                 │
│ ┌─ TOKEN OPTIMIZATION ────────────────────────────────────────┐ │
│ │ Cache Hit Rate: 92%  │  Duplication: 14%  │  Model Route: 87%│ │
│ │ [View Optimization Recommendations]                         │ │
│ └────────────────────────────────────────────────────────────┘ │
│                                                                 │
│ PROJECT DETAIL                                                 │
│ ┌────────────────────────────────────────────────────────────┐ │
│ │ Project              │ Budget    │ Spent    │ %     │ Proj. │ │
│ │ Customer Portal      │ $150,000  │ $47,230  │ 31%   │ $142K │ │
│ │ Payment Service      │ $80,000   │ $12,100  │ 15%   │ $78K  │ │
│ │ Admin Dashboard      │ $45,000   │ $3,200   │ 7%    │ $42K  │ │
│ └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

### 3.9 Audit Trail Explorer (Auditors/CTO)

```
┌─────────────────────────────────────────────────────────────────┐
│ 📜 Audit Trail                                     [Export Pack] │
├─────────────────────────────────────────────────────────────────┤
│ Filters: [Entity ▼] [Action ▼] [Actor ▼] [Date Range] [Search] │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ 2026-01-21 14:38:12  agent_prodsupp_001  INCIDENT_ROOT_CAUSE │ │
│ │ Entity: incident/INC-2026-0121-001                          │ │
│ │ Detail: "Root cause: Stripe API v2 deprecation, webhook     │ │
│ │         signature verification failing"                     │ │
│ │ Trace: abc123...  │  Hash: sha256:def456...  ✓ Verified    │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ 2026-01-21 14:35:00  agent_srdev_003  TASK_STARTED          │ │
│ │ Entity: task/task_042                                       │ │
│ │ Detail: "Started implementation of Order Submit API"        │ │
│ │ Context: {"files": ["orders.py"], "estimate_hours": 4}      │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ 2026-01-21 14:34:00  user_dh_001  APPROVAL_GRANTED          │ │
│ │ Entity: approval/appr_001                                   │ │
│ │ Detail: "Approved release to production v2.3.0"             │ │
│ │ Conditions: ["Canary 5%", "Rollback tested"]                │ │
│ └─────────────────────────────────────────────────────────────┘ │
│ ┌─────────────────────────────────────────────────────────────┐ │
│ │ 2026-01-21 14:32:00  system  POLICY_EVALUATION              │ │
│ │ Entity: agent/agent_srdev_003                               │ │
│ │ Detail: "Denied file.write to /etc/ - policy: ai.policy"    │ │
│ │ Decision: DENY  │  Obligations: []                          │ │
│ └─────────────────────────────────────────────────────────────┘ │
│                                                                 │
│ [Verify Chain] [Export SOC2 Package] [Export GDPR Package]     │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Real-Time Architecture

### WebSocket/SSE Event Types

```typescript
// Server → Client Events
type ServerEvent =
  | { type: 'agent.heartbeat'; payload: AgentHeartbeat }
  | { type: 'agent.status_change'; payload: AgentStatusChange }
  | { type: 'task.updated'; payload: TaskUpdate }
  | { type: 'workflow.transition'; payload: WorkflowTransition }
  | { type: 'approval.requested'; payload: ApprovalRequest }
  | { type: 'approval.decided'; payload: ApprovalDecision }
  | { type: 'incident.created'; payload: Incident }
  | { type: 'incident.timeline'; payload: TimelineEvent }
  | { type: 'metric.update'; payload: MetricUpdate }
  | { type: 'cost.update'; payload: CostUpdate }
  | { type: 'policy.evaluation'; payload: PolicyDecision }

// Client → Server Actions
type ClientAction =
  | { type: 'agent.pause'; agentId: string }
  | { type: 'agent.restart'; agentId: string }
  | { type: 'agent.reassign'; agentId: string; taskId: string }
  | { type: 'workflow.pause'; workflowId: string }
  | { type: 'workflow.retry'; workflowId: string; checkpointId: string }
  | { type: 'approval.decide'; approvalId: string; decision: Decision }
  | { type: 'incident.escalate'; incidentId: string }
  | { type: 'subscribe'; channels: string[] }
  | { type: 'unsubscribe'; channels: string[] }
```

### Subscription Channels (per user)

```typescript
const channels = [
  `project:${projectId}`,           // Project updates
  `agent:${agentId}`,               // Specific agent
  `workflow:${workflowId}`,         // Workflow execution
  `approvals:${role}`,              // Role-based approvals
  `incidents:${severity}`,          // Severity-filtered
  `metrics:system`,                 // System metrics
  `audit:${entityType}`,            // Audit events
];
```

---

## 5. Accessibility & Compliance

| Requirement | Implementation |
|-------------|----------------|
| **WCAG 2.1 AA** | Semantic HTML, ARIA labels, focus management, color contrast |
| **Keyboard Navigation** | Full app operable via keyboard; skip links; focus traps in modals |
| **Screen Readers** | Live regions for real-time updates; descriptive labels |
| **Reduced Motion** | `prefers-reduced-motion` respected; animation toggle in settings |
| **Internationalization** | i18next; RTL support; date/number formatting per locale |
| **Data Export** | CSV, JSON, PDF for all tables; audit packages for compliance |

---

## 6. Progressive Web App (PWA)

```json
// manifest.json
{
  "name": "AgentForge Command Center",
  "short_name": "AgentForge",
  "start_url": "/dashboard",
  "display": "standalone",
  "background_color": "#0f172a",
  "theme_color": "#1e293b",
  "icons": [...],
  "shortcuts": [
    { "name": "Approvals", "url": "/approvals", "icons": [...] },
    { "name": "Incidents", "url": "/incidents", "icons": [...] },
    { "name": "Agents", "url": "/agents", "icons": [...] }
  ]
}
```

**Offline Support:** Service worker caches static assets; queues actions for sync when online.

---

## 7. Implementation Roadmap

| Phase | Screens | Duration | Dependencies |
|-------|---------|----------|--------------|
| **0** | Design System + Auth + Layout | 2 weeks | Tailwind, Radix, Keycloak |
| **1** | Executive Dashboard + Project List | 3 weeks | GraphQL API, WebSocket infra |
| **2** | Project Detail + Agent Registry | 3 weeks | A2A integration, Skill Registry API |
| **3** | Workflow Monitor + Approval Center | 3 weeks | LangGraph checkpoint API |
| **4** | Incident Command + Cost Dashboard | 2 weeks | Prometheus/Grafana integration |
| **5** | Audit Trail + Skill Registry Browser | 2 weeks | TimescaleDB query API |
| **6** | PWA + Mobile + Accessibility Audit | 2 weeks | Lighthouse CI, axe-core |

**Total: ~17 weeks** (can parallelize Phases 2-4 with 2 frontend engineers)

---

## 8. API Extensions Needed

| Endpoint | Purpose | Real-time? |
|----------|---------|------------|
| `GET /api/dashboard/executive` | Aggregated org metrics | SSE |
| `GET /api/projects/:id/agents/live` | Real-time agent status | WebSocket |
| `GET /api/workflows/:id/graph` | LangGraph DAG + state | SSE |
| `GET /api/approvals/pending` | Filtered approval queue | WebSocket |
| `GET /api/incidents/active` | Active incidents + timeline | WebSocket |
| `GET /api/metrics/cost/stream` | Real-time cost updates | SSE |
| `GET /api/audit/stream` | Audit event stream | SSE |
| `POST /api/agents/:id/control` | Pause/restart/reassign | - |
| `POST /api/workflows/:id/control` | Pause/retry/checkpoint | - |

---

*Design Spec Version: 1.0*  
*Project: AgentForge*  
*Date: 2026-11-28*