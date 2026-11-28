# Risk Mitigation & Improved Build-vs-Buy Strategy

*Concrete risk reduction for high-risk components and pragmatic adoption path*

---

## 1. Improved Build-vs-Buy Strategy: The "Platform + Extensions" Model

### The Core Insight

> **Don't build the platform. Build the differentiators on top of proven platforms.**

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        RECOMMENDED: HYBRID APPROACH                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                    MANAGED PLATFORM LAYER (Buy)                     │   │
│   │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │   │
│   │  │  LangGraph   │  │   CrewAI     │  │   Google ADK │  ← Proven,   │   │
│   │  │  Cloud /     │  │  (self-host) │  │  (Vertex AI) │     managed  │   │
│   │  │  Self-hosted │  │              │  │              │              │   │
│   │  └──────────────┘  └──────────────┘  └──────────────┘              │   │
│   │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │   │
│   │  │ Redis Cloud  │  │  PostgreSQL  │  │   K8s (EKS/  │  ← Infra as  │   │
│   │  │  (Active-    │  │  + pgvector  │  │   GKE/AKS)   │     a Service│   │
│   │  │  Active Geo) │  │  (Cloud SQL) │  │              │              │   │
│   │  └──────────────┘  └──────────────┘  └──────────────┘              │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                    │                                        │
│                                    ▼                                        │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │                  DIFFERENTIATOR LAYER (Build)                       │   │
│   │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────────┐   │   │
│   │  │ Skill Registry  │ │  SDLC Workflow  │ │  Policy Engine      │   │   │
│   │  │ + Evidence      │ │  Library (50+)  │ │  (7 enforcement     │   │   │
│   │  │ Verification    │ │  (our IP)       │ │   points)           │   │   │
│   │  └─────────────────┘ └─────────────────┘ └─────────────────────┘   │   │
│   │  ┌─────────────────┐ ┌─────────────────┐ ┌─────────────────────┐   │   │
│   │  │ ControlRoom     │ │  3-Layer Memory │ │  Compliance         │   │   │
│   │  │ Agent (SDLC-    │ │  Integration    │ │  Evidence Collector │   │   │
│   │  │  specialized)   │ │  (Redis/pgvec/  │ │  (automated)        │   │   │
│   │  └─────────────────┘ └─────────────────┘ └─────────────────────┘   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Revised Build-vs-Buy Decision Matrix

| Component | Decision | Rationale | Vendor/Tech |
|-----------|----------|-----------|-------------|
| **Orchestration Engine** | **Buy/Use** | LangGraph is production-grade; don't rebuild | LangGraph Cloud or self-hosted |
| **Agent Framework** | **Buy/Use** | CrewAI + ADK cover Worker + ControlRoom patterns | CrewAI (OSS) + ADK (Vertex AI) |
| **A2A/MCP Protocol** | **Adopt** | Standards emerging; implement adapters | Google ADK (A2A), Anthropic (MCP) |
| **Infrastructure** | **Buy** | Redis Cloud, Cloud SQL, EKS/GKE - no reason to self-host | Redis, Google Cloud, AWS, Azure |
| **Observability** | **Buy** | Grafana Cloud / Datadog / LangSmith | Grafana Cloud, Datadog, LangSmith |
| **Skill Registry + Evidence** | **BUILD** | **Core differentiator** - no product has this | Custom on pgvector |
| **SDLC Workflow Library** | **BUILD** | **Core IP** - 50+ workflows for full SDLC | Custom on LangGraph |
| **Policy Engine (7 points)** | **BUILD** | OPA/Cedar are tools; policies are IP | Custom Rego/Cedar policies |
| **ControlRoomAgent (SDLC)** | **BUILD** | ADK pattern exists; SDLC specialization is IP | Custom on ADK + LangGraph |
| **3-Layer Memory Integration** | **BUILD** | Components exist; integration + APIs are IP | Custom on Redis/pgvector/TimescaleDB |
| **Compliance Evidence** | **BUILD** | **Core differentiator** - automated from agent traces | Custom on Decision Trace Memory |

### Investment Shift

| Original Plan | Revised Plan | Savings |
|---------------|--------------|---------|
| Build everything: $5M, 40 weeks | Platform ($500K) + Differentiators ($2M) | **60% cost reduction** |
| 17 engineers peak | 8 engineers peak (4 platform, 4 differentiators) | **50% team reduction** |
| 40 weeks to Phase 3 | 24 weeks to differentiable MVP | **40% time reduction** |
| All risk internal | Platform risk on vendors | **Risk transfer** |

---

## 2. Risk Reduction for Each High-Risk Component

### 2.1 ControlRoomAgent (SDLC-Specialized)

| Risk | Original Level | Mitigation Strategy | Residual Risk | Control Mechanism |
|------|----------------|---------------------|---------------|-------------------|
| **ADK pattern not proven for SDLC** | High | **Phase 0**: Build minimal ControlRoomAgent on ADK + LangGraph for ONE project type (e.g., REST API service). Use ADK's `ControlRoomAgent` base class directly. | Medium | Weekly demo to stakeholders; kill criteria: cannot form 3-agent team autonomously |
| **Re-planning loops cause instability** | High | **Hard limits**: Max 3 re-plans per goal; human escalation mandatory after 2; telemetry on re-plan frequency | Low | Metric: `replan_count < 3` enforced in code; alert on violation |
| **A2A delegation fails silently** | Medium | **Circuit breaker** on A2A calls; fallback to direct LangGraph node execution; idempotent task IDs | Low | Integration test: inject A2A failures, verify fallback |
| **Goal decomposition hallucination** | High | **Structured output** (Pydantic) + few-shot examples in prompt + validator agent critiques plan before execution | Medium | Automated test suite: 50 goal → plan cases; must pass 95% |
| **Token cost explosion in planning** | Medium | **Budget guard**: max tokens per planning call; cache plans for similar goals (semantic dedup via pgvector) | Low | Redis cache with TTL; cost metric alert at 80% budget |

**Implementation Priority**: Phase 0 (Weeks 1-4) - Minimal viable ControlRoomAgent

```python
# Minimal ControlRoomAgent interface (extend ADK BaseAgent)
class SDLCControlRoomAgent(BaseAgent):
    """Minimal SDLC-specialized ControlRoomAgent for Phase 0"""
    
    async def form_team(self, goal: SDLCGoal) -> AgentTeam:
        # 1. Use ADK Planner to decompose goal
        plan = await self.planner.decompose(goal)
        
        # 2. Query Skill Registry for each capability
        agents = []
        for cap in plan.capabilities:
            agent_card = await self.skill_registry.find_best_agent(cap)
            agents.append(agent_card)
        
        # 3. Validate team composition (reflect phase)
        if not self._validate_team(agents, goal):
            raise TeamFormationError("Cannot form valid team")
        
        # 4. Return team with A2A endpoints
        return AgentTeam(agents=agents, plan=plan)
    
    async def handle_failure(self, team: AgentTeam, failure: Failure) -> RecoveryAction:
        # Max 2 auto-retries, then escalate
        if failure.retry_count >= 2:
            return RecoveryAction.ESCALATE_TO_HUMAN
        return RecoveryAction.REPLAN_WITH_BROADENED_OBJECTIVES
```

---

### 2.2 Skill Registry with Evidence Verification

| Risk | Original Level | Mitigation Strategy | Residual Risk | Control Mechanism |
|------|----------------|---------------------|---------------|-------------------|
| **Evidence collection too manual** | High | **Automate evidence**: CI/CD publishes test results → Skill Registry; PR reviews → evidence; Production deployments → evidence | Medium | Pipeline integration: every PR must update skill evidence; gate blocks merge if stale |
| **Benchmark gaming / false confidence** | High | **Multi-source evidence**: Benchmark (40%) + Peer Review (30%) + Production Metrics (30%); require minimum 3 evidence pieces per skill | Medium | Evidence score = weighted average; min 3 sources; recency decay (90 days) |
| **Skill taxonomy explosion** | Medium | **Standardized taxonomy**: Use O*NET/SOC codes + custom extensions; versioned; governed by CTO office | Low | Taxonomy change requires CTO approval; automated migration |
| **Cross-team skill portability** | Medium | **Tenant-scoped but portable**: Skills owned by tenant; evidence portable via export/import; verification re-run on import | Low | Skill Registry API: `export_skill()`, `import_skill()` with re-verification |
| **Real-time matching performance** | Low | **Redis cache** for frequent queries; pgvector for semantic search; pre-computed rankings | Low | P99 < 50ms; load test 1000 concurrent matches |

**Implementation Priority**: Phase 0-1 (Weeks 1-8) - Core registry + automated evidence pipeline

```python
# Skill Registry with automated evidence
class SkillRegistry:
    def __init__(self, pg_pool, redis_client, vector_store):
        self.pg = pg_pool
        self.redis = redis_client
        self.vectors = vector_store
    
    async def register_skill_evidence(self, skill_id: str, agent_id: str, 
                                       evidence: SkillEvidence) -> EvidenceRecord:
        """Automated evidence ingestion from CI/CD, PRs, Production"""
        
        # Validate evidence structure
        validated = EvidenceValidator.validate(evidence)
        
        # Compute composite score
        score = self._compute_composite_score(validated)
        
        # Store in PostgreSQL (audit) + pgvector (semantic search) + Redis (cache)
        record = await self.pg.execute("""
            INSERT INTO skill_evidence (skill_id, agent_id, evidence_type, 
                                         source, score, metadata, created_at)
            VALUES ($1, $2, $3, $4, $5, $6, NOW())
            RETURNING id
        """, skill_id, agent_id, validated.type, validated.source, score, validated.metadata)
        
        # Invalidate cache
        await self.redis.delete(f"skill_match:{skill_id}:*")
        
        # Update agent's skill profile
        await self._recompute_agent_skill(agent_id, skill_id)
        
        return EvidenceRecord(id=record.id, score=score, ...)

    async def find_best_agent(self, capability: Capability) -> AgentCard:
        # Check cache first
        cached = await self.redis.get(f"skill_match:{capability.skill_id}:{capability.min_level}")
        if cached:
            return AgentCard.parse_raw(cached)
        
        # Query pgvector for semantic similarity + PostgreSQL for filters
        candidates = await self._query_candidates(capability)
        
        # Rank by composite score
        ranked = self._rank_candidates(candidates, capability)
        
        best = ranked[0]
        agent_card = await self._build_agent_card(best.agent_id)
        
        # Cache result
        await self.redis.setex(
            f"skill_match:{capability.skill_id}:{capability.min_level}",
            300,  # 5 min TTL
            agent_card.json()
        )
        
        return agent_card
```

---

### 2.3 Three-Layer Memory Integration

| Risk | Original Level | Mitigation Strategy | Residual Risk | Control Mechanism |
|------|----------------|---------------------|---------------|-------------------|
| **Data inconsistency across layers** | High | **Single writer pattern**: Only Memory Coordinator writes; agents read from appropriate layer; event sourcing for audit | Low | Memory Coordinator service; all writes go through it; reconciliation job hourly |
| **pgvector scaling for embeddings** | Medium | **Partition by tenant + project**; HNSW index with `m=16, ef_construction=200`; read replicas for queries | Low | Benchmark: 1M vectors < 50ms p99; auto-scale read replicas |
| **Redis memory pressure** | Medium | **TTL + LRU + Tiering**: Ephemeral TTL=24h; auto-evict to pgvector after 1h inactivity; Redis Cluster 6 shards | Low | Monitor: `used_memory < 80%`; alert; auto-scale shards |
| **Decision trace volume (7 years)** | Medium | **TimescaleDB hypertable** with compression; chunk by month; compress after 30 days; tier to S3 after 1 year | Low | Storage cost < $500/month at 10K events/sec; query < 1s for 1M rows |
| **Cross-layer query complexity** | Medium | **Unified Memory API**: Single `MemoryClient` with `get(context, layer?)`; smart routing; fallback chain | Low | API: `memory.get(agent_id, "ephemeral")` → `memory.get(agent_id, "persistent")` → `memory.get(agent_id, "trace")` |

**Implementation Priority**: Phase 0-1 (Weeks 1-8) - Memory Coordinator service + unified API

```python
# Unified Memory Client with smart routing
class MemoryClient:
    def __init__(self, redis: Redis, pgvector: PGVector, timescale: TimescaleDB):
        self.ephemeral = EphemeralMemory(redis)
        self.persistent = PersistentMemory(pgvector)
        self.trace = TraceMemory(timescale)
    
    async def store(self, memory: MemoryRecord) -> MemoryRef:
        """Single entry point - routes to appropriate layer(s)"""
        
        # Always store in trace (audit)
        trace_ref = await self.trace.store(memory)
        
        # Route based on memory type
        if memory.layer == MemoryLayer.EPHEMERAL:
            await self.ephemeral.store(memory)
        elif memory.layer == MemoryLayer.PERSISTENT:
            await self.persistent.store(memory)
            # Also cache in ephemeral for fast access
            await self.ephemeral.cache(memory, ttl=3600)
        elif memory.layer == MemoryLayer.ALL:
            await asyncio.gather(
                self.ephemeral.store(memory),
                self.persistent.store(memory)
            )
        
        return MemoryRef(trace_id=trace_ref.id, layers=memory.layer)
    
    async def retrieve(self, query: MemoryQuery) -> List[MemoryRecord]:
        """Smart retrieval with fallback chain"""
        
        # Try ephemeral first (fastest)
        if query.layer in [None, MemoryLayer.EPHEMERAL]:
            results = await self.ephemeral.query(query)
            if results and not query.require_persistent:
                return results
        
        # Try persistent (semantic search)
        if query.layer in [None, MemoryLayer.PERSISTENT]:
            results = await self.persistent.semantic_search(query)
            if results:
                # Promote to ephemeral cache
                await self.ephemeral.cache_batch(results, ttl=3600)
                return results
        
        # Fallback to trace (exact match, audit)
        if query.layer in [None, MemoryLayer.TRACE]:
            return await self.trace.query(query)
        
        return []

# Background reconciliation job (runs hourly)
async def reconcile_memory_layers():
    """Ensure consistency across layers"""
    # 1. Find trace records not in persistent (for PERSISTENT layer memories)
    missing = await timescale.query("""
        SELECT * FROM decision_trace 
        WHERE layer = 'PERSISTENT' 
        AND trace_id NOT IN (SELECT trace_id FROM persistent_memory)
        AND created_at > NOW() - INTERVAL '2 hours'
    """)
    
    # 2. Backfill persistent from trace
    for record in missing:
        await persistent_memory.store_from_trace(record)
    
    # 3. Clean expired ephemeral that should be in persistent
    await ephemeral.promote_expired_to_persistent()
```

---

### 2.4 50+ SDLC Workflow Library

| Risk | Original Level | Mitigation Strategy | Residual Risk | Control Mechanism |
|------|----------------|---------------------|---------------|-------------------|
| **Workflow explosion / maintenance burden** | High | **Workflow-as-Code + Composition**: Base workflows (10) + parameterized variants (50); generated from templates; versioned in Git | Low | Template engine; `workflow generate --stage testing --project-type api` |
| **LangGraph complexity for complex flows** | Medium | **Visual editor** (Flowise/n8n) for business users; code-first for engineers; both emit same LangGraph JSON | Medium | Dual-mode: 80% via visual, 20% code; CI validates both |
| **Human gate integration complexity** | High | **Standardized Approval Node**: Reusable LangGraph node with Slack/Email/Teams adapters; config-driven | Low | `ApprovalNode(config={approvers: ["tl", "po"], timeout: "4h", escalation: "dh"})` |
| **Testing 50+ workflows** | High | **Contract testing**: Each workflow has input/output schema; test harness runs 100 scenarios per workflow; property-based testing | Medium | CI gate: all workflows must pass contract tests; mutation testing on nodes |
| **Workflow versioning / migration** | Medium | **Semantic versioning** for workflows; migration scripts; canary deployment of new versions | Low | `workflow v2.1.0` deployed to 5% traffic; auto-rollback on error rate > 1% |

**Implementation Priority**: Phase 1 (Weeks 5-12) - Workflow template engine + 10 base workflows

```python
# Workflow Template Engine
class WorkflowTemplate:
    """Generate LangGraph workflows from templates"""
    
    BASE_WORKFLOWS = {
        "requirement_gathering": RequirementGatheringWorkflow,
        "planning": PlanningWorkflow,
        "development": DevelopmentWorkflow,
        "deployment_dev": DevDeploymentWorkflow,
        "testing": TestingWorkflow,
        "uat": UATWorkflow,
        "regression": RegressionWorkflow,
        "deployment_prod": ProdDeploymentWorkflow,
        "monitoring": MonitoringWorkflow,
        "incident_response": IncidentResponseWorkflow,
    }
    
    @classmethod
    def generate(cls, stage: str, project_type: ProjectType, 
                 config: WorkflowConfig) -> CompiledWorkflow:
        """Generate workflow from template + project-specific config"""
        
        base = cls.BASE_WORKFLOWS[stage]
        
        # Apply project-type customizations
        customized = base.customize_for(project_type)
        
        # Apply config (approval gates, timeouts, tools, etc.)
        configured = customized.configure(config)
        
        # Compile to LangGraph
        compiled = configured.compile(
            checkpointer=RedisSaver(redis_client),
            interrupt_before=config.human_gates  # Human-in-the-loop
        )
        
        return CompiledWorkflow(
            name=f"{stage}_{project_type.value}",
            version=config.version,
            graph=compiled,
            schema=configured.get_schema()
        )

# Example: Testing workflow with parameterized variants
class TestingWorkflow(WorkflowTemplate):
    @staticmethod
    def customize_for(project_type: ProjectType) -> 'TestingWorkflow':
        if project_type == ProjectType.REST_API:
            return TestingWorkflow().add_nodes([
                ContractTestNode(),
                LoadTestNode(k6_script="api_load.js"),
                SecurityScanNode(owasp=True)
            ])
        elif project_type == ProjectType.REACT_APP:
            return TestingWorkflow().add_nodes([
                VisualRegressionNode(playwright=True),
                AccessibilityNode(wcag="2.1_AA"),
                BundleSizeNode(budget_kb=500)
            ])
        # ... other project types
```

---

### 2.5 Policy Integration at 7 Enforcement Points

| Risk | Original Level | Mitigation Strategy | Residual Risk | Control Mechanism |
|------|----------------|---------------------|---------------|-------------------|
| **Policy sprawl / inconsistency** | High | **Policy as Code + GitOps**: All policies in Git; CI validates; ArgoCD deploys; single source of truth | Low | `opa test policies/` in CI; `opa eval` in admission controller; drift detection |
| **Performance at enforcement points** | Medium | **Decision caching**: Cache OPA decisions in Redis (TTL=60s); bundle policies into WASM for sidecar | Low | P99 < 5ms per decision; benchmark in CI |
| **Debugging policy decisions** | Medium | **Decision logs**: Every decision logged with input, rule trace, output; queryable in Grafana | Low | `opa eval --explain=full`; log to Loki; dashboard for policy authors |
| **Policy conflicts across points** | Medium | **Hierarchical policies**: Global > Tenant > Project > Agent; explicit deny-by-default; conflict detection in CI | Low | CI job: `opa eval --conflicts policies/`; fail build on conflict |
| **Emergency policy override** | High | **Break-glass procedure**: Signed policy override with 2-person approval; auto-expiry 4h; full audit | Low | `breakglass create --policy X --reason Y --approvers A,B --duration 4h` |

**Implementation Priority**: Phase 0-1 (Weeks 1-8) - Policy framework + 3 critical points first

```python
# Policy Framework with 7 Enforcement Points
class PolicyEngine:
    ENFORCEMENT_POINTS = [
        "k8s_admission",      # EP1: Pod creation
        "api_gateway",        # EP2: API request authz
        "workflow_orchestrator", # EP3: Workflow transitions
        "agent_runtime",      # EP4: Tool calls (sidecar)
        "database_rls",       # EP5: Row-level security
        "a2a_interceptor",    # EP6: Inter-agent messages
        "mcp_validator",      # EP7: Tool schema validation
    ]
    
    def __init__(self, opa_client: OPAClient, redis: Redis):
        self.opa = opa_client
        self.cache = redis
    
    async def evaluate(self, point: str, input_data: dict) -> PolicyDecision:
        # Check cache
        cache_key = f"policy:{point}:{hash(json.dumps(input_data, sort_keys=True))}"
        cached = await self.cache.get(cache_key)
        if cached:
            return PolicyDecision.parse_raw(cached)
        
        # Evaluate
        result = await self.opa.evaluate(f"enforcement/{point}", input_data)
        
        decision = PolicyDecision(
            allow=result.allow,
            obligations=result.obligations,
            trace=result.trace if input_data.get("debug") else None
        )
        
        # Cache (short TTL for dynamic policies)
        await self.cache.setex(cache_key, 60, decision.json())
        
        # Audit log (async, fire-and-forget)
        asyncio.create_task(self._audit_log(point, input_data, decision))
        
        return decision

# CI Validation Pipeline
# .github/workflows/policy-validation.yml
"""
- name: Validate Policies
  run: |
    # 1. Syntax check
    opa fmt --fail policies/
    
    # 2. Unit tests
    opa test policies/ -v
    
    # 3. Conflict detection
    opa eval --conflicts policies/
    
    # 4. Coverage
    opa test policies/ --coverage
    
    # 5. Performance benchmark
    opa bench -b policies/ -i test-inputs/
"""
```

---

### 2.6 Evidence-Based Skill Verification (Novel)

| Risk | Original Level | Mitigation Strategy | Residual Risk | Control Mechanism |
|------|----------------|---------------------|---------------|-------------------|
| **No industry standard for agent skill verification** | Critical | **Define our standard**: Publish "Agent Skill Verification Framework" (ASVF) as open spec; invite peers; become de facto standard | Medium | RFC process; GitHub repo; quarterly review; versioned spec |
| **Benchmark relevance to real work** | High | **Production-derived benchmarks**: Extract real tasks from completed projects; anonymize; use as benchmark suite; continuously update | Medium | Benchmark repo: `benchmarks/senior_developer/react_typescript/` with 50 tasks |
| **Evidence tampering / fabrication** | High | **Immutable evidence chain**: Evidence written to Decision Trace Memory (TimescaleDB) at creation; signed by orchestrator; verifiable | Low | Cryptographic hash chain; `evidence.verify_signature()` |
| **Skill decay / obsolescence** | Medium | **Automatic decay**: Evidence score decays 10%/quarter without refresh; auto-request re-verification; archive unused skills | Low | Background job: `decay_evidence_scores()`; alert agent owner |
| **Cross-organization portability** | Medium | **Verifiable Credentials (W3C VC)**: Issue skill credentials as VCs; verifiable by any party; revocable | Medium | `skill_registry.issue_credential(agent_id, skill_id)` → VC JWT |

**Implementation Priority**: Phase 1-2 (Weeks 5-20) - Start with internal standard; open-source in Phase 2

```python
# Evidence-Based Skill Verification Framework
class SkillVerificationFramework:
    """ASVF - Agent Skill Verification Framework v1.0"""
    
    EVIDENCE_WEIGHTS = {
        EvidenceType.BENCHMARK: 0.40,      # Standardized task completion
        EvidenceType.PEER_REVIEW: 0.30,    # Code review ratings
        EvidenceType.PRODUCTION_METRIC: 0.30,  # Real-world outcomes
    }
    
    MIN_EVIDENCE_PIECES = 3
    EVIDENCE_HALFLIFE_DAYS = 90  # Score decays 50% every 90 days
    
    async def verify_skill(self, agent_id: str, skill_id: str) -> SkillVerification:
        """Compute verified skill level from evidence"""
        
        # 1. Gather all evidence for this agent+skill
        evidence_list = await self.evidence_store.get_evidence(agent_id, skill_id)
        
        if len(evidence_list) < self.MIN_EVIDENCE_PIECES:
            return SkillVerification(
                skill_id=skill_id,
                level=SkillLevel.UNVERIFIED,
                confidence=0.0,
                reason=f"Insufficient evidence: {len(evidence_list)}/{self.MIN_EVIDENCE_PIECES}"
            )
        
        # 2. Compute weighted, time-decayed score
        weighted_score = 0.0
        total_weight = 0.0
        
        for ev in evidence_list:
            age_days = (now() - ev.created_at).days
            decay = 0.5 ** (age_days / self.EVIDENCE_HALFLIFE_DAYS)
            weight = self.EVIDENCE_WEIGHTS.get(ev.type, 0.1) * decay
            weighted_score += ev.score * weight
            total_weight += weight
        
        final_score = weighted_score / total_weight if total_weight > 0 else 0.0
        
        # 3. Map to skill level
        level = self._score_to_level(final_score)
        
        # 4. Issue Verifiable Credential
        vc = await self.vc_issuer.issue(
            subject=agent_id,
            credential=SkillCredential(skill_id=skill_id, level=level, score=final_score),
            expiration=now() + timedelta(days=180)
        )
        
        return SkillVerification(
            skill_id=skill_id,
            level=level,
            confidence=final_score,
            evidence_count=len(evidence_list),
            verifiable_credential=vc
        )
    
    def _score_to_level(self, score: float) -> SkillLevel:
        if score >= 0.90: return SkillLevel.EXPERT
        if score >= 0.75: return SkillLevel.SENIOR
        if score >= 0.60: return SkillLevel.INTERMEDIATE
        if score >= 0.40: return SkillLevel.NOVICE
        return SkillLevel.UNVERIFIED
```

---

### 2.7 DEPART Autonomous Loop

| Risk | Original Level | Mitigation Strategy | Residual Risk | Control Mechanism |
|------|----------------|---------------------|---------------|-------------------|
| **Reflect phase doesn't catch errors** | High | **Critic Agent**: Dedicated critic agent reviews Act output against Plan; uses structured rubric; blocks promotion on failure | Medium | Critic prompt: "Does output satisfy ALL acceptance criteria? List gaps." Must pass to proceed |
| **Track phase creates surveillance concerns** | Medium | **Purpose-limited telemetry**: Only track: goal achievement, resource usage, error rates, skill gaps. No content monitoring. Opt-out for sensitive projects. | Low | Data governance review; DPIA completed; minimal data principle |
| **Divide/Evaluate becomes bottleneck** | Medium | **Parallel decomposition**: Multiple planner agents decompose in parallel; consensus via voting; cache decompositions for similar goals | Low | Benchmark: goal → capabilities < 30s p99; cache hit rate > 60% |
| **Autonomous loop runs away (cost/time)** | High | **Hard budgets per phase**: Divide=500 tokens, Evaluate=1000, Plan=2000, Act=variable (task budget), Reflect=1000, Track=100. Hard stop at 110%. | Low | Token counter in ControlRoomAgent; `assert total_tokens < budget * 1.1` |
| **Re-planning loop instability** | High | **Damping**: Exponential backoff on re-plans (1min, 2min, 4min); max 3 re-plans; require human approval for 4th; log re-plan reason | Low | Metric: `replan_damping_active`; alert if re-plan frequency > 1/hour |

**Implementation Priority**: Phase 0-1 (Weeks 1-8) - Implement with Critic Agent + hard budgets

```python
# DEPART Loop with Critic Agent and Hard Budgets
class DEPARTLoop:
    PHASE_BUDGETS = {
        "divide": 500,
        "evaluate": 1000,
        "plan": 2000,
        "act": None,  # Task-specific
        "reflect": 1000,
        "track": 100,
    }
    
    MAX_REPLANS = 3
    REPLAN_BACKOFF = [60, 120, 240]  # seconds
    
    def __init__(self, critic_agent: CriticAgent, token_counter: TokenCounter):
        self.critic = critic_agent
        self.tokens = token_counter
    
    async def execute(self, goal: Goal, context: ProjectContext) -> DEPARTResult:
        total_budget = sum(b for b in self.PHASE_BUDGETS.values() if b) + 10000  # task budget
        self.tokens.set_budget(total_budget)
        
        for attempt in range(self.MAX_REPLANS + 1):
            try:
                # DIVIDE
                capabilities = await self._phase_divide(goal, context)
                
                # EVALUATE
                skill_gaps = await self._phase_evaluate(capabilities, context)
                
                # PLAN
                plan = await self._phase_plan(skill_gaps, goal, context)
                
                # ACT (with task budget)
                result = await self._phase_act(plan, context)
                
                # REFLECT (Critic Agent reviews)
                critique = await self.critic.review(plan, result)
                if not critique.passes:
                    raise ReflectionFailed(critique.gaps)
                
                # TRACK
                await self._phase_track(goal, plan, result, critique)
                
                return DEPARTResult(success=True, result=result, critique=critique)
                
            except ReflectionFailed as e:
                if attempt >= self.MAX_REPLANS:
                    # Final attempt: broaden objectives + human escalation
                    return await self._escalate_to_human(goal, e.gaps)
                
                # Wait with exponential backoff
                await asyncio.sleep(self.REPLAN_BACKOFF[attempt])
                
                # Broaden objectives for next attempt
                goal = self._broaden_objectives(goal, e.gaps)
        
        return DEPARTResult(success=False, error="Max re-plans exceeded")

class CriticAgent:
    """Dedicated critic for Reflect phase"""
    
    RUBRIC = """
    Evaluate the ACT output against the PLAN:
    1. COMPLETENESS: Were ALL acceptance criteria met? (yes/no each)
    2. CORRECTNESS: Does output match specification? (yes/no)
    3. QUALITY: Does code pass CI gates? (yes/no)
    4. SECURITY: Any policy violations? (list)
    5. EVIDENCE: Was evidence produced for skill registry? (yes/no)
    
    Output: JSON with passes=true/false, gaps=[], score=0.0-1.0
    """
    
    async def review(self, plan: Plan, result: ActResult) -> Critique:
        prompt = self.RUBRIC + f"\n\nPLAN: {plan.json()}\n\nRESULT: {result.json()}"
        response = await self.llm.structured_output(Critique, prompt)
        return response
```

---

### 2.8 Cross-Project Agent Memory

| Risk | Original Level | Mitigation Strategy | Residual Risk | Control Mechanism |
|------|----------------|---------------------|---------------|-------------------|
| **Knowledge leakage across tenants** | Critical | **Hard tenant isolation**: Separate pgvector collections per tenant; Memory Coordinator enforces; audit trail on cross-tenant access attempts | Low | `memory.query(tenant_id=X)` fails if caller tenant != X; tested in CI |
| **Poisoned knowledge from failed projects** | High | **Quality gates on knowledge ingestion**: Only promote to persistent memory after: project success + positive retrospective + human approval | Medium | `memory.promote()` requires `project_status=SUCCESS` + `retrospective_rating>=4` |
| **Memory bloat / irrelevance** | Medium | **Automatic curation**: TTL on knowledge chunks; access-frequency decay; quarterly "memory review" by agent; archive unused | Low | `memory.curator.run()` weekly; metrics: `chunks_archived`, `storage_reduction` |
| **Semantic drift in embeddings** | Medium | **Embedding versioning**: Track embedding model version; re-embed on model upgrade; A/B test retrieval quality | Low | `embedding_model_version` column; migration job on model change |
| **Competitive advantage leakage** | Medium | **Project classification**: Public/Internal/Confidential/Secret; memory inheritance follows classification; Secret projects never share | Low | Classification enforced at Memory Coordinator; `project.classification` checked on every query |

**Implementation Priority**: Phase 2 (Weeks 13-24) - After core memory works

```python
# Cross-Project Memory with Tenant Isolation & Quality Gates
class CrossProjectMemory:
    def __init__(self, pgvector: PGVector, pg: Pool, classifier: ProjectClassifier):
        self.vectors = pgvector
        self.pg = pg
        self.classifier = classifier
    
    async def ingest_knowledge(self, project_id: str, knowledge: KnowledgeChunk) -> IngestionResult:
        """Ingest knowledge from completed project with quality gates"""
        
        # 1. Verify project classification
        classification = await self.classifier.get_classification(project_id)
        if classification == Classification.SECRET:
            return IngestionResult(allowed=False, reason="SECRET projects cannot share knowledge")
        
        # 2. Verify project success
        project = await self.pg.fetchrow("SELECT status, retrospective_rating FROM projects WHERE id=$1", project_id)
        if project["status"] != "SUCCESS":
            return IngestionResult(allowed=False, reason=f"Project status: {project['status']}")
        if project["retrospective_rating"] < 4:
            return IngestionResult(allowed=False, reason=f"Retrospective rating too low: {project['retrospective_rating']}")
        
        # 3. Human approval for CONFIDENTIAL
        if classification == Classification.CONFIDENTIAL:
            approval = await self.approval_service.request(
                type="knowledge_sharing",
                project_id=project_id,
                required_approvers=["project_owner", "security_officer"]
            )
            if not approval.granted:
                return IngestionResult(allowed=False, reason="Human approval denied")
        
        # 4. Ingest with tenant-scoped collection
        tenant_id = await self._get_tenant_id(project_id)
        collection = f"tenant_{tenant_id}_knowledge"
        
        await self.vectors.add_documents(
            collection=collection,
            documents=[knowledge.content],
            metadatas=[{
                "project_id": project_id,
                "classification": classification.value,
                "source_agent": knowledge.source_agent,
                "created_at": knowledge.created_at.isoformat(),
                "tags": knowledge.tags
            }],
            ids=[knowledge.id]
        )
        
        # 5. Log for audit
        await self.audit.log(KnowledgeIngestedEvent(...))
        
        return IngestionResult(allowed=True, collection=collection)
    
    async def query_knowledge(self, query: KnowledgeQuery, requester_tenant_id: str) -> List[KnowledgeChunk]:
        """Query with tenant isolation"""
        
        # Enforce tenant boundary
        collection = f"tenant_{requester_tenant_id}_knowledge"
        
        # Verify requester can access this collection
        if not await self._can_access_collection(requester_tenant_id, collection):
            raise PermissionError("Cross-tenant knowledge access denied")
        
        # Semantic search with classification filter
        results = await self.vectors.similarity_search(
            collection=collection,
            query=query.text,
            k=query.top_k,
            filter={"classification": {"$in": query.allowed_classifications}}
        )
        
        return [KnowledgeChunk.from_doc(doc) for doc in results]
```

---

### 2.9 Automated Compliance Evidence Collection

| Risk | Original Level | Mitigation Strategy | Residual Risk | Control Mechanism |
|------|----------------|---------------------|---------------|-------------------|
| **Incomplete evidence for auditors** | High | **Evidence map per framework**: SOC2→CC6.1, CC7.2, etc.; GDPR→Art.30, Art.32; automated collection mapped to controls | Medium | `compliance.map_framework("SOC2")` → list of required evidence + collection status |
| **Evidence not tamper-proof** | High | **Immutable Decision Trace**: All evidence sourced from append-only TimescaleDB; cryptographic hash chain; verifiable | Low | `evidence.verify_integrity()` → cryptographic proof |
| **Manual effort to package for audit** | High | **Automated evidence packager**: `compliance package --framework SOC2 --period 2026-Q1` → ZIP with index, evidence, mappings | Medium | One-click package generation; CI validates completeness before release |
| **Framework changes break collection** | Medium | **Framework-as-Code**: Control mappings in Git; tests validate evidence → control mapping; PR required for framework updates | Low | `compliance test-mappings` in CI; fail on broken mapping |
| **Real-time compliance monitoring** | Medium | **Continuous compliance**: Stream processing on Decision Trace; alert on control violations (e.g., unapproved production deploy) | Low | Flink/KSQL stream: `SELECT * FROM decision_trace WHERE control='CC6.1' AND compliant=false` |

**Implementation Priority**: Phase 2-3 (Weeks 13-32) - After Decision Trace Memory stable

```python
# Automated Compliance Evidence Collection
class ComplianceEvidenceCollector:
    FRAMEWORK_MAPPINGS = {
        "SOC2": {
            "CC6.1": {"evidence_types": ["deployment_approval", "change_management"], "frequency": "continuous"},
            "CC7.2": {"evidence_types": ["incident_response", "monitoring_alerts"], "frequency": "continuous"},
            "CC8.1": {"evidence_types": ["change_approval", "rollback_test"], "frequency": "per_change"},
        },
        "GDPR": {
            "Art.30": {"evidence_types": ["data_processing_record", "data_flow_map"], "frequency": "quarterly"},
            "Art.32": {"evidence_types": ["encryption_verification", "access_control_audit"], "frequency": "continuous"},
            "Art.33": {"evidence_types": ["breach_notification_log", "incident_response_time"], "frequency": "per_incident"},
        },
    }
    
    async def collect_evidence(self, framework: str, period: Period) -> EvidencePackage:
        """Collect all evidence for a framework in a period"""
        
        mapping = self.FRAMEWORK_MAPPINGS[framework]
        evidence_items = []
        
        for control_id, spec in mapping.items():
            # Query Decision Trace Memory for relevant events
            events = await self.trace_memory.query(
                TraceQuery(
                    control_id=control_id,
                    start_time=period.start,
                    end_time=period.end,
                    evidence_types=spec["evidence_types"]
                )
            )
            
            # Verify integrity
            for event in events:
                if not await self._verify_event_integrity(event):
                    raise IntegrityError(f"Event {event.id} failed integrity check")
            
            evidence_items.append(EvidenceItem(
                control_id=control_id,
                events=events,
                collected_at=now(),
                collector_version="1.0"
            ))
        
        # Generate package
        package = EvidencePackage(
            framework=framework,
            period=period,
            items=evidence_items,
            generated_at=now(),
            index=self._generate_index(evidence_items)
        )
        
        # Sign package
        package.signature = await self.signer.sign(package.hash())
        
        return package
    
    async def continuous_monitor(self) -> AsyncIterator[ComplianceAlert]:
        """Stream processing for real-time compliance"""
        async for event in self.trace_memory.stream():
            for framework, mapping in self.FRAMEWORK_MAPPINGS.items():
                for control_id, spec in mapping.items():
                    if event.control_id == control_id and not event.compliant:
                        yield ComplianceAlert(
                            framework=framework,
                            control_id=control_id,
                            event=event,
                            severity=self._severity(control_id),
                            timestamp=now()
                        )
```

---

## 3. Revised Phase Plan with Risk Controls

### Phase 0: Foundation + Risk Validation (Weeks 1-4)

| Week | Deliverable | Risk Control | Go/No-Go Criteria |
|------|-------------|--------------|-------------------|
| 1 | K8s + Redis Cloud + Cloud SQL + LangGraph Cloud | Use managed services only | All services healthy; latency benchmarks met |
| 2 | Minimal ControlRoomAgent (ADK) + A2A registration | Max 3-agent team formation | Forms team for 1 goal type; < 5 min |
| 3 | Skill Registry (CRUD + pgvector) + AgentCard | Evidence schema defined | 10 skills registered; match P99 < 100ms |
| 4 | **Phase 0 Integration Test**: ControlRoomAgent → Skill Registry → A2A → 3 agents execute 1 task | End-to-end autonomous delivery | **Go criteria**: Task completed; human gates passed; evidence recorded |

**Team**: 4 engineers (2 platform, 2 AI)  
**Budget**: $100K (mostly managed services)  
**Kill Criteria**: If ControlRoomAgent cannot form team autonomously for 3 different goal types → pivot to Kore.ai/IBM

---

### Phase 1: Core Differentiators (Weeks 5-12)

| Week | Deliverable | Risk Control | Success Metric |
|------|-------------|--------------|----------------|
| 5-6 | Automated Evidence Pipeline (CI/CD → Skill Registry) | Every PR updates evidence; gate blocks stale | 100% skills have fresh evidence (<30 days) |
| 7-8 | 3-Layer Memory Coordinator + Unified API | Reconciliation job; fallback chain tested | Cross-layer query P99 < 200ms; zero data loss |
| 9-10 | Policy Engine (3 critical points: K8s, API, Workflow) | OPA WASM sidecar; decision caching; CI validation | Policy decision P99 < 5ms; zero conflicts in CI |
| 11-12 | 10 Base SDLC Workflows (template engine) | Contract testing; visual editor; versioning | 10 workflows deployed; 100 scenarios each pass |

**Team**: 6 engineers (add 1 policy, 1 memory)  
**Budget**: $300K  
**Kill Criteria**: If evidence pipeline not automated → manual process unsustainable at scale

---

### Phase 2: Intelligence & Compliance (Weeks 13-24)

| Week | Deliverable | Risk Control | Success Metric |
|------|-------------|--------------|----------------|
| 13-15 | DEPART Loop + Critic Agent + Hard Budgets | Token counters; max re-plans; backoff | 80% goals achieved without re-plan; 0 budget overruns |
| 16-18 | Cross-Project Memory + Quality Gates | Tenant isolation tested; classification enforced | Zero cross-tenant leaks in pen test; 90% knowledge promotion rate |
| 19-21 | Compliance Evidence Collector (SOC2 + GDPR) | Framework mappings in Git; automated packaging | One-click SOC2 package; 100% controls mapped |
| 22-24 | Self-Healing Agents (auto-retry, PR creation) | Healing actions logged; human review queue | 60% incidents auto-resolved; MTTR < 15min |

**Team**: 8 engineers (add 1 compliance, 1 ML)  
**Budget**: $600K  
**Kill Criteria**: If cross-project memory has leakage → isolate tenants completely

---

### Phase 3: Enterprise Scale (Weeks 25-36)

| Week | Deliverable | Risk Control | Success Metric |
|------|-------------|--------------|----------------|
| 25-28 | Human-Agent Collaboration UI | Real-time A2A viz; decision trace explorer | PO/TL task completion 50% faster |
| 29-32 | Predictive Analytics (milestone risk, capacity) | Model versioning; A/B testing; explainability | 85% milestone prediction accuracy |
| 33-36 | Global Deployment + Marketplace | Multi-region Active-Active; AgentCard signing | EU/US/APAC compliant; 10 partner skills |

**Team**: 8 engineers (add 1 frontend, 1 DevRel)  
**Budget**: $800K  

---

## 4. Total Investment Comparison

| Approach | Timeline | Peak Team | Total Cost | Risk Profile |
|----------|----------|-----------|------------|--------------|
| **Original (Build All)** | 40 weeks | 17 | $5.0M | High (all risk internal) |
| **Hybrid (Recommended)** | 36 weeks | 8 | **$1.8M** | **Medium (platform risk on vendors)** |
| **Buy (Kore.ai/IBM)** | 4 weeks | 2 (config) | $500K-$1M/yr | Low (vendor risk) |

**Hybrid saves 64% cost, 53% team, 10% time vs full build**  
**Hybrid adds 9 months vs buy, but gives: IP ownership, data sovereignty, SDLC depth, differentiation**

---

## 5. Decision Checklist for Leadership

```
□ Do we need data sovereignty (on-prem / air-gapped / specific jurisdiction)?
□ Are we building an agent platform as a product to sell?
□ Do we need full SDLC automation (requirements → production support)?
□ Do we have platform engineering capability (K8s, GitOps, observability)?
□ Can we invest 36 weeks and $1.8M before differentiable value?
□ Do we have appetite for technical risk on novel components (skill evidence, DEPART)?

IF ≥4 YES → Hybrid Build (this strategy)
IF 2-3 YES → Hybrid but extend Kore.ai/IBM with custom skills/workflows
IF ≤1 YES  → Buy Kore.ai or IBM watsonx Orchestrate
```

---

## 6. Vendor Evaluation Criteria (If Buying)

If the decision is to buy, evaluate on **our differentiators**:

| Differentiator | Kore.ai | IBM watsonx | LangGraph+CrewAI+ADK (DIY) |
|----------------|---------|-------------|----------------------------|
| Skill Evidence Verification | ❌ | ❌ | 🔧 Buildable |
| 3-Layer Memory Architecture | ⚠️ Partial | ⚠️ Partial | ✅ Buildable |
| Policy-as-Code (7 points) | ⚠️ Basic RBAC | ✅ Control Plane | ✅ Buildable |
| SDLC Workflow Library | ❌ Chat/Process only | ❌ Limited | ✅ Buildable |
| A2A/MCP Native | 🔄 Agent Protocol | ❌ Proprietary | ✅ ADK has A2A |
| Cross-Project Agent Memory | ❌ | ❌ | 🔧 Buildable |
| Automated Compliance Evidence | ❌ | ⚠️ Partial | 🔧 Buildable |
| Data Sovereignty | Cloud only | Cloud only | ✅ Any K8s |
| **Total Cost (3 years)** | **$1.5M-3M** | **$1.5M-3M** | **$1.8M build + $0.5M/yr ops** |

---

*Strategy Document Version: 1.0*  
*Date: 2026-11-28*  
*Classification: Internal - Decision Support*