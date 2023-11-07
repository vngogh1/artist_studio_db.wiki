# Artwork - Location Table

![table ERD](../assets/erd_images/artwork_location_ERD.png)  
 Table description

---
## Keys:  
PRIMARY KEY: `#*` referenced in  tables
- [`table_1`](#) (1:N)- brief description
- [`table_2`](#) (1:N)- brief description

FOREIGN KEYS:  
- `fk_1` references [`other_table_1.id`](#) (1:0..1)- brief description 
- `fk_3` references [`other_table_2.id`](#) (1:0..1)- brief description

## Fields:
| Field Name | Data Type | Description | Constraints/ Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for the artwork location | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `artwork_id` | INT | Foreign key referencing the artwork |  | Foreign Key |  |
| `edition_id` | INT | Foreign key referencing the edition |  | Foreign Key |  |
| `org_location_id` | INT | Foreign key referencing the organization location |  | Foreign Key |  |
| `person_id` | INT | Foreign key referencing the person |  | Foreign Key |  |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation |  |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update |Auto updates with [`update_updated_at_column`](#) trigger |  | CURRENT_TIMESTAMP |
| `location_type` | `location_type` | Type of location relationship | NOT NULL |  | `in storage` |
| `is_current_location` | BOOLEAN | Indicates if this is the current location |  |  | `FALSE` |
| `movement_date` | DATE | Date of movement |  |  |  |
| `due_date` | DATE | Due date if applicable |  |  |  |
| `provenance_record` | BOOLEAN | Indicates if this location is part of the provenance record |  |  | `FALSE` |
| `notes` | TEXT | Additional notes |  |  |  |




### Table validations and constraints:  
- Either an `organization_location_id` or a `person_id` must be present  

### Added indexes:  
- `artwork_id`

## Usage Scenarios:
TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ:
TBD... Commonly misunderstood points or areas of confusion.
## Record Lifecycle:
TBD.. A brief mention of how records are generally added, updated, and deleted

---
### Change log: