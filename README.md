#  Animal Shelter Database

A relational database system for managing animal shelter operations, including adoptions, veterinary care, staff, events, and donations.

---

## Tech Stack

- **DBMS:** Oracle Database 19c
- **Language:** PL/SQL
- **OS:** Windows 11

---

## Database Schema

### Core Tables
| Table | Description |
|---|---|
| `ADAPOST` | Shelters with capacity tracking |
| `ANIMAL` | Animals with species, breed, and adoption status |
| `CLIENT` | People interested in adoption |
| `PERSONAL` | Staff (supertype for `MEDIC` and `VOLUNTAR`) |
| `ADOPTIE` | Adoption records |
| `PROGRAMARE` | Client appointments at shelters |

### Medical & Aesthetic Care
| Table | Description |
|---|---|
| `INGRIJIRE_MEDICALA` | Medical care records (supertype) |
| `VACCINARE` | Vaccination details (ISA from medical care) |
| `TRATAMENT` | Treatment details (ISA from medical care) |
| `TIP_INGRIJIRE_ESTETICA` | Grooming/aesthetic care types |
| `PRIMESTE` | Ternary relation: animal × staff × aesthetic care |

### Events & Sponsorship
| Table | Description |
|---|---|
| `EVENIMENT` | Charity and adoption events |
| `SPONSOR` | Sponsors (physical or legal persons) |
| `DONATIE` | Donations linked to events and shelters |
| `EVENIMENT_VOLUNTAR` | Volunteers assigned to events |
| `SPONSOR_EVENIMENT` | Sponsors participating in events |

---

## Key Features

- **ISA (inheritance):** `PERSONAL` → `MEDIC` / `VOLUNTAR`; `INGRIJIRE_MEDICALA` → `VACCINARE` / `TRATAMENT`
- **Ternary relation:** `PRIMESTE` links animals, staff, and aesthetic care
- **Capacity enforcement:** Trigger prevents exceeding shelter capacity on insert
- **Adoption integrity:** Trigger auto-updates animal status on adoption insert/delete

---

## Stored Programs

| Type | Name | Purpose |
|---|---|---|
| Procedure | `analiza_medicala_adapost` | Medical report per shelter using all 3 collection types |
| Procedure | `raport_activitate_medicala` | Staff medical activity report with salary updates; uses 2 cursor types |
| Function | `analiza_eveniment` | Event performance scoring with exception handling |
| Procedure | `raport_ingrijiri_adoptie` | Full care report for adopted animals in a date range |
| Package | `pachet_flux_adoptie` | End-to-end adoption workflow simulation |

---

## Triggers

| Trigger | Type | Table | Behavior |
|---|---|---|---|
| `trig_animal` | LMD – Statement | `ANIMAL` | Capacity check on insert; logs counts |
| `trg_adoptie` | LMD – Row | `ADOPTIE` | Validates and syncs animal status |
| `trig_ddl` | DDL | Schema | Audits DDL; blocks operations on sensitive tables |

---

## Business Rules

- A shelter's `capacitate_adapost` cannot be exceeded
- Only `'Neadoptat'` animals can be adopted
- Doctors (`MEDIC`) have salary and work quota; volunteers (`VOLUNTAR`) have hours and experience level
- Sponsors can donate to multiple events; donations are always linked to a shelter
- Adoption date cannot be set in the future

---

## Setup

```sql
-- Run in order:
-- 1. Create sequences
-- 2. Create tables (with constraints)
-- 3. Insert data
-- 4. Compile stored programs and triggers
```

> All data used is **fictional** and created solely for demonstration purposes.
