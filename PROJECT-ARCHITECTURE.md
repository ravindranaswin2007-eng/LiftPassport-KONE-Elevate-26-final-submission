# LiftPassport — Project Architecture

## 1. Architecture Overview

LiftPassport is designed as a **component-level circular lifecycle intelligence platform for elevator modernization**.

The architecture connects elevator/component data, maintenance history, condition monitoring, lifecycle prediction, compatibility analysis, circular decision-making, and engineering validation.

```text
                         LIFTPASSPORT
                              │
                 ┌────────────┴────────────┐
                 │                         │
          COMPONENT PASSPORT          FLEET VIEW
                 │                         │
                 └────────────┬────────────┘
                              ↓
                    DATA INGESTION LAYER
                              │
        ┌─────────────────────┼─────────────────────┐
        ↓                     ↓                     ↓
   IoT / Sensors       Maintenance / CMMS      Technician Data
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              ↓
                     LIFECYCLE DATA STORE
                              ↓
              ┌───────────────┼────────────────┐
              ↓               ↓                ↓
       CONDITION ENGINE    RISK ENGINE      RUL ENGINE
              │               │                │
              └───────────────┼────────────────┘
                              ↓
                   COMPATIBILITY ENGINE
                              ↓
                 CIRCULAR DECISION ENGINE
                              │
          ┌───────────┬───────┼────────┬───────────┐
          ↓           ↓       ↓        ↓           ↓
       RETAIN     MODERNIZE REFURBISH SECOND-LIFE REPLACE
          │           │       │        │           │
          └───────────┴───────┼────────┴───────────┘
                              ↓
                    CIRCULAR VALUE ENGINE
                              ↓
             ┌────────────────┼────────────────┐
             ↓                ↓                ↓
        Cost Impact      Carbon Impact     Lifecycle Value
                              ↓
                  ENGINEERING VALIDATION
                              ↓
                       APPROVED ACTION
                              ↓
                  PASSPORT / DATA UPDATE
                              │
                              └──────→ Lifecycle loop
```

---

## 2. Design Principles

### Principle 1 — Component-first

The elevator is the parent asset; individual components are the units of lifecycle intelligence.

```text
Building
   ↓
Elevator
   ↓
Component
   ↓
Lifecycle record
```

### Principle 2 — Evidence before recommendation

Every recommendation should be traceable to data, rules, or engineering evidence.

### Principle 3 — AI assists; engineering validates

AI can identify patterns and generate recommendations, but safety-critical decisions require qualified engineering validation and applicable certification.

### Principle 4 — Lifecycle, not one-time assessment

The passport is continuously updated after maintenance, inspection, repair, modernization, reuse, or replacement.

### Principle 5 — Circular value is measurable

A decision should be evaluated not only by technical condition but also by economic and environmental value.

---

# 3. Layered Architecture

## Layer 1 — User Experience

Primary interfaces:

- Fleet Dashboard
- Elevator Detail
- Component Passport
- Decision Engine
- Second-Life Matching
- Circularity Dashboard
- Engineering Review

### Example user journey

```text
Fleet Dashboard
      ↓
Select Elevator
      ↓
Select Component
      ↓
View Passport
      ↓
Run Decision Engine
      ↓
Review Evidence
      ↓
Engineering Validation
      ↓
Approved Action
```

---

## Layer 2 — Application / API Layer

The application layer coordinates the system.

Suggested services:

```text
API Gateway
   │
   ├── Authentication / Authorization
   ├── Fleet Service
   ├── Elevator Service
   ├── Component Passport Service
   ├── Maintenance Service
   ├── Decision Service
   ├── Compatibility Service
   ├── Second-Life Matching Service
   ├── Circularity / Impact Service
   └── Engineering Review Service
```

For the hackathon MVP, these can be implemented as a single application rather than separate microservices.

---

# 4. Data Ingestion Layer

LiftPassport can eventually consume data from multiple sources.

```text
                    DATA SOURCES
                         │
       ┌─────────────────┼─────────────────┐
       ↓                 ↓                 ↓
     IoT             Maintenance       Technician
   Sensors              / CMMS           Reports
       │                 │                 │
       └─────────────────┼─────────────────┘
                         ↓
                  Data Normalization
                         ↓
                  Validation / Quality
                         ↓
                 Lifecycle Data Store
```

### Data sources

#### IoT / sensor data

Potential examples:

- Temperature
- Vibration
- Motor current
- Door cycles
- Travel cycles
- Noise
- Power consumption

#### Maintenance data

- Service dates
- Fault codes
- Repairs
- Replaced components
- Inspection outcomes
- Technician notes

#### Asset data

- Manufacturer
- Model
- Serial number
- Installation date
- Building
- Rated capacity
- Operating environment

---

# 5. Component Passport Architecture

Each component receives a persistent digital identity.

```text
                 COMPONENT PASSPORT
                         │
      ┌──────────────────┼──────────────────┐
      ↓                  ↓                  ↓
   Identity           Lifecycle          Condition
      │                  │                  │
 Model / Serial       Install date       Health
 Type / Manufacturer  Maintenance        Faults
 Elevator / Building  Repairs            Sensor trends
      │                  │                  │
      └──────────────────┼──────────────────┘
                         ↓
                  Compatibility
                         │
             Mechanical / Electrical
             Software / Certification
                         ↓
                    Circularity
                         │
          Reuse / Refurbish / Recovery
                         ↓
                   Decision History
```

### Example conceptual object

```json
{
  "component_id": "C087",
  "elevator_id": "E1024",
  "type": "Controller",
  "manufacturer": "Example",
  "installation_date": "2019-06-10",
  "health_score": 84,
  "risk_level": "LOW",
  "rul_range_years": "6-8",
  "compatibility_score": 92,
  "circularity_score": 82,
  "recommended_action": "RETAIN",
  "confidence": "MEDIUM"
}
```

This is a prototype data structure, not an engineering standard.

---

# 6. Condition Intelligence Engine

The Condition Engine transforms raw observations into a normalized component-health view.

```text
Sensor data
     +
Inspection data
     +
Fault history
     +
Maintenance history
     +
Age
     ↓
Condition Engine
     ↓
Health Score
```

Possible outputs:

- Health score
- Condition state
- Anomaly indicators
- Degradation trend
- Data confidence

The exact scoring weights must be validated with real engineering data before production deployment.

---

# 7. Risk Engine

Condition and risk should not be treated as identical.

```text
Probability of failure
          ×
Consequence of failure
          ↓
        Risk
```

The Risk Engine can classify components as:

- LOW
- MEDIUM
- HIGH
- CRITICAL

Safety-critical thresholds must come from qualified engineering requirements, not arbitrary AI-generated values.

---

# 8. Remaining Useful Life Engine

The RUL Engine estimates how long a component may remain useful under defined assumptions.

Potential inputs:

- Component age
- Operating cycles
- Historical degradation
- Maintenance history
- Fault history
- Sensor trends
- Component family

Preferred output:

```text
Estimated RUL: 6–8 years
Confidence: Medium
```

Avoid false precision such as a single unsupported number.

---

# 9. Compatibility Engine

Compatibility is essential for second-life and reuse decisions.

```text
Candidate Component
        ↓
Mechanical compatibility
        ↓
Electrical compatibility
        ↓
Software / protocol compatibility
        ↓
Capacity / environment
        ↓
Certification requirements
        ↓
Compatibility Score
```

A high similarity score must never be treated as automatic approval for installation.

---

# 10. Circular Decision Engine

This is the core LiftPassport intelligence layer.

```text
                  COMPONENT
                      ↓
              Safety / Risk Gate
                      ↓
               Condition / RUL
                      ↓
                Compatibility
                      ↓
              Circular Potential
                      ↓
               Economic Value
                      ↓
              Environmental Value
                      ↓
              NEXT-BEST ACTION
```

### Primary outcomes

| Outcome | Meaning |
|---|---|
| RETAIN | Keep current component in service |
| MODERNIZE | Upgrade the component/system |
| REFURBISH | Remove, repair/refurbish, and potentially redeploy |
| SECOND-LIFE | Identify another suitable application |
| REPLACE | Replace due to lifecycle/risk/compatibility constraints |
| RECOVER | Recover valuable materials/components |

---

# 11. Explainability Layer

Every recommendation should contain a clear rationale.

Example:

