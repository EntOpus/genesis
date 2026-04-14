# Genesis

## Description

Genesis is the unit lifecycle and traceability backend service for the enterprise software platform. It tracks every produced unit from birth on the production line through field service and end of life. Genesis is the connective tissue between the other platform services -- it does not duplicate their data but references it to provide a unified, authoritative view of each unit's complete history.

The platform is written in Rust and provides a GraphQL API for consuming data. Genesis stores production records, bills of materials, installed software, applicable documentation, calibration data, and the full field service history for every unit. When richer detail is needed, it references sibling services:

- **Sparta** for spare part specifications, compatibility matrices, and replacement chains
- **Artemis** for software artifact downloads, changelogs, and update availability
- **Adeptus** for rendered documentation -- manuals, safety notes, service bulletins
- **DAM + CDN** for associated media such as photos, diagrams, and test result scans

Genesis answers two fundamental questions for any produced unit:

1. **What exactly is in this unit right now?** (backward traceability)
2. **Which units are affected by this part, this firmware, or this safety note?** (forward traceability)

It also powers the customer-facing unit lookup experience, where an end customer selects their unit by serial number and sees compatible spare parts, applicable documentation, available software updates, and the complete service history -- all resolved through the appropriate sibling services.

## Features

### Core Features

- **Birth Records**: Capture the complete as-built configuration at production -- serial number, hardware revision, production batch/lot, production line, site, date, and operator IDs
- **Bill of Materials As-Built**: Record the exact parts installed in each unit at assembly, referencing Sparta part IDs with specific revisions and lot numbers
- **Software As-Shipped**: Record the exact firmware and software versions flashed at production, referencing Artemis artifact IDs with versions and install dates
- **Documentation As-Applicable**: Track which documents apply to each unit's specific configuration based on hardware revision, software version, and applicability rules
- **Calibration & Test Data**: Store factory acceptance test results, calibration certificates, and quality records with structured measurements
- **Field Service History**: Track the complete lifetime of events -- firmware updates, part replacements, service interventions, configuration changes, and RMA events
- **Forward Traceability**: Query which units used a specific part lot, are running a specific firmware version, or are affected by a safety note
- **Backward Traceability**: Query the exact current state of any unit, or reconstruct its state at any point in time
- **Customer-Facing Unit Lookup**: Provide end customers with a unified view of their unit's spare parts, documentation, software updates, and service history

### Technical Features

- **GraphQL API**: Modern, type-safe API using async-graphql with cross-service resolution
- **Temporal Queries**: Reconstruct unit state at any historical point in time
- **High Write Throughput**: Designed for production line ingestion where units are recorded in real time
- **No PII Storage**: Only opaque subject identifiers for operators, technicians, and customers -- identity resolved through Ory Kratos
- **Authentication & Authorisation**: Ory ecosystem integration with Zanzibar-style fine-grained permissions via Ory Keto
- **Comprehensive Audit Logging**: Tamper-evident logs of all mutations referencing subject IDs, never personal data
- **API Rate Limiting**: Powered by the `governor` crate with configurable global, per-user, and per-IP limits and burst allowance
- **OpenTelemetry Integration**: Distributed tracing, Prometheus metrics, and structured logging
- **Containerised Deployment**: Docker and Kubernetes ready with Helm charts

## Architecture

### Project Structure

```
genesis/
├── Cargo.toml                  # Workspace configuration
├── Dockerfile                  # Container build configuration
├── README.md                   # This file
├── k8s/                        # Kubernetes deployment manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   └── helm/
│       └── genesis/
│           ├── Chart.yaml
│           ├── values.yaml
│           └── templates/
├── core/                       # Domain models and business logic
│   ├── Cargo.toml
│   └── src/
│       ├── lib.rs
│       ├── errors.rs
│       ├── models/
│       │   ├── mod.rs
│       │   ├── unit.rs
│       │   ├── part_installation.rs
│       │   ├── software_installation.rs
│       │   ├── document_applicability.rs
│       │   ├── test_record.rs
│       │   ├── service_event.rs
│       │   └── media_attachment.rs
│       ├── traits.rs
│       ├── types.rs
│       └── traceability.rs
├── db/                         # Database layer and migrations
│   ├── Cargo.toml
│   ├── sqlx.toml
│   ├── migrations/
│   │   ├── 00000000000000_initial_setup/
│   │   ├── 00000000000001_create_units/
│   │   ├── 00000000000002_create_unit_parts/
│   │   ├── 00000000000003_create_unit_software/
│   │   ├── 00000000000004_create_unit_documents/
│   │   ├── 00000000000005_create_unit_tests/
│   │   ├── 00000000000006_create_unit_service_events/
│   │   ├── 00000000000007_create_unit_media/
│   │   └── 00000000000008_create_audit_logs/
│   └── src/
│       ├── lib.rs
│       ├── connection.rs
│       ├── migrations.rs
│       ├── models.rs
│       ├── repositories/
│       │   ├── mod.rs
│       │   ├── unit_repository.rs
│       │   ├── part_repository.rs
│       │   ├── software_repository.rs
│       │   ├── document_repository.rs
│       │   ├── test_repository.rs
│       │   ├── service_event_repository.rs
│       │   └── media_repository.rs
│       └── schema.rs
└── api/                        # GraphQL API and web server
    ├── Cargo.toml
    └── src/
        ├── main.rs
        ├── lib.rs
        ├── config.rs
        ├── graphql/
        │   ├── mod.rs
        │   ├── schema.rs
        │   ├── query/
        │   │   ├── mod.rs
        │   │   ├── unit_query.rs
        │   │   ├── traceability_query.rs
        │   │   └── lookup_query.rs
        │   └── mutation/
        │       ├── mod.rs
        │       ├── production_mutation.rs
        │       ├── service_mutation.rs
        │       └── test_mutation.rs
        ├── middleware/
        │   ├── mod.rs
        │   ├── auth.rs
        │   └── tracing.rs
        └── handlers/
            ├── mod.rs
            └── health.rs
```

### Technology Stack

| Concern | Choice | Rationale |
|---------|--------|-----------|
| **Language** | Rust 2024 Edition | Performance, safety, single-binary deployment |
| **Web Framework** | Axum with Tower middleware | Async, composable middleware, ergonomic |
| **GraphQL** | async-graphql | Strong typing, introspection, dataloader support |
| **Database** | PostgreSQL 18+ | Mature, JSONB support for measurements, temporal queries |
| **ORM** | sqlx (async) | Compile-time query checking, migration system |
| **Authentication** | Ory Oathkeeper (JWT) + Ory Kratos | Zero-trust API gateway, no PII in service |
| **Authorisation** | Ory Keto (Zanzibar) | Fine-grained relation-based access control |
| **Observability** | OpenTelemetry + Prometheus | Vendor-neutral tracing, metrics, structured logging |
| **Containerisation** | Docker + Helm | Kubernetes-native, reproducible deployments |

### System Context

