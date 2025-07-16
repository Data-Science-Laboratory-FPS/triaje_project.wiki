**Table source**: Centros de Coordinación en Red

**Table purpose**: it stores the historical records of clinical and administrative data associated with demands managed in the Centros en Red system.

**Links to**: 

* CCR_HIST_LLAMADAS (DEMANDAPK), CCR_HIST_DEMANDA (DEMANDAPK), CCR_HIST_ASISTENCIA (DEMANDAPK).

## Brief Summary
The table CCR_HIST_EDATOSCASO stores the historical records of clinical and administrative data associated with demands managed in the Centros en Red system. Its purpose is to keep a detailed and traceable record of case information, even after operational data has changed or been purged.

## Table Columns 

| Column Name | Data Type | Description | Distribution |
|--------------|--------------|--------------|--------------|
| CONTACTOPK | Integer | Primary key of the demand | Primary key of the historical call record. Uniquely identifies each call stored in the historical call log. Ensures referential integrity for audits or traceability.|