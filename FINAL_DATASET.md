**Table source**: Centros de Coordinación en Red

**Table purpose**: Final table used for analysis after merging all datasets.

**Links to**: 

* CCR_HIST_EDATOSCASO (DEMANDAPK), CCR_HIST_DEMANDA (DEMANDAPK), CCR_HIST_ASISTENCIA (DEMANDAPK).

## Brief Summary
This dataset contains detailed records of emergency medical demands managed by EPES-061 in Andalusia. Each entry includes identifiers, timestamps, patient data (age, sex, birthdate), resource assignments, clinical judgments, and resolution statuses. It also includes derived fields such as demand day, month, and predicted priority. The data supports operational analysis, triage optimization, and healthcare resource plannin

## Table Columns 

| Column Name | Data Type | Feature | Descripton |
|--------------|--------------|--------------|--------------|
| DEMANDAPK | Integer | Demand ID | Primary key of the demand table. Uniquely identifies each recorded demand.         |
| IDPROVINCIA | Integer | Province ID | Code representing the province where the demand originated. Used for territorial scope.      |
| FECHADEMANDA | Datetime | Demand date | Exact date and time when the demand was created. Essential for temporal analysis and tracking.      |
| IDDEMANDA | Integer | Demand Code | Demand identifier used for traceability throughout the care process.     |
| IDRECURSO | Float | Resource ID | Identifier of the resource assigned or dispatched (e.g., ambulance, helicopter).      |
| IDASISTENCIA | Float | Assitance ID | ID of the medical act or assistance performed. Can be null if no assistance was provided.      |
| IDALERTANTE | Object | Caller ID | ID of the person who initiated the emergency call or request. |
| IDTIPODEMANDA1 | Float | Demand type | Classification of the incident or reason for the demand (e.g., medical emergency, accident).      |
| IDTIPORECURSO | Object | Resource Type | Code indicating the type of resource deployed (medical, aerial, ground, etc.).      |
| IDEMPRESA | Object | Company ID | Identifier of the company managing the dispatched resource. |
| EDAD | Float | Patient Age | Age of the patient in years at the time of the demand. Derived from date of birth.      |
| SEXO | Object | Patient gender | Gender of the patient: male, female, other, or not reported. |
| FNACIMIENTO | Object | Birthdate | Patient’s date of birth. Used for age calculations and validation.  |
| JUICIOCLINICO1 | Object | Diagnosis 1 | First clinical judgment made by the attending healthcare personnel.  |
| JUICIOCLINICO2 | Object | Diagnosis 2 | Second clinical judgment, complementary to the first.      |
| JUICIOCLINICO3 | Float | Diagnosis 3 | Third optional clinical judgment.      |
| IDHCEPES | Float | EPES HC ID | Clinical history identifier within EPES systems, if available. |
| IDRE | Float | Special Reg. ID | Special registry identifier linked to the demand or assistance.      |
| IDTARJETACORAZON | FLOAT | Heart Card ID | Code for patients with special heart condition coverage.      |
| IDCODIGORESOLUCION | Object | Demand outcome | Code indicating the resolution of the demand (e.g., attended, cancelled).      |
| IDTARJETASANITARIA | Object | Health Card ID | Patient’s general healthcare card code (e.g., SAS).      |
| PRIORIDAD | Integer | Priority level | Assigned urgency level for the demand (e.g., 1 = critical).      |
| LTR | Object | LTR Code | Operational info related to the resource (used internally).     |
| IDTARJETAAIRE | Float | Respiratory Card | Code for patients with chronic respiratory conditions.      |
| PRIORIDADTIPORECURSO | Float | Resource priority | Priority level assigned to the resource type for this case.      |
| IDTIPORECURSOAGR | Object | Aggregated type | Aggregated classification for resource analysis.     |
| CADREC | Object | Resource chain | Encoded or descriptive representation of the resource chain used.      |
| IDHCDM | Object | HCDM ID | Clinical history ID from HCDM module.      |
| IDESCENARIO | Object | Scenario type | Code describing the type of care scenario (e.g., multiple accidents, home care).      |
| IDCODRESOLUCIONRECURSO | Object | Resource outcome | Outcome/resolution code assigned to the resource.      |
| IDCODRESOLASISTENCIA | Object | Assistance outcome | Resolution code for the assistance action.      |
| IDCODRESOLDEMANDA | Object | Demand outcome| Closure or end reason code of the demand (may match assistance resolution).      |
| DIRIDLOCALIDADDEMANDA | Float | Demand locality | Location code where the demand originated (for geolocation).      |
| DIRDESTINOCALLERECURSO  | Object | Resource address |Destination address or street name for the resource.     |
| NODO_TIPIFICACION_ID_PK | Intenger | Typification node | Node ID from the incident classification system.      |
| FK_STRIA_PK_IMPACTO | Intenger | Impact level | Foreign key to the demand’s impact level. Used for triage and reporting.      |
| P1_predicted | Intenger | Priority prediction | Predicted value from a model (e.g., estimated priority).     |
| day_week | Intenger | Weekday | Day of the week (0=Monday, …, 6=Sunday). Derived from demand date.      |
| month | Intenger | Demand month | Month in which the demand was recorded.      |
| year | Intenger | Demand year| Year in which the demand occurred.     |