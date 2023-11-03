![artwork ERD](assets/erd_images/artwork_tables.png)  
 The `artwork_support` table joins the `artwork` and `supports`. 

---
## Keys:  
PRIMARY KEY: composite key of `artwork_id` and `support_id`

FOREIGN KEYS:
- `artwork_id` references `artwork.id` (1:N)- related artwork
- `support_id` references `supports.id` (1:N)- related support

## Fields:
| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `artwork_id` | INT | Foreign key referencing the artwork | NOT NULL | Foreign Key, Part of Composite Primary Key |  |
| `support_id` | INT | Foreign key referencing the support | NOT NULL | Foreign Key, Part of Composite Primary Key |  |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation |  |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update |  |  | CURRENT_TIMESTAMP |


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