
![artwork ERD](assets/erd_images/artwork_tables.png)  
 The `artwork` table is the main table for the artwork database. It contains the basic information about the artwork. 

---
## Keys:  
PRIMARY KEY: `id` referenced in  tables
- [`artwork_location`](#) (1:N)- join table tracks work's location and provenance
- [`artwork_medium`](#) (1:N)- join table for the work's medium(s)
- [`artwork_support`](#) (1:N)- join table for the work's support(s)
- [`damage`](#) (1:N)- table of damage reports
- [`edition_meta`](#) (1:1)- table tracks overall edition information
- [`valuations`](#) (1:N)- table of monetary valuations
- [`exhibitions_artworks`](#) (1:N)- join table links artwork to exhibitions
- [`images_artwork`](#) (1:N)- join table links artwork to images
- [`artwork_models`](#) (1:N)- join table links artwork to models or subjects
- [`publication_artworks`](#) (1:N)- join table links artwork to publications

FOREIGN KEYS:  
- `series_id` references [`series.id`](#) (1:0..1)- related series 
- `singular_attributes_id` references [`singular_attributes.id`](#) (1:0..1)- table of object specific attributes
- `artwork_storage_id` references [`artwork_storage.id`](#) (1:0..1)- table of studio storage locations

## Fields:
| Field Name | Data Type | Description | Validations / Constraints | Example |
| ---------- | --------- | ----------- | ----------- | ------- |
| `id` | INT | Unique identifier | Auto-increment by one from previous record's `id` | 1 |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | 2018-01-01 00:00:00 |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update. | Auto updates with [`update_updated_at_column`](#) trigger.  | 2018-01-01 00:00:00 |
| `catalog_number` | CHAR(14) | A unique string based on the studio's cataloging system  | Required, unique | "2005.02.015" |
| `title` | VARCHAR(255) | Title of the artwork | Required, Default: "Untitled" | "My title" |
| `series_id` | INT | The series to which the artwork belongs | Optional Foreign Key: `series.id` | 1 |
| `category` | artwork_category | The category of the artwork | Required , uses enum `artwork_category` | "Painting" |
| `date_started` | DATE | The date the artwork was started | Optional, must be less than or equal to `date_completed` | 2018-01-01 |
| `date_completed` | DATE | The date the artwork was completed | Required, must be less than or equal to `CURRENT_DATE` | 2018-01-02 |
| `date_circa` | BOOLEAN | Whether the date is approximate | Optional, default: `FALSE` | `TRUE` |
| `height_in` | NUMERIC(8, 4) | The height of the artwork in inches | Required, uses [`is_valid_fraction`](#) | 12.5 |
| `width_in` | NUMERIC(8, 4) | The width of the artwork in inches | Required, uses [`is_valid_fraction`](#) | 12.5 |
| `depth_in` | NUMERIC(8, 4) | The depth of the artwork in inches | Optional, uses [`is_valid_fraction`](#) | 12.5 |
| `weight_lbs` | NUMERIC(5, 2) | The weight of the artwork in pounds | Optional | 12.5 |
| `pieces_number` | INT | The number of pieces in the artwork | Required, must be greater than or equal to 1 | 3 |
| `size_approximate` | BOOLEAN | Whether the size is approximate | Optional, default: `FALSE` | `TRUE` |
| `size_irregular` | BOOLEAN | Whether the size is irregular | Optional, default: `FALSE` | `TRUE` |
| `singular_attributes_id` | INT | 1 - 1 join to a table of optional data | Optional Foreign Key: `singular_attributes.id` | 1 |
| `artwork_storage_id` | INT | The studio storage location of the artwork | Optional Foreign Key: `artwork_storage.id` | 1 |

### Table validations and constraints:  
- If `category` is "Sculpture" then `depth_in` is required, else `depth_in` is optional.  

### Added indexes:  
- `singular_attributes_id`

## Usage Scenarios:
TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ:
TBD... Commonly misunderstood points or areas of confusion. singular_attributes and edition_meta to be explained.

## Record Lifecycle:
TBD.. A brief mention of how records are generally added, updated, and deleted

---
### Change log: