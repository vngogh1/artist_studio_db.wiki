![artwork ERD](assets/erd_images/artwork_tables.png)  
 The `mediums` table holds the names an optional descriptions of art mediums. It is joined to the `artworks` table through the `artwork_mediums` table.

---
## Keys:  
PRIMARY KEY: `id` referenced in table
- [`artwork_medium`](#) (1:N)- join table between artworks and mediums

FOREIGN KEYS:
- none

## Fields:
| Field Name | Data Type | Description | Validations / Constraints | Example |
| ---------- | --------- | ----------- | ----------- | ------- |
| `id` | INT | Unique identifier | Auto-increment by one from previous record's `id` | 1 |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | 2018-01-01 00:00:00 |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update. | Auto updates with [`update_updated_at_column`](#) trigger.  | 2018-01-01 00:00:00 |
| `name` | VARCHAR(255) | A string naming a single art medium  | Required, unique | "charcoal" |
| `description` | TEXT | A short description of the medium | Optional | "Friable burnt wood commonly used on paper. Needs fixative" |

### Table validations and constraints:  
- none

### Added indexes:  
- none

## Usage Scenarios:
TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ:
TBD... Commonly misunderstood points or areas of confusion.

## Record Lifecycle:
TBD.. A brief mention of how records are generally added, updated, and deleted

---
### Change log: