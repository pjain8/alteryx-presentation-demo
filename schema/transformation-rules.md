# Transformation rules (Problem 1)

_Agreed Dec 6, 2026._

Five cleanup steps that turn the client's raw file into the format our claim-checking system reads. In the demo, each one is a step in an Alteryx workflow a person can open and read (Visible, Understandable), and the workflow reruns on every new monthly file (Repeatable). Column names come from `column-dictionary.md`.

## 1. Make the file readable

- **Drop broken rows.** A hidden line break inside the patient's last name split some rows into two half-rows. Rows whose received date isn't a real date are dropped, and the count is logged for each file. _(Auditable)_
- **Rename** every column to its clean name, and convert dates and amounts from text to real types.

## 2. Remove duplicates

Some rows arrive twice, identical in every column, often because the same claim shows up in two monthly files. Keep one copy and log how many were removed per file _(Auditable)_. A claim ending in `01` or `02` is a correction of the original (`00`), not a duplicate, so it stays. Duplicates would double count both what the plan paid and what we'd save.

## 3. Claim type and status

- **Claim type** from the form code and DRG: `PROF` → professional. `FCLTY` with a DRG → inpatient. `FCLTY` without a DRG → outpatient.
- **Claim status** from the denied indicator: `Y` → DENIED, `N` → PAID.

## 4. Place of service

If blank, `N/A` or `Unk`, fill it based on claim type: `11` (office) for professional, `21` for inpatient, `22` for outpatient. A single digit gets a leading zero (`1` → `01`).

## 5. Doctor specialty from the national provider registry

Download the full public NPPES file (every US provider's NPI and specialty taxonomy code) and build a lookup of NPI → primary taxonomy. LEFT JOIN it on Rendering_Provider_NPI. A LEFT JOIN keeps claims with no match, leaving the specialty blank, instead of dropping them. The full file beats looking up one NPI at a time when there are many distinct NPIs.

## Rule for every step

Never overwrite **Line_Paid_Amount**. Problem 2 compares what we would have paid with what the plan actually paid. If an adjusted paid amount is ever needed, it goes in a new column next to the original.

## Messiness to plant in the fake data

Broken rows from a line break in the last name, exact duplicates, blank procedure codes and rendering NPIs, blank or `Unk` place of service, and dates and amounts stored as text.
