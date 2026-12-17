# SWEETGRASS SPECIFICATION — page 2 of 2

## 7. GraphQL Schema

### 7.1 Type Definitions

```graphql
type Query {
  # Get a Braid by ID
  braid(id: ID!): Braid
  
  # Get Braids for a data hash
  braidsForData(hash: String!): [Braid!]!
  
  # Get provenance graph
  provenanceGraph(entity: ID!, depth: Int): ProvenanceGraph!
  
  # Query Braids
  braids(filter: BraidFilter, pagination: Pagination): BraidConnection!
  
  # Get attribution chain
  attributionChain(entity: ID!): AttributionChain!
  
  # Search Braids
  search(query: String!, limit: Int): [Braid!]!
}

type Braid {
  id: ID!
  type: String!
  dataHash: String!
  mimeType: String!
  size: Int!
  wasGeneratedBy: Activity
  wasDerivedFrom: [Braid!]!
  derivedInto: [Braid!]!
  wasAttributedTo: Agent!
  generatedAtTime: DateTime!
  metadata: JSON
  signature: Signature!
  loamCommit: LoamCommitRef
}

type Activity {
  id: ID!
  type: ActivityType!
  used: [UsedEntity!]!
  wasAssociatedWith: [AgentAssociation!]!
  startedAtTime: DateTime!
  endedAtTime: DateTime
  computeUnits: Float
  storageBytes: Int
  rhizoSession: ID
  toadstoolTask: ID
}

type Agent {
  did: ID!
  type: AgentType!
  name: String
  braidsCreated: [Braid!]!
  activitiesPerformed: [Activity!]!
  reputation: Float
}

type ProvenanceGraph {
  root: Braid!
  entities: [Braid!]!
  activities: [Activity!]!
  edges: [ProvenanceEdge!]!
  depth: Int!
}

type AttributionChain {
  entity: Braid!
  contributors: [ContributorShare!]!
  totalCompute: Float!
  totalStorage: Int!
}

type ContributorShare {
  agent: Agent!
  role: AgentRole!
  share: Float!
  direct: Boolean!
}
```

### 7.2 Example Queries

```graphql
# Get full provenance for a data hash
query GetProvenance($hash: String!) {
  braidsForData(hash: $hash) {
    id
    generatedAtTime
    wasGeneratedBy {
      type
      startedAtTime
      endedAtTime
      computeUnits
      wasAssociatedWith {
        agent { did, name }
        role
      }
    }
    wasDerivedFrom {
      id
      dataHash
      wasAttributedTo { did }
    }
  }
}

# Get attribution chain for economic reward
query GetAttribution($entity: ID!) {
  attributionChain(entity: $entity) {
    contributors {
      agent { did, name }
      role
      share
      direct
    }
    totalCompute
  }
}

# Search for Braids by keyword
query SearchBraids($query: String!) {
  search(query: $query, limit: 10) {
    id
    dataHash
    mimeType
    wasAttributedTo { did, name }
    generatedAtTime
  }
}
```

---

## 8. API Specification

### 8.1 tarpc Service Definition (Primary)

Per `PRIMAL_SOVEREIGNTY.md`: **pure Rust, no gRPC, no protobuf, no vendor lock-in.**

```rust
#[tarpc::service]
pub trait SweetGrassRpc {
    // Braid operations
    async fn create_braid(data: Vec<u8>, mime_type: String, metadata: Option<String>) -> Result<Braid, RpcError>;
    async fn get_braid(id: BraidId) -> Result<Option<Braid>, RpcError>;
    async fn get_braid_by_hash(hash: ContentHash) -> Result<Option<Braid>, RpcError>;
    async fn query_braids(filter: QueryFilter) -> Result<Vec<Braid>, RpcError>;
    async fn delete_braid(id: BraidId) -> Result<bool, RpcError>;

    // Provenance
    async fn provenance_graph(hash: ContentHash, max_depth: Option<usize>) -> Result<ProvenanceGraph, RpcError>;
    async fn export_provo(hash: ContentHash) -> Result<JsonLdDocument, RpcError>;

    // Attribution
    async fn attribution_chain(hash: ContentHash) -> Result<AttributionChain, RpcError>;

    // Anchoring (delegates to persistence capability)
    async fn anchor_braid(braid_id: BraidId) -> Result<AnchorResult, RpcError>;
    async fn verify_anchor(braid_id: BraidId) -> Result<VerifyResult, RpcError>;

    // Health & capability
    async fn health() -> Result<HealthStatus, RpcError>;
}
```

### 8.1.1 JSON-RPC 2.0 (Required IPC)

Per wateringHole `UNIVERSAL_IPC_STANDARD_V3`, JSON-RPC 2.0 over Unix domain sockets
is the required baseline protocol. Method names follow `{domain}.{operation}` per
`SEMANTIC_METHOD_NAMING_STANDARD.md`.

| Domain         | Operations                                                        |
|----------------|-------------------------------------------------------------------|
| `braid`        | create, get, get\_by\_hash, query, delete, commit, anchor         |
| `anchoring`    | anchor, verify                                                    |
| `provenance`   | graph, export\_provo, export\_graph\_provo                        |
| `attribution`  | chain, calculate\_rewards, top\_contributors, witness             |
| `compression`  | compress\_session, create\_meta\_braid                            |
| `contribution` | record, record\_session, record\_dehydration                      |
| `health`       | check, liveness, readiness                                        |
| `pipeline`     | attribute                                                         |
| `capability`   | list                                                              |
| `capabilities` | list                                                              |
| `auth`         | check, mode, peer\_info                                           |
| `lifecycle`    | status                                                            |
| `tools`        | list, call                                                        |
| `composition`  | tower\_health                                                     |

### 8.2 REST API

```yaml
openapi: 3.0.0
info:
  title: SweetGrass API
  version: 1.0.0

paths:
  /braids:
    post:
      summary: Create a new Braid
    get:
      summary: Query Braids

  /braids/{braid_id}:
    get:
      summary: Get Braid by ID

  /braids/by-hash/{data_hash}:
    get:
      summary: Get Braids for a data hash

  /braids/{braid_id}/provenance:
    get:
      summary: Get provenance graph
      parameters:
        - name: depth
          in: query
          schema:
            type: integer

  /braids/{braid_id}/attribution:
    get:
      summary: Get attribution chain

  /search:
    get:
      summary: Search Braids
      parameters:
        - name: q
          in: query
          required: true
          schema:
            type: string

  /graphql:
    post:
      summary: GraphQL endpoint
```

---

## 9. Economic Integration (sunCloud)

### 9.1 Contribution Calculation

SweetGrass provides the data for sunCloud's Radiating Attribution:

```rust
/// Calculate contributions for reward distribution
pub async fn calculate_contributions(
    &self,
    entity: EntityReference,
) -> Result<ContributionMetrics, SweetGrassError> {
    // Get full provenance graph
    let graph = self.get_provenance_graph(&entity, None).await?;
    
    // Calculate contribution shares
    let mut contributions = HashMap::new();
    
    for braid in graph.entities.values() {
        // Direct creator
        let creator = &braid.was_attributed_to;
        contributions.entry(creator.clone())
            .or_insert(ContributionAccumulator::default())
            .add_direct_contribution(1.0);
        
        // Activity participants
        if let Some(activity) = &braid.was_generated_by {
            for assoc in &activity.was_associated_with {
                let share = role_weight(&assoc.role);
                contributions.entry(assoc.agent.clone())
                    .or_insert(ContributionAccumulator::default())
                    .add_activity_contribution(share, activity.ecop.compute_units);
            }
        }
        
        // Inherited contributions from sources
        for source in &braid.was_derived_from {
            let source_contributions = self.get_contributions(&source).await?;
            for (agent, share) in source_contributions {
                contributions.entry(agent)
                    .or_insert(ContributionAccumulator::default())
                    .add_inherited_contribution(share * INHERITANCE_DECAY);
            }
        }
    }
    
    // Normalize to sum to 1.0
    let total: f64 = contributions.values().map(|c| c.total()).sum();
    let normalized: Vec<ContributorShare> = contributions
        .into_iter()
        .map(|(agent, acc)| ContributorShare {
            agent,
            share: acc.total() / total,
            direct: acc.direct > 0.0,
            role: acc.primary_role(),
        })
        .collect();
    
    Ok(ContributionMetrics {
        entity,
        contributors: normalized,
        total_compute: graph.total_compute(),
        total_storage: graph.total_storage(),
    })
}

/// Weight multipliers for different roles
fn role_weight(role: &AgentRole) -> f64 {
    match role {
        AgentRole::Creator => 1.0,
        AgentRole::Contributor => 0.5,
        AgentRole::ComputeProvider => 0.3,
        AgentRole::StorageProvider => 0.2,
        AgentRole::DataProvider => 0.4,
        AgentRole::Validator => 0.1,
        AgentRole::Publisher => 0.1,
        AgentRole::Custom(_) => 0.2,
    }
}

const INHERITANCE_DECAY: f64 = 0.7; // Each generation inherits 70%
```

### 9.2 sunCloud Interface

```rust
/// sunCloud economic interface
pub trait SunCloudInterface {
    /// Get contribution metrics for reward distribution
    async fn get_contributions(&self, entity: EntityReference) -> Result<ContributionMetrics, Error>;
    
    /// Record reward distribution
    async fn record_distribution(
        &self,
        entity: EntityReference,
        distributions: Vec<RewardDistribution>,
    ) -> Result<DistributionReceipt, Error>;
    
    /// Get total contributions by agent
    async fn get_agent_contributions(&self, agent: Did) -> Result<AgentContributions, Error>;
}

#[derive(Clone, Debug)]
pub struct RewardDistribution {
    pub agent: Did,
    pub amount: Decimal,
    pub currency: Currency,
    pub share: f64,
    pub reason: DistributionReason,
}
```

---

## 10. Performance Targets

| Metric | Target | Notes |
|--------|--------|-------|
| Braid creation latency | < 50ms | Including signing |
| Braid lookup by ID | < 5ms | Indexed |
| Braids by hash | < 10ms | Indexed |
| Provenance graph (depth 5) | < 100ms | Graph traversal |
| Attribution calculation | < 200ms | Full chain |
| GraphQL query | < 50ms | Simple queries |
| Full-text search | < 100ms | 10 results |
| Event processing | > 1000/sec | From ToadStool |

---

## 11. Security Considerations

### 11.1 Signature Verification

- All Braids must be signed
- Signatures verified on retrieval
- Invalid signatures rejected

### 11.2 Access Control

- Braids can be public or private
- Private Braids require BearDog authorization
- Query results filtered by access

### 11.3 Data Integrity

- Content hashes verified on linking
- Circular dependencies detected and rejected
- Temporal consistency enforced

### 11.4 Privacy

- Metadata can be encrypted
- Selective disclosure supported
- Zero-knowledge proofs (future)

---

## 12. Implementation Roadmap

### Phase 1: Core Engine — COMPLETE (v0.1.0–v0.5.0)
- [x] Braid data structures (W3C PROV-O aligned)
- [x] JSON-LD context and serialization
- [x] In-memory Braid store
- [x] PostgreSQL and redb storage backends
- [x] Content hashing (SHA-256)

### Phase 2: Event Processing — COMPLETE (v0.5.0–v0.6.0)
- [x] Session event listener (capability-based, mock isolation)
- [x] Dehydration handler (session compression)
- [x] Automatic Braid generation from sessions
- [x] Anchoring client (capability-based, mock isolation)

### Phase 3: Query Engine — COMPLETE (v0.6.0–v0.7.0)
- [x] Provenance graph traversal
- [x] Attribution chain calculation
- [x] PROV-O JSON-LD export
- [ ] Full-text search (planned v0.9.0+)

### Phase 4: Economic Integration — PARTIAL (v0.7.0–v0.7.39)
- [x] Contribution calculation
- [x] Attribution normalization and radiating attribution
- [ ] sunCloud interface (planned v0.9.0)
- [ ] Reward tracking (planned v0.9.0)

### Phase 5: Protocol & Deployment — COMPLETE (v0.7.0–v0.7.20)
- [x] tarpc primary RPC (pure Rust, no gRPC)
- [x] JSON-RPC 2.0 with `{domain}.{operation}` naming
- [x] REST fallback API
- [x] UniBin binary (`sweetgrass server|status|capabilities|socket|--version`)
- [x] `capability.list` for runtime discovery
- [x] ecoBin compliance (pure Rust, no C deps)
- [x] TOML config with XDG hierarchy

### Phase 6: Hardening — IN PROGRESS (v0.7.9–v0.7.39)
- [x] `#![forbid(unsafe_code)]` on all crates
- [x] Zero `unwrap`/`expect`/`panic!` in production
- [x] SPDX headers and AGPL-3.0-or-later licensing
- [x] Criterion benchmarks (7 groups)
- [x] Chaos and fault-injection tests
- [x] Fuzz targets (3) and property tests (proptest)
- [x] Privacy features (PrivacyMetadata on BraidMetadata, braid.create privacy param, braid.get access enforcement)
- [ ] Security audit

### Planned: v0.8.0+ — Real Deployment
- [ ] Connect to deployed primals (BearDog signing, LoamSpine anchoring)
- [ ] Multi-primal integration tests over real sockets
- [ ] Protocol negotiation (tarpc-preferred, JSON-RPC fallback)
- [ ] Zero-copy evolution (hot-path clone reduction)

### Planned: v0.9.0 — sunCloud
- [ ] sunCloud attribution API
- [ ] Real-time attribution streaming
- [ ] Payment flow integration

### Planned: v1.0.0 — GA
- [ ] API versioning
- [ ] Full PROV-O compliance
- [ ] Distributed provenance across primals
- [ ] Kubernetes manifests and deploy graphs

---

## 13. References

- [W3C PROV-O](https://www.w3.org/TR/prov-o/) — Provenance Ontology
- [JSON-LD](https://json-ld.org/) — Linked Data in JSON
- [W3C DIDs](https://www.w3.org/TR/did-core/) — Decentralized Identifiers
- [Schema.org](https://schema.org/) — Shared vocabulary
- rhizoCrypt Specification — Ephemeral DAG (see `ecoPrimals/phase2/rhizoCrypt/`)
- LoamSpine Specification — Permanent storage (see `ecoPrimals/phase2/loamSpine/`)
- BearDog Specification — Identity and signing (see `ecoPrimals/phase1/beardog/`)

---

## Appendix A: Example Workflow (Scientific Discovery)

```
1. Researcher imports genomic dataset
   → SweetGrass creates Braid:
     - dataHash: sha256:abc123...
     - wasAttributedTo: did:key:researcher
     - metadata: { source: "NCBI", accession: "NC_000001" }

2. ToadStool runs AlphaFold prediction
   → SweetGrass creates Braid:
     - dataHash: sha256:def456... (predicted structure)
     - wasGeneratedBy: {
         type: "Computation",
         used: [{ entity: "sha256:abc123...", role: "input" }],
         wasAssociatedWith: [
           { agent: did:key:researcher, role: "Creator" },
           { agent: did:key:compute-node, role: "ComputeProvider" }
         ],
         computeUnits: 1.5
       }
     - wasDerivedFrom: [Braid for input sequence]

3. Structure committed to LoamSpine
   → Braid updated with loamCommit reference
   → Permanent, verifiable provenance

4. Years later: Discovery leads to drug target
   → sunCloud calculates attribution:
     - Researcher: 40% (Creator)
     - Compute provider: 20% (ComputeProvider)
     - NCBI: 15% (DataProvider, inherited)
     - AlphaFold team: 10% (SoftwareAgent citation)
     - gAIa commons: 15% (reversion of unreachable)

5. Revenue distributed automatically
   → All contributors rewarded proportionally
   → Permanent record in LoamSpine
```

---

*SweetGrass: Weaving the stories that give data its meaning.*