```
                                 ┌──────────────────┐
                                 │  Ory Oathkeeper  │
                                 │  (API Gateway)   │
                                 └────────┬─────────┘
                                          │ Authenticated request
                                          │ (subject ID in JWT)
                                          v
┌──────────────┐  part details   ┌───────────────────┐  permission   ┌────────────-──┐
│   Sparta     │<────────────────│     Genesis       │────-─────────>│   Ory Keto    │
│ (spare parts)│                 │  (unit lifecycle) │               │ (permissions) │
└──────────────┘                 └───────────────────┘               └─────────────-─┘
                                    │            │
                 software details   │            │  doc details
                           ┌────────┘            └────────┐
                           v                              v
                  ┌──────────────┐               ┌──────────────┐
                  │   Artemis    │               │   Adeptus    │
                  │ (artifacts)  │               │   (docs)     │
                  └──────────────┘               └──────────────┘
                                          │
                                          v
                                 ┌──────────────────┐
                                 │    DAM + CDN     │
                                 │ (media assets)   │
                                 └──────────────────┘
```

## Core Concepts

### Unit Identity

Every produced unit is uniquely identified by its serial number. The serial number is the primary external identifier used by customers, field technicians, and production systems. Internally, Genesis assigns a UUID to each unit for referential integrity.

A unit record captures the immutable birth identity:

- **Serial number** -- globally unique, customer-facing identifier
- **Product model** -- the product type (e.g., PSU5K, AMR-200)
- **Hardware revision** -- the hardware revision at production (e.g., Rev A, Rev B, Rev C)
- **Production batch/lot** -- the production batch for traceability grouping
- **Production line** -- which line produced the unit
- **Production site** -- which factory or facility
- **Production date** -- timestamp of production completion
- **Operator ID** -- opaque identifier for the production operator (resolved via Ory Kratos)

### As-Built Configuration

The as-built configuration is the exact state of a unit at the moment it leaves the production line. This is a snapshot that never changes:

- The exact parts that were installed (referencing Sparta part IDs with specific revisions and lot numbers)
- The exact firmware and software that were flashed (referencing Artemis artifact IDs with versions)
- The factory acceptance test results and calibration data

This snapshot serves as the baseline for all subsequent service history.

### Current Configuration

The current configuration is the live state of a unit -- what parts are in it right now, what software is running, what documents apply. This is derived from the as-built configuration plus all subsequent service events (part replacements, firmware updates, configuration changes).

### Temporal State Reconstruction

Genesis supports querying the state of a unit at any historical point in time. By replaying the ordered sequence of events (production, part installations, part removals, software updates, etc.) up to a given date, the system can reconstruct:

- What parts were installed on date X?
- What software was running on date X?
- What was the most recent test result before date X?

This is essential for regulatory compliance, incident investigation, and warranty adjudication.

### Unit Status Lifecycle

A unit progresses through a defined set of statuses:

```
  Produced ──> Active ──> In Service ──> Decommissioned
                │              │
                │              └──> RMA ──> Refurbished ──> Active
                │
                └──> Recalled
```

| Status | Description |
|--------|-------------|
| `Produced` | Unit has been manufactured and passed factory acceptance |
| `Active` | Unit has been shipped and is available for deployment |
| `InService` | Unit is deployed and operational at a customer site |
| `RMA` | Unit has been returned for repair under RMA |
| `Refurbished` | Unit has been repaired/refurbished and is ready for redeployment |
| `Decommissioned` | Unit has reached end of life and is retired |
| `Recalled` | Unit has been recalled due to a safety or quality issue |

## Domain Model

### Entity Relationship Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                              Unit                                   │
│  serial_number, product_model, hardware_revision, production_batch, │
│  production_line, production_site, production_date, operator_id,    │
│  status                                                             │
└──────┬──────────┬───────────┬───────────┬──────────┬───────────┬────┘
       │          │           │           │          │           │
       v          v           v           v          v           v
  ┌─────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐
  │  Unit   │ │ Unit   │ │ Unit   │ │ Unit   │ │ Unit   │ │ Unit   │
  │  Parts  │ │Software│ │  Docs  │ │ Tests  │ │Service │ │ Media  │
  │         │ │        │ │        │ │        │ │ Events │ │        │
  └────┬────┘ └───┬────┘ └───┬────┘ └────────┘ └────────┘ └───┬────┘
       │          │           │                               │
       v          v           v                               v
    Sparta     Artemis     Adeptus                         DAM+CDN
  (external)  (external)  (external)                      (external)
```

### Core Entities

#### Unit

The central entity. Represents a single produced unit with its birth identity.

```rust
pub struct Unit {
    pub id: Uuid,
    pub serial_number: String,        // Globally unique, customer-facing
    pub product_model: String,        // e.g., "PSU5K", "AMR-200"
    pub hardware_revision: String,    // e.g., "Rev C"
    pub production_batch: String,     // Batch/lot identifier
    pub production_line: String,      // Production line identifier
    pub production_site: String,      // Factory/facility identifier
    pub production_date: DateTime,    // When production completed
    pub operator_ids: <String>,          // Opaque IDs, resolved via Ory Kratos
    pub status: UnitStatus,           // Current lifecycle status
    pub created_at: DateTime,
    pub updated_at: DateTime,
}
```

#### UnitPart

Tracks which spare parts are (or were) installed in a unit. Each record represents a single part installation. When a part is removed, the `removed_date` and `removal_reason` are populated.

```rust
pub struct UnitPart {
    pub id: Uuid,
    pub unit_id: Uuid,               // FK to units
    pub sparta_part_id: String,      // Reference to Sparta
    pub part_revision: String,       // Specific revision of the part
    pub lot_number: String,          // Manufacturing lot for traceability
    pub installed_date: DateTime,    // When this part was installed
    pub removed_date: Option<DateTime>,      // When removed (None = still installed)
    pub removal_reason: Option<String>,      // Why it was removed
    pub installed_by: String,        // Opaque operator/technician ID
}
```

#### UnitSoftware

Tracks which software/firmware versions are (or were) installed on a unit. Each record represents a single software installation. When software is replaced by a newer version, the `replaced_date` is populated.

```rust
pub struct UnitSoftware {
    pub id: Uuid,
    pub unit_id: Uuid,                   // FK to units
    pub artemis_artifact_id: String,     // Reference to Artemis
    pub version: String,                 // Semantic version string
    pub installed_date: DateTime,        // When this version was installed
    pub replaced_date: Option<DateTime>, // When replaced (None = currently running)
    pub installed_by: String,            // Opaque operator/technician ID
}
```

#### UnitDocument

Tracks which documents are applicable to a unit's specific configuration. Applicability is determined by rules based on hardware revision, software version, product model, and other criteria.

```rust
pub struct UnitDocument {
    pub id: Uuid,
    pub unit_id: Uuid,                   // FK to units
    pub adeptus_document_id: String,     // Reference to Adeptus
    pub applicability_rule: String,      // Rule expression (e.g., "hw_rev:C AND sw>=2.0")
    pub effective_date: DateTime,        // When this document became applicable
}
```

#### UnitTest

Stores factory acceptance test results, calibration certificates, and quality records. Measurements are stored as JSONB to accommodate varying test types.

```rust
pub struct UnitTest {
    pub id: Uuid,
    pub unit_id: Uuid,                   // FK to units
    pub test_type: String,               // e.g., "factory_acceptance", "calibration"
    pub test_date: DateTime,             // When the test was performed
    pub result: TestResult,              // Pass, Fail, ConditionalPass
    pub measurements: serde_json::Value, // JSONB: structured test measurements
    pub operator_id: String,             // Opaque tester ID
    pub certificate_ref: Option<String>, // External certificate reference
}
```

#### UnitServiceEvent

Records every field service event in the unit's lifetime. This is the primary append-only timeline for a unit.

```rust
pub struct UnitServiceEvent {
    pub id: Uuid,
    pub unit_id: Uuid,                       // FK to units
    pub event_type: ServiceEventType,        // FirmwareUpdate, PartReplacement, etc.
    pub description: String,                 // Human-readable description
    pub date: DateTime,                      // When the event occurred
    pub technician_id: String,               // Opaque technician ID
    pub related_part_id: Option<Uuid>,       // FK to unit_parts (if part-related)
    pub related_software_id: Option<Uuid>,   // FK to unit_software (if software-related)
    pub metadata: Option<serde_json::Value>, // Additional structured data
}
```

#### UnitMedia

Associates media assets (photos, diagrams, test result scans) with a unit. The actual binary content is stored in the DAM/CDN; Genesis stores only references.

```rust
pub struct UnitMedia {
    pub id: Uuid,
    pub unit_id: Uuid,              // FK to units
    pub dam_asset_id: String,       // Reference to DAM system
    pub media_type: MediaType,      // Photo, Diagram, Scan, Video
    pub description: String,        // What this media shows
    pub captured_date: DateTime,    // When the media was captured
}
```

### Enumerations

```rust
pub enum UnitStatus {
    Produced,
    Active,
    InService,
    RMA,
    Refurbished,
    Decommissioned,
    Recalled,
}

