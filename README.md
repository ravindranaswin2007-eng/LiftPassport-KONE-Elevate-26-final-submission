# LiftPassport — KONE Elevate’26

**AI-Powered Component Lifecycle & Circular Modernization Platform**

> **Retire the machine. Not necessarily the component.**

LiftPassport gives elevator components a living digital passport and supports evidence-backed decisions to **reuse, modernize, replace, or identify second-life opportunities**.

## Problem

End-of-life decisions are often made at the machine level even when individual components retain useful life and economic value. Technician observations, sensor evidence, maintenance history, and component compatibility information can also be fragmented, making reuse difficult to discover.

## Solution

### 1. Component Passport
- Identity and installation data
- Faults and repairs
- Inspection evidence
- Current component health
- Traceable lifecycle record

### 2. Explainable Decision Engine
Technician evidence + simulated IoT + historical logs → health/risk/RUL scoring → recommended action.

The prototype is deterministic, transparent, and reviewable.

### 3. Second-Life Matching
Candidate components are ranked using type, model, electrical, mechanical, protocol, and remaining-useful-life compatibility. Matching is decision support only; qualified engineers validate compatibility, refurbishment, safety, certification, and installation.

## Demo

For Elevator #104, the prototype demonstrates:
- 3 components for reuse
- 1 targeted modernization
- 2 high-risk replacements
- 1 second-life match

## Technology

- React
- TypeScript
- Vite
- Tailwind CSS
- Recharts
- Local TypeScript/JSON demo datasets
- Modular API-first architecture

## MVP Guardrails

This hackathon prototype intentionally has:
- No authentication
- No backend
- No real IoT integration
- No autonomous safety decision
- Simulated data only

## Architecture

Technician evidence → Simulated IoT → Maintenance history → Explainable AI score → Circular action → Second-life matching → Engineering validation

## Future Scope

**MVP → Pilot → Network → Industry**

Future integrations include real telemetry, CMMS/EAM history, technician mobile workflows, cross-fleet passport exchange, refurbishment hubs, certified compatibility rules, Digital Product Passport interoperability, and auditable carbon/material accounting.

## Submission

LiftPassport was developed for **KONE Elevate’26 — Circular Economy Problem Statement 14**.

## Disclaimer

Financial, downtime, and carbon figures shown in the prototype are demo estimates and not project-specific guarantees. LiftPassport is a decision-support prototype; engineering validation remains mandatory.
