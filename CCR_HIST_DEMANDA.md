**Table source**: Centros de Coordinación en Red

**Table purpose**: it stores the historical records of demand entries, which represent requests for medical assistance registered in the Centros en Red system. The goal is to retain a chronological and auditable log of all demand data, even after updates or deletions occur in the operational system.

**Links to**: 

* CCR_HIST_LLAMADAS (DEMANDA_ID_PK), CCR_HIST_DEMANDA (DEMANDA_ID_PK), CCR_HIST_ASISTENCIA (DEMANDA_ID_PK),CCR_HIST_RECURSO (DEMANDA_ID_PK)

## Brief Summary
The CCR_HIST_DEMANDA table captures clinical, administrative, and contextual details of emergency demands as they were originally registered and evolved. It includes data such as caller information, location, origin of the demand, priority level, timestamps, and other key attributes. This historical layer is essential for traceability, regulatory compliance, analytics, and quality-of-service assessments.

## Table Columns 

| Column Name | Data Type | Description | Distribution |
|--------------|--------------|--------------|--------------|
| CONTACTOPK | Integer | Primary key of the contact table | Foreign key that references the primary key of a contact person registered in the system. This field identifies the contact person associated with the demand, who is usually the individual providing the information during the emergency call, and not necessarily the patient.|