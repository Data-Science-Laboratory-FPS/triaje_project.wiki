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
| IDDEMANDA | Integer | Alternative demand identifier | Alternative Identifier of the Demand. This field represents a business identifier used in external systems or reports to reference the demand. It may come from the operational CCR system before the historification process.      |
| IDPERSONAASISTIDA | Integer | ID of the assisted patient | Identifier of the Assisted Person (Patient). Links the record to the patient receiving medical assistance. It allows cross-referencing with patient-related tables or views and is critical for patient-centric analysis. |
| IDTARJETASANITARIA | String | Health card ID | Health Card Identifier. Represents the official public health system ID assigned to the patient. It is typically used for eligibility, medical history lookups, or interoperability with other healthcare subsystems (e.g., SAS). |
| IDPROVINCIA | String | Province (of the demand) | Province of the Demand Origin. Indicates the geographical origin of the demand based on administrative division (e.g., SE for Sevilla, GR for Granada). Useful in demographic or territorial analytics. |
| FECHALLAMADA | String | Date of the received call | Call Date (String format). Stores the date when the demand-related call was received. Stored in string format, often to facilitate pattern-based filtering or legacy compatibility. |
| HORALLAMADA | Date | Call time | Exact Timestamp of Call Reception. Precise system-recorded datetime when the call was logged into the CCR system. Critical for response time calculation and service-level metrics. |
| HORAENTRADALLAMADA | Date | Call entry time | Call Entry Timestamp into the Telephony System. Marks the moment when the call entered the queue or IVR. Enables calculation of time spent waiting before operator attention. |
| HORACONTESTALLAMADA | Date | Call answer time | Timestamp When Call Was Answered. Indicates when the operator picked up the call. Used in conjunction with HORAENTRADALLAMADA for metrics like "Time to Answer". |
| HORASUENALLAMADA | Date | Call ring start time |Call Ring Start Timestamp. Represents the time when the system started alerting available operators. Helps in assessing delays between call reception and operational handling. |
| EDAD | Integer | Patient’s age | Age of the Patient at the Time of the Event. Stored as a whole number representing the patient's age in the unit defined by TIPOEDAD. Used in triage protocols, reporting, and epidemiological studies. |
| SEXO | String | Patient’s sex | Biological Sex of the Patient. Typically coded as M (male), F (female), or other values depending on system configuration. Used for gender-based statistical or clinical analysis. |
| TIPOEDAD | String | Type of age (years, months, days) | Type of Age Unit. Specifies the unit used for the EDAD field: A for years, M for months, D for days. Allows flexibility to register infants or pediatric cases with precision. |
| Preguntas triaje | String | Triage questions | Triage Questions Asked. Concatenated string (or structured JSON/text in some systems) listing the clinical or operational triage questions posed by the operator. Provides traceability and context for the triage process. |
| Respuestas triaje | String | Triage responses | Responses to Triage Questions. Captures the patient's or alertant's answers to the questions listed in PREGUNTAS_TRIAJE. Important for determining clinical urgency or potential resource allocation.|
| PRIORIDAD | String | Priority |Assigned Priority Code. Indicates the urgency level of the demand (e.g., P1 for critical, P2 for urgent). Derived from triage rules and critical for dispatch decisions and service quality indicators. |
| JUICIOCLINICO1 | String | Primary diagnosis |Primary Clinical Judgment. First-level diagnosis or medical impression made by the healthcare team based on the initial information. Often used for coding or analysis of frequent clinical scenarios. |
| JUICIOCLINICO2 | String | Secondary diagnosis | Secondary Clinical Judgment. A complementary diagnosis or condition related to the patient’s case. Offers more clinical nuance and helps describe complex cases. |
| JUICIOCLINICO3 | String | Additional diagnosis | Additional or Tertiary Clinical Judgment. Used to register any further relevant diagnoses not captured in the first two fields. Enables multi-diagnostic records for comprehensive analysis. |