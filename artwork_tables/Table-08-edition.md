# Edition Table

![edition ERD](../assets/erd_images/edition_ERD.png)  
 The `edition` table records a single edition of an editioned artwork. 

---
## Keys:  
PRIMARY KEY: `#*` referenced in  tables
- [`artwork_location`](#) (1:N)- a table that tracks the location (ie. ownership or custodianship) of an artwork or edition
- [`singular_attributes`]

FOREIGN KEYS:  
- `fk_1` references [`other_table_1.id`](#) (1:0..1)- brief description 
- `fk_3` references [`other_table_2.id`](#) (1:0..1)- brief description

## Fields:
| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger |  | CURRENT_TIMESTAMP |
| `edition_meta_id` | INT | Foreign key referencing the edition metadata | NOT NULL | Foreign Key |  |
| `type` | `edition_type` | Type of the individual piece within an edition | NOT NULL |  |  |
| `number` | INT | Number for the individual piece within an edition | `CHECK (number >= 0)` NOT NULL |  |  |
| `singular_attributes_id` | INT | Foreign key referencing optional data for individual piece |  | Foreign Key |  |
| `artwork_storage_id` | INT | Foreign key referencing the artwork storage location |  | Foreign Key |  |
| `notes` | TEXT | Additional notes |  |  |  |

### Table validations and constraints:  
- The check_edition_totals is a trigger function that makes sure that the `number` and `type` are within the totals specified in the `edition_meta` table.
-  ```UNIQUE (edition_meta_id, type, number)``` ensures the edition type and number are unique within an edition.

### Added indexes:  
- `edition_meta_id`

## Usage Scenarios:
TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ:
TBD... Commonly misunderstood points or areas of confusion.
## Record Lifecycle:
TBD.. A brief mention of how records are generally added, updated, and deleted

---
### Change log: