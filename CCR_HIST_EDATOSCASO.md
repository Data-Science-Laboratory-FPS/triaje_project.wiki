**Table source**: Centros de Coordinación en Red

**Table purpose**: it stores the historical records of clinical and administrative data associated with demands managed in the Centros en Red system.

**Links to**: 

* CCR_HIST_LLAMADAS (DEMANDAPK), CCR_HIST_DEMANDA (DEMANDAPK), CCR_HIST_ASISTENCIA (DEMANDAPK).

## Brief Summary
The table CCR_HIST_EDATOSCASO stores the historical records of clinical and administrative data associated with demands managed in the Centros en Red system. Its purpose is to keep a detailed and traceable record of case information, even after operational data has changed or been purged.

## Table Columns 

| Column Name | Data Type | Description | Distribution |
|--------------|--------------|--------------|--------------|
| DEMANDAPK | Integer | Primary key of the demand | Primary Key of the Demand Record in the Historical Table. This is the internal identifier used to uniquely distinguish each historical record associated with a specific demand. It ensures referential integrity and is used in joins or version control of records.         |
| IDDEMANDA | Integer | Alternative demand identifier |      |
| IDPERSONAASISTIDA | Integer | ID of the assisted patient |
| IDTARJETASANITARIA | String | Health card ID |
| IDPROVINCIA | String | Province (of the demand) |
| FECHALLAMADA | String | Date of the received call |
| HORALLAMADA | Date | Call time |
| HORAENTRADALLAMADA | Date | Call entry time |
| HORACONTESTALLAMADA | Date | Call answer time |
| HORASUENALLAMADA | Date | Call ring start time |
| EDAD | Integer | Patient’s age |
| SEXO | String | Patient’s sex |
| TIPOEDAD | String | Type of age (years, months, days) |
| Preguntas triaje | String | Triage questions |
| Respuestas triaje | String | Triage responses |
| PRIORIDAD | String | Priority |
| JUICIOCLINICO1 | String | Primary diagnosis |
| JUICIOCLINICO2 | String | Secondary diagnosis |
| JUICIOCLINICO3 | String | Additional diagnosis |