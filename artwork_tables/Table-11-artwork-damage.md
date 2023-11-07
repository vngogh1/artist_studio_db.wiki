# Artwork Damage Table

![table ERD](../assets/erd_images/damage_ERD.png)  
 Table description

## Keys

PRIMARY KEY: `id` referenced in  tables
- [`artwork`](#) (1:N)- brief description
- [`edition`](#) (1:N)- brief description

FOREIGN KEYS:  
- `artwork_id` references [`artwork.id`](#) (1:0..1)- brief description 
- `edition_id` references [`edition.id`](#) (1:0..1)- brief description

## Fields:
| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for the damage record | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation of the damage record |  |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update to the damage record |  |  | CURRENT_TIMESTAMP |
| `artwork_id` | INT | Foreign key referencing the artwork |  | Foreign Key |  |
| `edition_id` | INT | Foreign key referencing the edition |  | Foreign Key |  |
| `damage` | TEXT | A short description of the damage |  |  |  |
| `date_reported` | DATE | The date when the damage was reported | NOT NULL |  |  |
| `date_occurred` | DATE | The date when the damage occurred |  |  |  |
| `is_restorable` | BOOLEAN | Indicates if the damage is restorable |  |  |  |
| `date_repaired` | DATE | The date when the damage was repaired |  |  |  |
| `estimated_cost` | NUMERIC(10, 2) | Estimated cost of repair | `CHECK (estimated_cost >= 0)` |  |  |
| `actual_cost` | NUMERIC(10, 2) | Actual cost of repair | `CHECK (actual_cost >= 0)` |  |  |
| `notes` | TEXT | Additional notes regarding the damage |  |  |  ||




### Table validations and constraints:  
- Either `artwork_id` or `edition_id` must be present, and the other must be null.
 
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