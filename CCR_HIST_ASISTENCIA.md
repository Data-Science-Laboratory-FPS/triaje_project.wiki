**Table source**: Centros de Coordinación en Red

**Table purpose**: it stores the historical records of the assistance provided during demands managed in the Centros en Red system. This table ensures full traceability of operational and clinical actions taken during emergency responses, even after the source data has changed or been archived.

**Links to**: 

* CCR_HIST_EDATOSCASO (DEMANDAPK), CCR_HIST_DEMANDA (DEMANDAPK), CCR_HIST_ASISTENCIA (DEMANDAPK).

## Brief Summary
The table CCR_HIST_ASISTENCIA documents the historical assistance actions related to medical demands. It includes clinical evaluations, interventions, resources used, professionals involved, and location data. This information is essential for clinical auditing, service quality assessment, and legal traceability of all assistance performed under CCR protocols.

## Table Columns 

| Column Name | Data Type | Description | Distribution |
|--------------|--------------|--------------|--------------|
| AFECTADO_ID_PK | Integer | Primary key of affected person | Unique identifier for the historical assistance record. Ensures the traceability of individual assistance actions tied to a specific demand.|
| FK_SDEMA_PK_DEMANDA | Integer | Foreign key to demand |Foreign key referencing the demand (CCR_HIST_DEMANDA) associated with this assistance record. Establishes the relationship between the case and the affected person.|
| AFEC_ID_SANITARIO_REG | String | Regional health identifier | Represents the regional healthcare system's ID assigned to the affected individual. Used for identification across health databases.|
| AFEC_ID_PERSONAL | Date | Personal identifier of the affected | Personal identifier that uniquely represents the individual within the CCR or integrated health system. |