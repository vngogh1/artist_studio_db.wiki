# Artwork Storage Table

![table ERD](../assets/erd_images/artwork_storage_ERD.png)  
 `artwork_storage` specifies how and where the piece is stored within the studio.

---
## Keys:  
PRIMARY KEY: `id` referenced in  tables
- [`artwork`](#) (1:1)- brief description
- [`edition`](#) (1:N)- brief description

FOREIGN KEYS:  
- none

## Fields:
| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for the artwork storage record | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation of the storage record |  |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update to the storage record |  |  | CURRENT_TIMESTAMP |
| `wrapping` | VARCHAR(255) | Type or description of the wrapping used for the artwork |  |  |  |
| `location` | VARCHAR(255) | General location where the artwork is stored |  |  |  |
| `sub_location` | VARCHAR(255) | More specific sub-location within the general location |  |  |  |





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