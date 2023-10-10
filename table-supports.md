Table `supports` is a lookup table that holds the names and descriptions of supports. A support is the fundamental material the art opject is made of. Examples include canvas, or paper for two-dimensional works and bronze or marble for sculpture. 

### Keys:  
PRIMARY KEY: `id` (referenced in `artwork-support` join table)  
FOREIGN KEYS: None


### Fields:

| Field Name | Data Type | Description | Validations / Constraints | Example |
| ---------- | --------- | ----------- | ----------- | ------- |
| `id` | INT | Unique identifier for the supports | Auto-increment by one from previous record's `id` | 1 |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | 2018-01-01 00:00:00 |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update. | Auto updates with [update_updated_at_column](#) trigger.  | 2018-01-01 00:00:00 |
| `name` | VARCHAR(255) | name of the support | Required, Unique | "Canvas" |
| `description` | TEXT | description of the support | None | "A heavy-weight woven cotton textile" |


### Table validations and constraints:  
None