![artwork ERD](assets/erd_images/series.png)  
Table `series` holds values for the series name, description, and year range.

### Keys:  
PRIMARY KEY: `id` (referenced in `artworks` table)  
FOREIGN KEYS: None

### Fields:

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for the series | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger |  | CURRENT_TIMESTAMP |
| `name` | VARCHAR(255) | Name of the series | NOT NULL, UNIQUE |  |  |
| `description` | TEXT | Description of the series |  |  |  |
| `year_start` | INT | Year the series started | > 0 and <= current year |  |  |
| `year_end` | INT | Year the series ended | <= current year |  |  |

### Table Validations and Constraints:  
None