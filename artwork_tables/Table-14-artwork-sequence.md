![table ERD](#)  
 The artwork_sequence table is integral to maintaining a systematic cataloging process within the database, assigning a unique sequential identifier to each new artwork based on the year of creation and its category. It holds the record for the last sequence number used for each year and category combination, ensuring that each new artwork is assigned the next available number in the sequence. By incrementing this number with each new artwork entry, the database upholds a consistent and traceable cataloging system, which is crucial for organization and referencing within the art studio's oeuvre.

---
## Keys:  
- **PRIMARY KEY**: is not referenced by any other table and is made up of the following fields:
  - `year` (INTEGER) - The year associated with the artwork sequence
  - `category` (artwork_category) - The category of the artwork

- **FOREIGN KEYS**:  
  - none

## Fields:
| Field Name          | Data Type | Description                                           | Constraints / Validations | Keys         | Default Value         |
|---------------------|-----------|-------------------------------------------------------|---------------------------|--------------|-----------------------|
| `created_at`        | TIMESTAMP WITH TIME ZONE | Timestamp when the record was created           |                           |              | CURRENT_TIMESTAMP     |
| `updated_at`        | TIMESTAMP WITH TIME ZONE | Timestamp when the record was last updated      |Auto updates with [`update_updated_at_column`](#) trigger|              | CURRENT_TIMESTAMP     |
| `year`              | INTEGER   | The year associated with the artwork sequence        | NOT NULL                  | Primary Key (Composite part) |                   |
| `category`          | artwork_category | The category of the artwork                     | NOT NULL                  | Primary Key (Composite part) |                   |
| `last_sequence_number` | INTEGER   | The last sequence number used for the year and category | NOT NULL              |              |                   |

### Table validations and constraints:  
- none

### Added indexes:  
-  none

## Usage Scenarios:
TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ:
TBD... Commonly misunderstood points or areas of confusion.
## Record Lifecycle:
TBD.. A brief mention of how records are generally added, updated, and deleted

---
### Change log: