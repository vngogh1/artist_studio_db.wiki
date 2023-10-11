Brief summary of table

### Keys:  
PRIMARY KEY: `id` (referenced in `example` table)  
FOREIGN KEYS: None


### Fields:

| Field Name | Data Type | Description | Validations / Constraints | Example |
| ---------- | --------- | ----------- | ----------- | ------- |
| `id` | INT | Unique identifier for the series | Auto-increment by one from previous record's `id` | 1 |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | 2018-01-01 00:00:00 |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update. | Auto updates with [update_updated_at_column](#) trigger.  | 2018-01-01 00:00:00 |
| `example` | VARCHAR(255) | Example description | None | "Some example text" |


### Table validations and constraints:  
None