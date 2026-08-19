# LiftPassport — Deep Research

## Executive Summary

LiftPassport can be positioned as an **AI-assisted circular decision layer for elevator modernization**.

The strongest positioning is not that AI independently decides whether an elevator component is safe. Instead, LiftPassport creates a traceable digital passport for each component, combines lifecycle evidence with condition and health indicators, and produces an explainable recommendation for the component's next-best lifecycle pathway: **reuse, modernization, second-life, or replacement**. Qualified engineering validation remains the final gate.

The existing LiftPassport concept already follows this human-in-the-loop model: the system identifies candidates while engineers validate compatibility, refurbishment, safety, certification, and installation.

---

## 1. Industry Problem

An elevator is not one indivisible asset. It is a collection of components with different ages, failure histories, remaining useful life, compatibility requirements, economic value, and environmental impact.

Therefore:

> **Machine end-of-life does not necessarily mean component end-of-life.**

Traditional lifecycle thinking often becomes:

`Elevator → Maintenance → Aging → Modernization / Replacement`

LiftPassport changes this into:

`Elevator → Component assessment → Evidence-backed lifecycle decision`

The opportunity is to move from whole-machine replacement toward component-level circular decisions.

---

## 2. Why This Aligns With KONE

KONE's sustainability strategy already emphasizes lifecycle extension, modernization, component reuse, and circularity.

KONE describes elevators as assets with lifetimes exceeding 25 years and its circular-economy approach aims to keep valuable resources in use for as long as possible.

KONE also identifies modernization as a circularity opportunity. Its sustainability materials describe partial modernization as a way to extend product lifecycles through component reuse and reduce waste and embodied carbon compared with full replacement in specific assessments.

This means LiftPassport should not be pitched as inventing circular modernization. A stronger pitch is:

> **KONE is already pursuing circular modernization. LiftPassport provides a digital intelligence layer to operationalize it at component level.**

---

## 3. Component Passport

The Component Passport should become the persistent digital identity of an elevator component.

### Core information

- Manufacturer
- Model
- Serial number
- Component type
- Elevator association
- Building/location
- Installation date
- Inspection history
- Fault history
- Repair history
- Sensor observations
- Technician observations
- Current health
- Estimated remaining useful life
- Compatibility information
- Certification/documentation
- Circularity potential

### Suggested lifecycle graph

```text
Component
   │
   ├── Identity
   ├── Installation
   ├── Maintenance
   ├── Condition
   ├── Lifecycle / RUL
   ├── Compatibility
   └── Circular Value
```

The passport should not be static. Every maintenance event, inspection, repair, modernization, reuse decision, or second-life deployment should update it.

---

## 4. Digital Product Passport Opportunity

The Digital Product Passport direction is strategically relevant to LiftPassport. The European Commission describes Digital Product Passports as digital containers for product, component, and material information that can support sustainability, circularity, and compliance.

This creates a long-term path:

`Digital Product Passport → Elevator → Component → Lifecycle`

LiftPassport can therefore evolve from a hackathon dashboard into an elevator-specific digital product/component passport layer.

The important future requirement is interoperability: identifiers, APIs, data exchange protocols, access control, and standardized information structures will matter if LiftPassport is integrated into a wider industrial ecosystem.

---

## 5. Decision Engine

The production-grade decision engine should be divided into four major layers.

### Layer 1 — Condition Assessment

Inputs can include:

- Sensor condition
- Inspection condition
- Fault history
- Maintenance history
- Component age
- Degradation trends

A conceptual health score could be:

`Health = 30% sensor condition + 25% inspection + 20% fault history + 15% maintenance + 10% age/lifecycle`

The exact weights must be calibrated using real engineering and historical data; these weights are a conceptual prototype, not a validated engineering standard.

### Layer 2 — Risk Assessment

Health alone is insufficient.

A component can have good condition but high consequence of failure.

Conceptually:

`Risk = Probability of Failure × Consequence of Failure`

Safety-critical systems require conservative thresholds and engineering validation.

### Layer 3 — Remaining Useful Life

RUL estimation can consider:

- Age
- Operating cycles
- Maintenance history
- Degradation rate
- Sensor trends
- Historical failure data
- Component family

Instead of presenting false precision such as “7.4 years remaining,” a production system should ideally communicate a range and confidence, for example:

`Estimated RUL: 5–8 years | Confidence: Medium`

### Layer 4 — Circular Decision

The final recommendation can combine:

- Health
- Risk
- RUL
- Compatibility
- Modernization cost
- Environmental impact
- Component availability

into a lifecycle recommendation.

---

## 6. Decision Outcomes

The current four primary outcomes are:

1. **REUSE**
2. **MODERNIZE**
3. **REPLACE**
4. **SECOND-LIFE**

Internally, the decision tree can be more detailed:

```text
Component
   ↓
Safety assessment
   ├── Unsafe → Replace / recover materials
   └── Safe
        ↓
Condition assessment
   ├── Healthy → Reuse candidate
   └── Degraded → Refurbishment candidate
        ↓
Compatibility assessment
   ├── Compatible → Reuse / Second-life
   └── Incompatible → Modernize / Replace / Recycle
```

The system should recommend pathways, not independently authorize safety-critical installation.

---

## 7. Second-Life Matching

Second-life matching can become one of LiftPassport's strongest differentiators.

Example:

`Elevator A → Component C087 → modernization`

C087 may no longer be appropriate for Elevator A but could potentially be useful elsewhere in a fleet, subject to engineering validation.

### Matching variables

- Component type
- Model
- Mechanical compatibility
- Electrical compatibility
- Software/protocol compatibility
- Rated capacity
- Operating environment
- Age
- RUL
- Maintenance history
- Certification
- Availability
- Refurbishment cost
- Transport cost
- Carbon impact

A compatibility score can rank candidates, but it should remain decision support rather than an installation authorization mechanism.

---

## 8. Explainability

Explainability is essential for this use case.

A recommendation should answer **why**.

Example:

```text
RECOMMENDATION: REPLACE
Confidence: 91%

WHY?
• High fault recurrence
• Increasing temperature trend
• Obsolescence risk
• Low remaining useful life
• Replacement component available

EVIDENCE
• 12 inspections
• 7 historical faults
• 3 temperature anomalies
• 2 major repairs

ENGINEERING GATE
Final decision requires qualified engineer validation.
```

The system should expose evidence and rules instead of presenting an unexplained AI output.

---

## 9. AI vs Rules

A production architecture should not make AI responsible for everything.

### Good AI use cases

- Anomaly detection
- Sensor trend analysis
- Fault classification
- Technician-note interpretation
- Document extraction
- RUL prediction
- Similarity matching

### Better handled as deterministic rules / constraints

- Safety thresholds
- Compatibility requirements
- Certification requirements
- Mandatory replacement conditions
- Engineering approval gates

The strongest architecture is:

> **AI flexibility + engineering determinism**

A good product description is therefore:

> **Explainable decision engine combining deterministic engineering rules, lifecycle data, and predictive analytics.**

---

## 10. Relationship With Predictive Maintenance

LiftPassport should complement predictive maintenance rather than compete with it.

The broader pipeline is:

```text
IoT / Sensors
      ↓
Condition Monitoring
      ↓
Predictive Maintenance
      ↓
Component Health
      ↓
RUL
      ↓
Modernization Decision
      ↓
Circularity Decision
```

LiftPassport can act as the decision layer above existing predictive-maintenance, CMMS, EAM, and asset data systems.

---

## 11. Enterprise Architecture

A mature architecture could look like:

```text
                 LIFTPASSPORT
                       │
             COMPONENT PASSPORT
                       │
       ┌───────────────┼────────────────┐
       │               │                │
    IoT Data      Maintenance Data   Technician Data
       │               │                │
       └───────────────┼────────────────┘
                       ↓
               CONDITION ENGINE
                       ↓
                  RISK ENGINE
                       ↓
                    RUL ENGINE
                       ↓
              COMPATIBILITY ENGINE
                       ↓
             CIRCULAR DECISION ENGINE
                       │
       ┌─────────┬─────┼──────┬─────────┐
       ↓         ↓     ↓      ↓
     REUSE   MODERNIZE REPLACE SECOND-LIFE
                       │
                       ↓
              ENGINEERING VALIDATION
                       │
                       ↓
                 APPROVED ACTION
                       │
                       ↓
             UPDATED COMPONENT PASSPORT
```

---

## 12. Circularity Score

A useful future feature is a **Component Circularity Score (0–100)**.

Possible conceptual dimensions:

- Condition — 20
- Remaining life — 15
- Repairability — 10
- Compatibility — 15
- Reuse potential — 15
- Material value — 10
- Data confidence — 5
- Carbon benefit — 10

Total = 100.

Example:

`82/100 → High circular potential → Reuse / second-life candidate`

`51/100 → Moderate → Refurbishment / modernization`

`18/100 → Low → Replacement / material recovery`

These weights are conceptual and require validation before production use.

---

## 13. Environmental Impact

LiftPassport should measure avoided impact rather than only claiming “CO₂ saved.”

Conceptually:

`Avoided embodied carbon = Full replacement footprint − Actual modernization footprint`

Potential additional metrics:

- Material avoided
- Steel avoided
- Component mass retained
- Landfill avoided
- Transport avoided
- Operational energy impact

The environmental calculation should clearly label assumptions, data sources, and confidence.

---

## 14. Competitive Positioning

LiftPassport's competition is broader than a single software product.

| Existing approach | Strength | Potential gap addressed by LiftPassport |
|---|---|---|
| CMMS | Maintenance records | Circular end-of-life optimization |
| EAM | Asset lifecycle | Component-level circular decisions |
| IoT platforms | Real-time condition | Lifecycle pathway selection |
| Predictive maintenance | Failure prediction | Second-life matching |
| Digital Product Passport | Traceability | Elevator-specific decision intelligence |
| Manual assessment | Engineering expertise | Scalable evidence organization |
| LiftPassport | Lifecycle + condition + circular decision | Requires enterprise data/integration |

The positioning should be:

> **LiftPassport is the evidence-backed circular decision layer for elevator components.**

---

## 15. Business Value

### Customer value

- Avoid unnecessary full replacement
- Potentially lower modernization cost
- Potentially shorter downtime
- Longer asset life
- Lower embodied environmental impact

### KONE value

- Better modernization planning
- More efficient technician workflows
- Improved component visibility
- More refurbishment opportunities
- Lifecycle intelligence
- Sustainability reporting support
- Customer transparency

### Ecosystem value

A mature system could connect:

`KONE → Technicians → Buildings → Refurbishment partners → Inventory → Certified second-life ecosystem`

---

## 16. Key Risks and Challenges

### Data availability

Production deployment requires real maintenance, inspection, component, sensor, and failure data. The current MVP can use simulated/local data, but real deployment requires enterprise integration.

### Safety

The critical architecture is:

`AI recommendation → Engineering validation → Certification/compliance → Installation`

### Compatibility

Same-model similarity does not automatically imply safe compatibility. The system must consider mechanical, electrical, software, firmware, protocol, rated load, environment, and certification constraints.

### Data quality

A passport is only as valuable as its data. Production systems should include a **Data Confidence Score** based on the reliability and verification level of component identity, inspection records, sensors, maintenance history, and documentation.

---

## 17. Long-Term Moat

The most valuable asset is not the dashboard. It is the lifecycle dataset created over time.

The flywheel is:

```text
Component
   ↓
Passport
   ↓
Maintenance
   ↓
Condition data
   ↓
Decision
   ↓
Action
   ↓
New lifecycle
   ↓
Passport updated
   ↓
More data
   ↓
Better future decisions
```

The more components that pass through the platform, the more lifecycle intelligence can be accumulated.

---

## 18. Future Vision

### Today

A component digital record and explainable decision prototype.

### Tomorrow

An enterprise component intelligence layer integrated with IoT, CMMS/EAM, technician workflows, and inventory.

### Long term

An interoperable elevator component passport and circular marketplace/network.

Potential evolution:

`Digital Product Passport → Elevator Passport → Component Passport → Circular Component Network`

---

## 19. Recommended Positioning

### Product name

**LiftPassport**

### Category

**AI-assisted Circular Modernization Decision Engine**

### One-line pitch

> **LiftPassport turns every elevator component into a traceable digital asset and identifies its safest next-best life — reuse, modernization, second-life, or replacement.**

### Stronger strategic framing

> **KONE is already pursuing circular modernization. LiftPassport makes component-level circular decision-making traceable, explainable, and scalable.**

### Core principle

> **Retire the machine. Not necessarily the component.**

---

## 20. Research Sources

1. KONE — Climate and modernization strategy: https://www.kone.com/global/en/sustainability/climate.html
2. KONE — Circular economy: https://origin-www.kone.com/en/sustainability/environment/circular-economy/
3. KONE — Sustainability Supplement 2025: https://www.kone.com/en/Images/KONE%20Sustainability%20Supplement%202025_tcm17-141647.pdf
4. European Commission — Digital Product Passport: https://single-market-economy.ec.europa.eu/single-market/digital-product-passport_en
5. European Commission — Digital Product Passport Registry: https://single-market-economy.ec.europa.eu/news/digital-product-passport-registry-now-live-2026-07-20_en
6. ScienceDirect — 2026 elevator life-cycle / circularity research: https://www.sciencedirect.com/science/article/pii/S2212827126005731
7. ScienceDirect — 2026 circular-economy business-model research for elevators: https://www.sciencedirect.com/science/article/pii/S221282712600572X

---

## 21. Important Research Note

The KONE, European Commission, and published research references above provide external context for the strategic direction. Proposed scoring weights, architecture details, and product mechanisms in this document are **LiftPassport design proposals**, not validated KONE engineering standards or regulatory requirements. Any production deployment would require validation against applicable elevator safety standards, engineering procedures, certification requirements, and real operational data.
