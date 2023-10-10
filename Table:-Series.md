Table `series` holds values for the series name, description, and year range.

### Keys:  
PRIMARY KEY: `id` (referenced in `artworks` table)  
FOREIGN KEYS: None


### Fields:

| Field Name | Data Type | Description | Validations / Constraints | Example |
| ---------- | --------- | ----------- | ----------- | ------- |
| `id` | INT | Unique identifier for the series | Auto-increment by one from previous record's `id` | 1 |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | 2018-01-01 00:00:00 |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update. | Auto updates with [update_updated_at_column](#) trigger.  | 2018-01-01 00:00:00 |
| `name` | VARCHAR(255) | Name of the series | Requires a value | "The Series" |
| `description` | TEXT | Description of the series | None | "A series of artworks" |
| `year_start` | INT | Year the series started | > 0 and <= current year | 2018 |
| `year_end` | INT | Year the series ended | <= current year | 2018 |

### Table Validations and Constraints:  
None