pub enum TestResult {
    Pass,
    Fail,
    ConditionalPass,
}

pub enum ServiceEventType {
    FirmwareUpdate,
    PartReplacement,
    ServiceIntervention,
    ConfigurationChange,
    RMAInitiated,
    RMACompleted,
    Recall,
    Decommission,
    StatusChange,
}

pub enum MediaType {
    Photo,
    Diagram,
    Scan,
    Video,
    Document,
}
```

## Database Schema

Genesis uses PostgreSQL with sqlx (async, compile-time checked queries) for the persistence layer. All tables use UUIDs as primary keys and include standard timestamp columns.

### Tables

#### `units`

The central table. One row per produced unit.

```sql
CREATE TABLE units (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    serial_number   VARCHAR(255) NOT NULL UNIQUE,
    product_model   VARCHAR(255) NOT NULL,
    hardware_revision VARCHAR(50) NOT NULL,
    production_batch VARCHAR(255) NOT NULL,
    production_line VARCHAR(255) NOT NULL,
    production_site VARCHAR(255) NOT NULL,
    production_date TIMESTAMPTZ NOT NULL,
    operator_id     VARCHAR(255) NOT NULL,
    status          VARCHAR(50) NOT NULL DEFAULT 'Produced',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_units_serial_number ON units (serial_number);
CREATE INDEX idx_units_product_model ON units (product_model);
CREATE INDEX idx_units_production_batch ON units (production_batch);
CREATE INDEX idx_units_production_date ON units (production_date);
CREATE INDEX idx_units_status ON units (status);
```

#### `unit_parts`

Tracks part installations and removals. A part that is currently installed has `removed_date IS NULL`.

```sql
CREATE TABLE unit_parts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    unit_id         UUID NOT NULL REFERENCES units(id) ON DELETE CASCADE,
    sparta_part_id  VARCHAR(255) NOT NULL,
    part_revision   VARCHAR(50) NOT NULL,
    lot_number      VARCHAR(255) NOT NULL,
    installed_date  TIMESTAMPTZ NOT NULL,
    removed_date    TIMESTAMPTZ,
    removal_reason  TEXT,
    installed_by    VARCHAR(255) NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_unit_parts_unit_id ON unit_parts (unit_id);
CREATE INDEX idx_unit_parts_sparta_part_id ON unit_parts (sparta_part_id);
CREATE INDEX idx_unit_parts_lot_number ON unit_parts (lot_number);
CREATE INDEX idx_unit_parts_currently_installed ON unit_parts (unit_id) WHERE removed_date IS NULL;
```

#### `unit_software`

Tracks software/firmware installations. Software that is currently running has `replaced_date IS NULL`.

```sql
CREATE TABLE unit_software (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    unit_id             UUID NOT NULL REFERENCES units(id) ON DELETE CASCADE,
    artemis_artifact_id VARCHAR(255) NOT NULL,
    version             VARCHAR(100) NOT NULL,
    installed_date      TIMESTAMPTZ NOT NULL,
    replaced_date       TIMESTAMPTZ,
    installed_by        VARCHAR(255) NOT NULL,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_unit_software_unit_id ON unit_software (unit_id);
CREATE INDEX idx_unit_software_artifact_id ON unit_software (artemis_artifact_id);
CREATE INDEX idx_unit_software_version ON unit_software (version);
CREATE INDEX idx_unit_software_currently_running ON unit_software (unit_id) WHERE replaced_date IS NULL;
```

#### `unit_documents`

Tracks document applicability to units.

```sql
CREATE TABLE unit_documents (
    id                   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    unit_id              UUID NOT NULL REFERENCES units(id) ON DELETE CASCADE,
    adeptus_document_id  VARCHAR(255) NOT NULL,
    applicability_rule   TEXT NOT NULL,
    effective_date       TIMESTAMPTZ NOT NULL,
    created_at           TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_unit_documents_unit_id ON unit_documents (unit_id);
CREATE INDEX idx_unit_documents_document_id ON unit_documents (adeptus_document_id);
```

#### `unit_tests`

Stores test results with JSONB measurements for flexible test data.

```sql
CREATE TABLE unit_tests (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    unit_id         UUID NOT NULL REFERENCES units(id) ON DELETE CASCADE,
    test_type       VARCHAR(100) NOT NULL,
    test_date       TIMESTAMPTZ NOT NULL,
    result          VARCHAR(50) NOT NULL,
    measurements    JSONB NOT NULL DEFAULT '{}',
    operator_id     VARCHAR(255) NOT NULL,
    certificate_ref VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_unit_tests_unit_id ON unit_tests (unit_id);
CREATE INDEX idx_unit_tests_test_type ON unit_tests (test_type);
CREATE INDEX idx_unit_tests_result ON unit_tests (result);
```

#### `unit_service_events`

The append-only timeline of all field service events for a unit.

```sql
CREATE TABLE unit_service_events (
    id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    unit_id             UUID NOT NULL REFERENCES units(id) ON DELETE CASCADE,
    event_type          VARCHAR(100) NOT NULL,
    description         TEXT NOT NULL,
    date                TIMESTAMPTZ NOT NULL,
    technician_id       VARCHAR(255) NOT NULL,
    related_part_id     UUID REFERENCES unit_parts(id),
    related_software_id UUID REFERENCES unit_software(id),
    metadata            JSONB,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_unit_service_events_unit_id ON unit_service_events (unit_id);
CREATE INDEX idx_unit_service_events_event_type ON unit_service_events (event_type);
CREATE INDEX idx_unit_service_events_date ON unit_service_events (date);
```

#### `unit_media`

Associates media assets stored in an external DAM with units.

```sql
CREATE TABLE unit_media (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    unit_id         UUID NOT NULL REFERENCES units(id) ON DELETE CASCADE,
    dam_asset_id    VARCHAR(255) NOT NULL,
    media_type      VARCHAR(50) NOT NULL,
    description     TEXT NOT NULL,
    captured_date   TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_unit_media_unit_id ON unit_media (unit_id);
CREATE INDEX idx_unit_media_dam_asset_id ON unit_media (dam_asset_id);
```

#### `audit_logs`

Standard platform audit log table. Records every mutation with the subject ID, action, and a JSONB diff of changes.

```sql
CREATE TABLE audit_logs (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    entity_type VARCHAR(100) NOT NULL,
    entity_id   UUID NOT NULL,
    action      VARCHAR(50) NOT NULL,
    user_id     VARCHAR(255) NOT NULL,
    changes     JSONB NOT NULL DEFAULT '{}',
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_audit_logs_entity ON audit_logs (entity_type, entity_id);
CREATE INDEX idx_audit_logs_user_id ON audit_logs (user_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs (created_at);
```

### Schema Design Principles

- **Append-oriented**: Service events and audit logs are append-only. Part installations and software installations are logically immutable -- removal is recorded by populating the `removed_date`/`replaced_date` column, not by deleting rows.
- **Temporal completeness**: Every record includes timestamps sufficient to reconstruct unit state at any historical point.
- **External references as strings**: References to Sparta, Artemis, Adeptus, and the DAM are stored as opaque string identifiers. Genesis never joins across service databases.
- **JSONB for variable structure**: Test measurements and service event metadata use JSONB columns to accommodate varying schemas without migration churn.
- **Partial indexes**: Indexes like `WHERE removed_date IS NULL` accelerate the common query pattern of "what is currently installed?"

## API Reference (GraphQL)

Genesis exposes a GraphQL API at `/graphql` with queries, mutations, and cross-service resolution fields.

### Types

```graphql
scalar DateTime
scalar UUID
scalar JSON

type Unit {
  id: UUID!
  serialNumber: String!
  productModel: String!
  hardwareRevision: String!
  productionBatch: String!
  productionLine: String!
  productionSite: String!
  productionDate: DateTime!
  operatorId: String!
  status: UnitStatus!
  createdAt: DateTime!
  updatedAt: DateTime!

  # Resolved relationships
  currentParts: [UnitPart!]!
  allParts: [UnitPart!]!
  currentSoftware: [UnitSoftware!]!
  allSoftware: [UnitSoftware!]!
  applicableDocuments: [UnitDocument!]!
  tests: [UnitTest!]!
  serviceHistory: [UnitServiceEvent!]!
  media: [UnitMedia!]!
}

enum UnitStatus {
  PRODUCED
  ACTIVE
  IN_SERVICE
  RMA
  REFURBISHED
  DECOMMISSIONED
  RECALLED
}

type UnitPart {
  id: UUID!
  unitId: UUID!
  spartaPartId: String!
  partRevision: String!
  lotNumber: String!
  installedDate: DateTime!
  removedDate: DateTime
  removalReason: String
  installedBy: String!
  isCurrentlyInstalled: Boolean!
}

type UnitSoftware {
  id: UUID!
  unitId: UUID!
  artemisArtifactId: String!
  version: String!
  installedDate: DateTime!
  replacedDate: DateTime
  installedBy: String!
  isCurrentlyRunning: Boolean!
}

type UnitDocument {
  id: UUID!
  unitId: UUID!
  adeptusDocumentId: String!
  applicabilityRule: String!
  effectiveDate: DateTime!
}

type UnitTest {
  id: UUID!
  unitId: UUID!
  testType: String!
  testDate: DateTime!
  result: TestResult!
  measurements: JSON!
  operatorId: String!
  certificateRef: String
}

enum TestResult {
  PASS
  FAIL
  CONDITIONAL_PASS
}

type UnitServiceEvent {
  id: UUID!
  unitId: UUID!
  eventType: ServiceEventType!
  description: String!
  date: DateTime!
  technicianId: String!
  relatedPartId: UUID
  relatedSoftwareId: UUID
  metadata: JSON
}

enum ServiceEventType {
  FIRMWARE_UPDATE
  PART_REPLACEMENT
  SERVICE_INTERVENTION
  CONFIGURATION_CHANGE
  RMA_INITIATED
  RMA_COMPLETED
  RECALL
  DECOMMISSION
  STATUS_CHANGE
}

type UnitMedia {
  id: UUID!
  unitId: UUID!
  damAssetId: String!
  mediaType: MediaType!
  description: String!
  capturedDate: DateTime!
}

enum MediaType {
  PHOTO
  DIAGRAM
  SCAN
  VIDEO
  DOCUMENT
}
```

### Queries

```graphql
type Query {
  # --- Unit Lookup ---

  # Get a unit by its serial number (primary lookup)
  unit(serialNumber: String!): Unit

  # Get a unit by internal ID
  unitById(id: UUID!): Unit

  # List units with filtering and pagination
  units(filter: UnitFilter, pagination: Pagination): UnitConnection!

  # --- Forward Traceability ---

  # Which units contain a specific Sparta part (by part ID and optional lot number)?
  unitsByPart(spartaPartId: String!, lotNumber: String): [Unit!]!

  # Which units are running a specific Artemis artifact version?
  unitsBySoftware(artemisArtifactId: String!, version: String): [Unit!]!

  # Which units are affected by a specific Adeptus document (e.g., safety note)?
  unitsByDocument(adeptusDocumentId: String!): [Unit!]!

  # Which units belong to a specific production batch?
  unitsByBatch(productionBatch: String!): [Unit!]!

  # Which units are of a specific product model with optional hardware revision filter?
  unitsByModel(productModel: String!, hardwareRevision: String): [Unit!]!

  # --- Backward Traceability ---

  # Get the exact state of a unit at a specific point in time
  unitStateAt(serialNumber: String!, date: DateTime!): UnitSnapshot!

  # --- Service History ---

  # Get the complete service history for a unit
  serviceHistory(
    serialNumber: String!
    eventType: ServiceEventType
    from: DateTime
    to: DateTime
    pagination: Pagination
  ): UnitServiceEventConnection!
}
```

### Mutations

```graphql
type Mutation {
  # --- Production (Birth) ---

  # Record a new unit production (birth record)
  recordProduction(input: RecordProductionInput!): Unit!

  # --- Bill of Materials ---

  # Record a part installation (at production or during service)
  recordPartInstallation(input: RecordPartInstallationInput!): UnitPart!

  # Record a part removal
  recordPartRemoval(input: RecordPartRemovalInput!): UnitPart!

  # --- Software ---

  # Record a software/firmware installation
  recordSoftwareInstallation(input: RecordSoftwareInstallationInput!): UnitSoftware!

  # --- Documentation ---

  # Associate a document with a unit
  addDocumentApplicability(input: AddDocumentApplicabilityInput!): UnitDocument!

  # Remove a document association
  removeDocumentApplicability(id: UUID!): Boolean!

  # --- Tests & Calibration ---

  # Record a test result
  recordTestResult(input: RecordTestResultInput!): UnitTest!

  # --- Service Events ---

  # Record a generic service event
  recordServiceEvent(input: RecordServiceEventInput!): UnitServiceEvent!

  # Record a firmware update (creates service event + software records)
  recordFirmwareUpdate(input: RecordFirmwareUpdateInput!): UnitServiceEvent!

  # Record a part replacement (creates service event + part records)
  recordPartReplacement(input: RecordPartReplacementInput!): UnitServiceEvent!

  # --- Media ---

  # Associate a media asset with a unit
  addMedia(input: AddMediaInput!): UnitMedia!

  # --- Lifecycle ---

  # Update unit status
  updateUnitStatus(serialNumber: String!, status: UnitStatus!): Unit!
}
```

### Input Types

```graphql
input RecordProductionInput {
  serialNumber: String!
  productModel: String!
  hardwareRevision: String!
  productionBatch: String!
  productionLine: String!
  productionSite: String!
  productionDate: DateTime!
  # Operator ID extracted from JWT, not provided by client
}

input RecordPartInstallationInput {
  serialNumber: String!
  spartaPartId: String!
  partRevision: String!
  lotNumber: String!
  installedDate: DateTime!
}

input RecordPartRemovalInput {
  unitPartId: UUID!
  removedDate: DateTime!
  removalReason: String!
}

input RecordSoftwareInstallationInput {
  serialNumber: String!
  artemisArtifactId: String!
  version: String!
  installedDate: DateTime!
}

input RecordFirmwareUpdateInput {
  serialNumber: String!
  artemisArtifactId: String!
  oldVersion: String!
  newVersion: String!
  date: DateTime!
  description: String
}

input RecordPartReplacementInput {
  serialNumber: String!
  oldPartId: UUID!
  newSpartaPartId: String!
  newPartRevision: String!
  newLotNumber: String!
  reason: String!
  date: DateTime!
}

input RecordTestResultInput {
  serialNumber: String!
  testType: String!
  testDate: DateTime!
  result: TestResult!
  measurements: JSON!
  certificateRef: String
}

input RecordServiceEventInput {
  serialNumber: String!
  eventType: ServiceEventType!
  description: String!
  date: DateTime!
  relatedPartId: UUID
  relatedSoftwareId: UUID
  metadata: JSON
}

input AddDocumentApplicabilityInput {
  serialNumber: String!
  adeptusDocumentId: String!
  applicabilityRule: String!
  effectiveDate: DateTime!
}

input AddMediaInput {
  serialNumber: String!
  damAssetId: String!
  mediaType: MediaType!
  description: String!
  capturedDate: DateTime!
}

input UnitFilter {
  productModel: String
  hardwareRevision: String
  status: UnitStatus
  productionSite: String
  productionDateFrom: DateTime
  productionDateTo: DateTime
  searchQuery: String
}

input Pagination {
  first: Int
  after: String
  last: Int
  before: String
}
```

### Snapshot Type (Temporal Queries)

```graphql
# Represents the reconstructed state of a unit at a specific point in time
type UnitSnapshot {
  unit: Unit!
  asOfDate: DateTime!
  installedParts: [UnitPart!]!
  runningSoftware: [UnitSoftware!]!
  applicableDocuments: [UnitDocument!]!
  latestTestResults: [UnitTest!]!
  status: UnitStatus!
}
```

### Example Queries

**Look up a unit by serial number with its current state:**

```graphql
query UnitLookup {
  unit(serialNumber: "PSU5K-20250847") {
    serialNumber
    productModel
    hardwareRevision
    productionDate
    status
    currentParts {
      spartaPartId
      partRevision
      lotNumber
      installedDate
    }
    currentSoftware {
      artemisArtifactId
      version
      installedDate
    }
    applicableDocuments {
      adeptusDocumentId
      applicabilityRule
    }
    serviceHistory {
      eventType
      description
      date
    }
  }
}
```

**Forward traceability -- find all units with a specific part lot:**

```graphql
query AffectedUnits {
  unitsByPart(spartaPartId: "SP-FAN-5000", lotNumber: "LOT-2025-ABC") {
    serialNumber
    productModel
    status
    currentParts {
      spartaPartId
      lotNumber
      installedDate
    }
  }
}
```

**Forward traceability -- find all units running old firmware:**

```graphql
query OldFirmwareUnits {
  unitsBySoftware(artemisArtifactId: "fw-psu5k", version: "2.0.0") {
    serialNumber
    productModel
    currentSoftware {
      version
      installedDate
    }
  }
}
```

**Backward traceability -- reconstruct unit state at a past date:**

```graphql
query HistoricalState {
  unitStateAt(serialNumber: "PSU5K-20250847", date: "2025-06-01T00:00:00Z") {
    asOfDate
    status
    installedParts {
      spartaPartId
      partRevision
    }
    runningSoftware {
      artemisArtifactId
      version
    }
  }
}
```

**Record a new unit production:**

```graphql
mutation RecordBirth {
  recordProduction(input: {
    serialNumber: "PSU5K-20250848"
    productModel: "PSU5K"
    hardwareRevision: "Rev C"
    productionBatch: "BATCH-2025-Q3-014"
    productionLine: "LINE-A3"
    productionSite: "FACTORY-EU-01"
    productionDate: "2025-09-15T14:30:00Z"
  }) {
    id
    serialNumber
    status
  }
}
```

**Record a firmware update in the field:**

```graphql
mutation UpdateFirmware {
  recordFirmwareUpdate(input: {
    serialNumber: "PSU5K-20250847"
    artemisArtifactId: "fw-psu5k"
    oldVersion: "2.1.0"
    newVersion: "2.2.0"
    date: "2025-10-01T09:15:00Z"
    description: "Scheduled firmware update to v2.2.0"
  }) {
    id
    eventType
    description
    date
  }
}
```

### REST Endpoints

In addition to the GraphQL API, Genesis exposes REST endpoints for operational concerns:

- `GET /health` -- Health check with component status (database, Keto connectivity)
- `GET /ready` -- Kubernetes readiness probe
- `GET /live` -- Kubernetes liveness probe
- `GET /metrics` -- Prometheus metrics endpoint

## Cross-Service Integration

Genesis is the hub that connects the platform services. It stores only references and timestamps; the actual content lives in the respective services and is resolved at query time.

### How Genesis References Other Services

| Question | Genesis stores | Resolved via |
|----------|---------------|-------------|
| What parts are in this unit? | Sparta part IDs, revisions, lot numbers | **Sparta**: full part details, compatibility matrices, replacement chains |
| What software is installed? | Artemis artifact IDs, versions, install dates | **Artemis**: download links, changelogs, update availability |
| What documentation applies? | Adeptus document IDs, applicability rules | **Adeptus**: rendered manuals, safety notes, service bulletins |
| What media is associated? | DAM asset IDs, media types | **DAM + CDN**: photos, diagrams, test result scans |

### Resolution Pattern

Genesis does not make runtime calls to sibling services. Instead, the frontend (Dioxus) fans out queries to multiple backends in parallel:

```
┌──────────────┐
│   Frontend   │
│   (Dioxus)   │
└──┬───┬───┬───┘
   │   │   │
   │   │   └──── GET unit profile ──────────> Genesis
   │   │                                        │
   │   │         (response includes part IDs,   │
   │   │          artifact IDs, document IDs)   │
   │   │                                        v
   │   └──────── GET part details ──────────> Sparta
   │             (for each sparta_part_id)
   │
   └──────────── GET artifact details ──────> Artemis
                 (for each artemis_artifact_id)
                 GET document details ──────> Adeptus
                 (for each adeptus_document_id)
```

This pattern keeps services decoupled. Genesis never depends on the availability of Sparta, Artemis, or Adeptus at runtime. If a sibling service is temporarily unavailable, the frontend can degrade gracefully -- showing the unit profile without enriched part details, for example.

### Integration Points

#### With Sparta (Spare Parts)

- Genesis stores `sparta_part_id` and `part_revision` in `unit_parts`
- The frontend queries Sparta with these IDs to display:
  - Full part name and description
  - Part images and documentation
  - Compatible replacement parts
  - Part lifecycle status (Available, End of Life, Discontinued)
- For customer-facing lookup, the frontend queries Sparta's compatibility matrix filtered by the unit's hardware revision

#### With Artemis (Software Artifacts)

- Genesis stores `artemis_artifact_id` and `version` in `unit_software`
- The frontend queries Artemis with these IDs to display:
  - Artifact name and description
  - Changelog for the installed version
  - Available updates (newer versions of the same artifact)
  - Download links (pre-signed URLs)
- The frontend can compare the installed version against the latest available version to show "Update available" prompts

#### With Adeptus (Documentation)

- Genesis stores `adeptus_document_id` and `applicability_rule` in `unit_documents`
- The frontend queries Adeptus with these IDs to display:
  - Document title, type, and revision
  - Rendered Markdoc content
  - PDF download links
- Applicability rules enable filtering: a safety note that applies only to Rev A and Rev B hardware will not appear for a Rev C unit

#### With DAM + CDN (Media)

- Genesis stores `dam_asset_id` in `unit_media`
- The frontend resolves these to CDN URLs for display
- Restricted media (e.g., internal test result scans) requires signed URLs generated by the service after permission verification

## Traceability

Traceability is the core purpose of Genesis. It operates in two directions.

### Forward Traceability

Forward traceability answers the question: "Given a component, which units are affected?"

**Use cases:**

| Scenario | Query |
|----------|-------|
| Part recall | Which units used part lot ABC? |
| Firmware vulnerability | Which units are running firmware < v2.2.0? |
| Safety note distribution | Which units are affected by safety note SN-2025-004? |
| Quality investigation | Which units were produced on line X during date range Y? |
| Batch recall | Which units belong to production batch BATCH-2025-Q2-007? |

**How it works:**

Forward traceability queries scan the `unit_parts`, `unit_software`, `unit_documents`, and `units` tables with appropriate filters. Partial indexes on `currently installed` parts and `currently running` software make these queries efficient even at scale.

Example: A capacitor lot is found to be defective. The quality team queries Genesis:

```
unitsByPart(spartaPartId: "SP-CAP-100UF", lotNumber: "LOT-2025-DEFECT")
```

Genesis returns every unit that currently contains (or ever contained) that specific capacitor lot, along with their serial numbers, production dates, and current status. The quality team can then initiate targeted recalls or service interventions.

### Backward Traceability

Backward traceability answers the question: "Given a unit, what exactly is in it?"

**Use cases:**

| Scenario | Query |
|----------|-------|
| Customer support | What is the current configuration of unit PSU5K-20250847? |
| Warranty claim | What was the state of this unit when the failure occurred? |
| Incident investigation | What parts and software were in this unit on date X? |
| Regulatory audit | Provide the complete production and service history for this unit |
| Field service preparation | What parts and tools does a technician need for this unit? |

**How it works:**

For current state, Genesis queries `unit_parts WHERE removed_date IS NULL` and `unit_software WHERE replaced_date IS NULL`.

For historical state reconstruction, Genesis replays the ordered event timeline up to the requested date:

1. Start with the as-built configuration (production record + initial parts and software)
2. Apply all part installations and removals up to the target date
3. Apply all software installations and replacements up to the target date
4. Return the reconstructed snapshot

This event-sourcing-like approach ensures that no information is ever lost. Even if a part was installed and removed multiple times, every installation is recorded with full context.

## Customer Experience

Genesis powers the customer-facing unit lookup, giving end customers a unified view of their unit.

### Customer Lookup Flow

```
Customer enters serial number: PSU5K-20250847
                    │
                    v
         ┌─────────────────────┐
         │  Genesis: unit(     │
         │    serialNumber:    │
         │    "PSU5K-20250847" │
         │  )                  │
         └─────────┬───────────┘
                   │
    ┌──────────────┼──────────────────┐
    │              │                  │
    v              v                  v
┌────────┐   ┌─────────┐      ┌───────────┐
│ Sparta │   │ Artemis │      │  Adeptus  │
│        │   │         │      │           │
│ Parts  │   │ Updates │      │   Docs    │
│ compat.│   │ avail.  │      │  applic.  │
│ w/ Rev │   │ for     │      │  to this  │
│ C      │   │ v2.1.0  │      │  config   │
└────────┘   └─────────┘      └───────────┘
```

### Customer Unit Profile

When a customer looks up their unit, they see a comprehensive profile assembled from Genesis data and enriched by sibling services:

```
Unit PSU5K-20250847
├── Hardware revision: Rev C
├── Production date: 2025-03-15
├── Status: In Service
│
├── Current Firmware: v2.1.0 (installed 2025-06-20)
│   └── Update available: v2.2.0 → [Download] (via Artemis)
│
├── Compatible Spare Parts → [Browse] (via Sparta, filtered by Rev C)
│   ├── SP-FAN-5000-R2 — Cooling Fan Assembly
│   ├── SP-PSU-FUSE-10A — Main Fuse 10A
│   └── ... (full catalogue filtered by hardware revision)
│
├── Applicable Documentation:
│   ├── Installation Manual v3.2 (via Adeptus)
│   ├── Safety Note SN-2025-004 (via Adeptus)
│   └── Service Bulletin SB-2025-011 (via Adeptus)
│
└── Service History:
    ├── 2025-08-01: Fan assembly replaced (SP-FAN-5000-R2)
    │   └── Reason: Preventive maintenance
    ├── 2025-06-20: Firmware updated v2.0.0 → v2.1.0
    └── 2025-03-15: Factory acceptance test — PASS
        └── Certificate: FAT-PSU5K-20250847-001
```

### Access Scoping

Customers see only their own units. The permission model ensures this:

- A customer can view only units explicitly granted to them via Ory Keto
- The customer view is a subset of the full unit profile -- no internal operator IDs, no raw test measurements, no internal metadata
- The service history shows customer-relevant events (firmware updates, part replacements) but omits internal engineering notes

## Authentication & Permissions

Genesis follows the platform-wide authentication and authorisation architecture using the Ory ecosystem.

### Authentication Flow

1. Client authenticates via Ory Kratos (login) and obtains an OAuth2 token from Ory Hydra
2. Requests pass through Ory Oathkeeper, which validates the JWT and extracts the subject identifier
3. Genesis receives the authenticated request with a verified subject ID in the request context
4. The operator/technician/customer ID in JWT is used as the `operator_id`, `technician_id`, or viewer identity

### No PII Storage

Genesis stores only opaque subject identifiers:

- `operator_id` in unit records and test records
- `technician_id` in service events
- `installed_by` in part and software installation records
- `user_id` in audit logs

These are opaque strings (e.g., UUIDs) that map to real identities in Ory Kratos. Genesis never stores names, email addresses, or any personally identifiable information.

### Permission Model (Ory Keto)

Access control is expressed as Zanzibar-style relation tuples. Genesis queries Keto for every resource access decision.

#### Relation Tuples

```
# Customer views their own unit
unit:PSU5K-20250847#view@user:customer456

# Production line operators can record production data for any unit
unit:*#record_production@group:production-line#member

# Field service technicians can record service events for any unit
unit:*#record_service@group:field-service#member

# Engineering team has full administrative access
unit:*#admin@group:engineering#member

# Quality team can view all units and record test results
unit:*#view@group:quality#member
unit:*#record_test@group:quality#member
```

#### Permission Matrix

| Action | Customer | Production Operator | Field Technician | Quality Engineer | Engineering Admin |
|--------|----------|-------------------|-----------------|-----------------|-------------------|
| View own unit | Yes | -- | -- | -- | -- |
| View any unit | -- | Own line | -- | Yes | Yes |
| Record production | -- | Yes | -- | -- | Yes |
| Record service event | -- | -- | Yes | -- | Yes |
| Record test result | -- | Yes | -- | Yes | Yes |
| Record part installation | -- | Yes | Yes | -- | Yes |
| Record software installation | -- | Yes | Yes | -- | Yes |
| Update unit status | -- | -- | -- | -- | Yes |
| View audit logs | -- | -- | -- | -- | Yes |

#### Authorisation Flow

```
┌──────────────┐     ┌───────────────┐     ┌──────────────┐
│   Request    │────>│    Genesis    │────>│   Ory Keto   │
│ (subject ID  │     │ (extract      │     │ (check:      │
│  from JWT)   │     │  resource +   │     │  unit:SN#    │
│              │     │  action)      │     │  action@     │
│              │<────│               │<────│  subject)    │
│ 200 or 403   │     │ allow/deny    │     │ true/false   │
└──────────────┘     └───────────────┘     └──────────────┘
```

### Audit Logging

Every mutation in Genesis produces an audit log entry:

- **Entity type**: Which table was affected (e.g., `unit`, `unit_part`, `unit_service_event`)
- **Entity ID**: The UUID of the affected record
- **Action**: What was done (e.g., `create`, `update`, `remove`)
- **User ID**: The opaque subject ID from the JWT
- **Changes**: A JSONB diff showing the before/after state

Audit logs are append-only and immutable. They are never deleted or modified.

## Configuration

Genesis is configured through TOML files and environment variables. Environment variables use the prefix `GENESIS__` with double underscores for nested values.

### Configuration Files

- `config/default.toml` -- Default configuration
- `config/local.toml` -- Local overrides (gitignored)
- `.env` -- Environment variables for development

### Server Configuration

```toml
[server]
host = "0.0.0.0"
port = 3003
workers = 4
request_timeout = 30
cors_enabled = true
cors_origins = ["*"]
```

### Database Configuration

```toml
[database]
url = "postgres://genesis:password@localhost:5432/genesis"
max_connections = 20
min_connections = 5
auto_migrate = true
```

### Authentication Configuration

```toml
[auth.ory]
keto_read_url = "http://keto:4466"
keto_write_url = "http://keto:4467"
oathkeeper_url = "http://oathkeeper:4456"
kratos_url = "http://kratos:4433"
```

### Observability Configuration

```toml
[observability.logging]
level = "info"
format = "json"

[observability.tracing]
enabled = true

[observability.tracing.otlp]
endpoint = "http://localhost:4317"

[observability.metrics]
enabled = true
endpoint = "/metrics"
```

### Environment Variable Overrides

Any configuration value can be overridden via environment variables:

```bash
export GENESIS__SERVER__PORT=3003
export GENESIS__DATABASE__URL="postgres://genesis:password@db:5432/genesis"
export GENESIS__AUTH__ORY__KETO_READ_URL="http://keto:4466"
export GENESIS__OBSERVABILITY__LOGGING__LEVEL="debug"
```

## Platform Integration

Genesis is one of four backend services in the enterprise software platform. See the [platform README](/var/home/tbk/Projects/ent-sw/README.md) for full context.

### Service Ports (Development)

| Service | Port | Purpose |
|---------|------|---------|
| Adeptus | 3000 | Technical documentation |
| Sparta  | 3001 | Spare parts |
| Artemis | 3002 | Software artifacts |
| Genesis | 3003 | Unit lifecycle & traceability |

### Shared Infrastructure

| Component | Technology | Purpose |
|-----------|-----------|---------|
| Identity | Ory Kratos | Login, registration, session management |
| OAuth2 | Ory Hydra | Token issuance, consent flows |
| Permissions | Ory Keto | Zanzibar-style relation tuples |
| API Gateway | Ory Oathkeeper | JWT validation, request authentication |
| Tracing | OpenTelemetry | Distributed tracing across services |
| Metrics | Prometheus | Health, latency, request rates |
| Logging | tracing + tracing-subscriber | JSON structured logs with trace correlation |
| Media | DAM + CDN | Binary asset storage and distribution |

### Frontend Integration

The Dioxus-based frontend integrates with Genesis to provide:

- **Unit lookup page**: Customer or technician enters a serial number, sees the full unit profile
- **Traceability dashboards**: Forward and backward traceability queries for engineering and quality teams
- **Production recording**: Forms for production operators to record new units and test results
- **Service recording**: Forms for field technicians to record service events, part replacements, and firmware updates
- **Cross-service navigation**: From a unit's part list, link directly to Sparta part details; from installed software, link to Artemis artifact page; from applicable documents, link to Adeptus document viewer

## Deployment

### Development (Local)

```bash
# Prerequisites
# - Rust 1.75+
# - PostgreSQL 15+
# - Docker (for Ory stack)

# 1. Clone and set up
cd genesis
cp .env.example .env
# Edit .env with your configuration

# 2. Start PostgreSQL
docker run --name genesis-postgres \
  -e POSTGRES_DB=genesis \
  -e POSTGRES_USER=genesis \
  -e POSTGRES_PASSWORD=password \
  -p 5432:5432 -d postgres:15

# 3. Run database migrations
cargo run --bin genesis-api -- migrate

# 4. Start the development server
cargo run --bin genesis-api
# API available at http://localhost:3003/graphql

# 5. (Optional) Start the Ory stack
docker compose -f docker-compose.ory.yaml up -d
```

### Docker

```dockerfile
FROM rust:1.75 AS builder
WORKDIR /app
COPY . .
RUN cargo build --release --bin genesis-api

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y ca-certificates && rm -rf /var/lib/apt/lists/*
COPY --from=builder /app/target/release/genesis-api /usr/local/bin/
EXPOSE 3003
CMD ["genesis-api"]
```

```bash
# Build
docker build -t genesis:latest .

# Run
docker run -p 3003:3003 \
  -e GENESIS__DATABASE__URL="postgres://genesis:password@host.docker.internal:5432/genesis" \
  genesis:latest
```

### Kubernetes

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: genesis
  namespace: genesis
spec:
  replicas: 3
  selector:
    matchLabels:
      app: genesis
  template:
    metadata:
      labels:
        app: genesis
    spec:
      containers:
      - name: genesis
        image: genesis:latest
        ports:
        - containerPort: 3003
        env:
        - name: GENESIS__DATABASE__URL
          valueFrom:
            secretKeyRef:
              name: genesis-secrets
              key: database-url
        - name: GENESIS__AUTH__ORY__KETO_READ_URL
          value: "http://keto.ory.svc.cluster.local:4466"
        livenessProbe:
          httpGet:
            path: /live
            port: 3003
          initialDelaySeconds: 5
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 3003
          initialDelaySeconds: 5
          periodSeconds: 10
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
```

### Scaling Considerations

Genesis has a distinctive write pattern compared to the other platform services:

- **Production ingestion**: High write throughput when units come off the production line. Many units may be recorded in rapid succession.
- **Service events**: Moderate write throughput from field service operations.
- **Customer lookups**: Read-heavy, potentially high volume.
- **Traceability queries**: Read-heavy, potentially scanning large datasets.

Scaling guidance:

| Scale | Pods | PostgreSQL | Notes |
|-------|------|-----------|-------|
| Small (<100 units/day) | 1 | Single instance | Development, pilot |
| Medium (100-1K units/day) | 2-3 | Primary + replica | Small manufacturing |
| Large (1K-10K units/day) | 5-10 | HA cluster | Enterprise manufacturing |
| XL (10K+ units/day) | 10-50 | HA cluster + read replicas | High-volume production |

For read-heavy traceability queries at scale, consider read replicas with the query load directed to replicas while writes go to the primary.

## Development

### Prerequisites

- Rust 1.92+ (2024 edition)
- PostgreSQL 18+
- Docker (optional, for containerised development)

### Building

```bash
# Build all workspace crates
cargo build

# Build optimised release
cargo build --release

# Build the API binary only
cargo build --bin genesis-api
```

### Running Tests

```bash
# Run all tests
cargo test

# Run tests for a specific crate
cargo test -p genesis-core
cargo test -p genesis-db
cargo test -p genesis-api

# Run integration tests
cargo test --test integration

# Run with coverage
cargo tarpaulin --out html
```

### Database Migrations

```bash
# Install sqlx CLI
cargo install sqlx-cli --features postgres

# Create a new migration
sqlx migrate add create_new_table

# Run pending migrations
cargo run --bin genesis-api -- migrate

# Revert last migration
cargo run --bin genesis-api -- migrate-down

# Check migration status
sqlx migrate info
```

### Code Quality

```bash
# Format code
cargo fmt

# Run linter
cargo clippy -- -D warnings

# Security audit
cargo audit

# Check for unused dependencies
cargo machete
```

### Running with Logging

```bash
# Debug logging
RUST_LOG=debug cargo run --bin genesis-api

# Trace logging for a specific crate
RUST_LOG=genesis_api=trace,genesis_db=debug cargo run --bin genesis-api
```

### GraphQL Playground

When running in development mode, the GraphQL playground is available at `http://localhost:3003/graphql`. The playground provides:

- Interactive query editor with auto-completion
- Schema documentation browser
- Query history

## Monitoring and Observability

### Health Checks

- `GET /health` -- Comprehensive health check including database connectivity and Keto reachability
- `GET /ready` -- Kubernetes readiness probe (returns 200 when the service can accept traffic)
- `GET /live` -- Kubernetes liveness probe (returns 200 when the process is alive)

### Metrics

Genesis exposes Prometheus metrics at `GET /metrics`:

- HTTP request duration and count (by method, path, status)
- Database connection pool statistics (active, idle, waiting)
- GraphQL operation duration (by operation name)
- Business metrics:
  - Units produced (counter, by product model)
  - Service events recorded (counter, by event type)
  - Traceability queries executed (counter, by direction)
  - Customer lookups (counter)

### Structured Logging

All logs are JSON-formatted in production with trace correlation:

```json
{
  "timestamp": "2025-09-15T14:30:00.123Z",
  "level": "INFO",
  "target": "genesis_api::graphql::mutation",
  "message": "Production recorded",
  "serial_number": "PSU5K-20250848",
  "product_model": "PSU5K",
  "trace_id": "abc123def456",
  "span_id": "789ghi"
}
```

### Distributed Tracing

OpenTelemetry tracing is integrated throughout the application:

- Automatic HTTP request spans
- Database query spans
- Ory Keto permission check spans
- GraphQL resolver spans
- Custom business logic spans

Trace context propagates across service boundaries when the frontend fans out requests to Genesis, Sparta, Artemis, and Adeptus, enabling end-to-end request tracing through the full platform.

## License

This project is licensed under the MIT License -- see the LICENSE file for details.
