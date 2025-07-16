Table source: Datos históricos anonimizados de los sistemas de bases de datos relacionales CCR (Centros de Coordinación en Red)

Table purpose: Contains basic demographic information on all patients and stays.

Links to: 

diag_events, lab_events, monitor_eventsonpatient_deid`.

## Brief Summary

## Table Columns 

| Column Name | Data Type | Description |
|--------------|--------------|--------------|
| DEMANDAPK | Integer | Primary key of the demand |
| IDDEMANDA | Integer | Alternative demand identifier |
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