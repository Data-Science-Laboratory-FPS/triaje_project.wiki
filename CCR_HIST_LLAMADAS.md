**Table source**: Centros de Coordinación en Red

**Table purpose**: it stores the historical records of incoming calls linked to demands handled through the Centros en Red coordination system. The table ensures the traceability and integrity of call data over time, especially when operational records are modified or purged from the main system.

**Links to**: 

* CCR_HIST_EDATOSCASO (DEMANDAPK), CCR_HIST_DEMANDA (DEMANDAPK), CCR_HIST_ASISTENCIA (DEMANDAPK).

## Brief Summary
The table CCR_HIST_LLAMADAS contains historical information on telephone calls that initiated or were associated with medical demands. Each record captures key metadata such as call times, call type, comments, and vulnerability indicators. It plays a crucial role in auditing, response time analysis, and clinical coordination, offering a reliable source of historical communication data.

## Table Columns 

| Column Name | Data Type | Description | Distribution |
|--------------|--------------|--------------|--------------|
| LLAM_ID_PK | Integer | Primary key of the demand | Primary key of the historical call record. Uniquely identifies each call stored in the historical call log. Ensures referential integrity for audits or traceability.|
| DEMANDA_ID_PK | Integer | Primary key of the associated demand | Primary key of the associated demand. Links this call to a specific demand (medical case or incident) in the system. Acts as a foreign key to the historical demand table.|
| IDSAT | String | Health card ID | Health card ID (Tarjeta Sanitaria). Used to identify the patient involved in the call through their public healthcare system ID. Useful for linking to patient records and cross-checking call frequency.|
| HORAENTRADA | Date | Call entry time | Call entry timestamp. The moment when the call entered the CCR system (queue or IVR). Important for measuring time-to-attention and operational responsiveness. |
| IDTIPOLLAMADA | Integer | Type of call (emergency, information, etc.) | Type of call. Foreign key referring to the category of the call: emergency, non-urgent, information, etc. Supports classification of workload and routing decisions.|
| COMENTARIO | String | Call comments | Call comments. Free-text notes entered by the operator handling the call. Can contain subjective or operational context, patient remarks, or operator actions. May require text processing for analytics.|
| MOTIVOLITERAL | String |  Literal description of the reason for the call | Literal description of the call reason. Plain text entry of the reason provided by the caller or perceived by the operator. Used for more human-readable categorization of demands.|
| ESVULNERABLE | String | Vulnerable patient indicator | Vulnerability indicator. A flag marking whether the patient belongs to a vulnerable population (e.g., elderly, chronically ill). Typically coded as S (Yes) or N (No). Important for prioritization.|
| ESHIPERFRECUENTADOR | String | High-frequency caller indicator | High-frequency caller indicator. Marks if the patient has a history of excessive call usage, often to detect behavioral health patterns or misuse of emergency services. Also usually coded as S / N.|