```text
RECOMMENDATION: MODERNIZE
Confidence: 88%

WHY?
✓ Current component is serviceable
✓ Degradation trend is increasing
✓ Remaining useful life is moderate
✓ Newer compatible upgrade exists
✓ Full replacement is unnecessary under current assumptions

EVIDENCE
• 14 maintenance events
• 5 historical faults
• 2 degradation anomalies
• 7 years in service

ENGINEERING GATE
Final action requires qualified engineering validation.
```

This is important for user trust, auditability, and safety.

---

# 12. Circular Value Engine

The Circular Value Engine translates technical decisions into business and sustainability metrics.

### Economic layer

Potential calculations:

```text
Potential avoided replacement cost
−
Refurbishment / modernization cost
−
Transport / deployment cost
=
Potential economic value
```

### Environmental layer

Conceptually:

```text
Full replacement footprint
−
Actual modernization / refurbishment footprint
=
Potential avoided embodied impact
```

Environmental outputs must be based on disclosed assumptions and verified lifecycle data.

### Lifecycle layer

Potential metrics:

- Additional useful life
- Material retained
- Component recovery rate
- Reuse rate
- Modernization rate
- Replacement avoided

---

# 13. Second-Life Matching Architecture

A future fleet-level service can match removed components with compatible demand.

```text
Removed Component
       ↓
Component Passport
       ↓
Eligibility Filter
       ↓
Compatibility Engine
       ↓
Fleet Search
       ↓
Candidate Ranking
       ↓
Engineering Review
       ↓
Approved Reuse / Refurbishment
```

Candidate ranking can consider:

- Technical compatibility
- RUL
- Condition
- Certification
- Location
- Refurbishment cost
- Transport cost
- Environmental impact

---

# 14. Fleet-Level Architecture

LiftPassport should eventually operate across many elevators.

```text
                    FLEET
                      │
       ┌──────────────┼──────────────┐
       ↓              ↓              ↓
   Building A     Building B     Building C
       │              │              │
    Elevators      Elevators      Elevators
       │              │              │
   Components      Components      Components
       └──────────────┼──────────────┘
                      ↓
             Component Intelligence
                      ↓
              Circular Opportunities
                      ↓
                Fleet Optimization
```

This is where second-life matching and component inventory become substantially more valuable.

---

# 15. Proposed Technical Stack

## Hackathon MVP

A deliberately simple architecture is preferable.

```text
Frontend
   ↓
React / Next.js
   ↓
API / Application Layer
   ↓
Node.js / Python
   ↓
PostgreSQL / Supabase
```

Optional:

```text
AI / Analytics
   ↓
Python services
   ↓
Decision + anomaly models
```

The MVP can use simulated component data rather than requiring live KONE infrastructure.

## Production direction

```text
Web / Mobile
      ↓
API Gateway
      ↓
Application Services
      ↓
Event / Integration Layer
      ↓
Data Platform
 ┌────┼─────────┐
 ↓    ↓         ↓
SQL  Time-series Data Lake
      │
      ↓
Analytics / ML
      ↓
Decision Intelligence
```

Potential enterprise integrations include CMMS, EAM, IoT platforms, inventory systems, document systems, and enterprise identity/access control.

---

# 16. Database Architecture

Suggested core entities:

```text
Building
   │
   └── Elevator
          │
          └── Component
                 │
       ┌─────────┼──────────┐
       ↓         ↓          ↓
Maintenance   Faults    Inspections
       │         │          │
       └─────────┼──────────┘
                 ↓
             Sensor Data
                 ↓
             Assessment
                 ↓
          Decision History
                 ↓
          Lifecycle Actions
```

Suggested tables/entities:

- buildings
- elevators
- components
- component_installations
- maintenance_events
- fault_events
- inspection_records
- sensor_observations
- component_assessments
- rul_predictions
- compatibility_records
- decisions
- lifecycle_actions
- second_life_matches
- engineering_reviews
- impact_assessments

---

# 17. Security and Governance

Production architecture should include:

- Role-based access control
- Technician permissions
- Engineer approval permissions
- Audit logs
- Data provenance
- Encryption in transit and at rest
- API authentication
- Model/version tracking
- Decision traceability
- Retention policies

Safety-critical recommendations should be auditable from output back to the underlying evidence and rules.

---

# 18. AI Architecture

AI should be used selectively.

### Appropriate AI tasks

```text
Technician notes
       ↓
NLP / extraction
       ↓
Structured observations
```

```text
Sensor history
       ↓
Anomaly detection
       ↓
Potential degradation signal
```

```text
Historical lifecycle data
       ↓
RUL / failure models
       ↓
Prediction + confidence
```

```text
Component database
       ↓
Similarity / matching model
       ↓
Second-life candidates
```

### Deterministic controls

Use explicit rules for:

- Safety constraints
- Certification requirements
- Compatibility hard constraints
- Mandatory replacement conditions
- Engineering approval

The target architecture is:

> **AI flexibility + deterministic engineering constraints + human validation.**

---

# 19. End-to-End Decision Flow

```text
1. Component identified
          ↓
2. Passport created / retrieved
          ↓
3. Data collected
          ↓
4. Data quality checked
          ↓
5. Condition assessed
          ↓
6. Risk calculated
          ↓
7. RUL estimated
          ↓
8. Compatibility evaluated
          ↓
9. Circular options generated
          ↓
10. Economic/environmental value estimated
          ↓
11. Explainable recommendation generated
          ↓
12. Engineer reviews
          ↓
13. Action approved
          ↓
14. Lifecycle action executed
          ↓
15. Passport updated
```

This creates a closed-loop lifecycle system.

---

# 20. MVP vs Future Architecture

## Hackathon MVP

```text
Dashboard
   ↓
Component Passport
   ↓
Slider / input data
   ↓
Rule-based Decision Engine
   ↓
REUSE / MODERNIZE / REPLACE
   ↓
Explainable Result
```

Focus on:

- One screen
- Fast input
- Clear recommendation
- Evidence visualization
- Circular impact
- Professional UX

## Phase 2

Add:

- Database
- Multiple elevators
- Maintenance history
- User accounts
- Component inventory
- RUL model
- Compatibility matching

## Phase 3

Add:

- IoT integration
- Predictive analytics
- Fleet optimization
- Second-life matching
- Enterprise integrations
- Digital Product Passport interoperability

## Phase 4

Long-term vision:

```text
Component Passport Network
          ↓
Fleet Intelligence
          ↓
Certified Refurbishment Network
          ↓
Second-Life Marketplace
          ↓
Circular Elevator Ecosystem
```

---

# 21. Architecture in One Diagram

```text
                         LIFTPASSPORT
                              │
        ┌─────────────────────┴─────────────────────┐
        │                                           │
   USER EXPERIENCE                              FLEET VIEW
        │                                           │
        └─────────────────────┬─────────────────────┘
                              ↓
                       API / APP LAYER
                              ↓
                    DATA INGESTION LAYER
                              │
          ┌───────────────────┼───────────────────┐
          ↓                   ↓                   ↓
        IoT                CMMS/EAM          Technician
      Sensors               History             Data
          └───────────────────┼───────────────────┘
                              ↓
                     LIFECYCLE DATA STORE
                              ↓
         ┌────────────────────┼────────────────────┐
         ↓                    ↓                    ↓
     CONDITION              RISK                  RUL
      ENGINE                ENGINE               ENGINE
         └────────────────────┼────────────────────┘
                              ↓
                    COMPATIBILITY ENGINE
                              ↓
                  CIRCULAR DECISION ENGINE
                              ↓
       ┌──────────┬───────────┼───────────┬──────────┐
       ↓          ↓           ↓           ↓          ↓
     RETAIN    MODERNIZE   REFURBISH  SECOND-LIFE REPLACE
       └──────────┴───────────┼───────────┴──────────┘
                              ↓
                   CIRCULAR VALUE ENGINE
                              ↓
              ECONOMIC + ENVIRONMENTAL VALUE
                              ↓
                    EXPLAINABILITY LAYER
                              ↓
                   ENGINEERING VALIDATION
                              ↓
                       APPROVED ACTION
                              ↓
                    COMPONENT PASSPORT
                              ↓
                       LIFECYCLE LOOP
```

---

# 22. Final Architecture Principle

LiftPassport should be understood as a **closed-loop component lifecycle intelligence system**:

> **Observe → Understand → Predict → Decide → Validate → Act → Learn.**

The key architectural differentiator is that the system does not stop at predictive maintenance. It connects condition intelligence to the **next-best circular lifecycle action** and records the outcome back into the component's passport.

This creates the foundation for a future system in which elevator components are treated as **traceable lifecycle assets rather than disposable replacement units**.
