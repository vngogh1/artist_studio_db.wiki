# Artwork - Medium Table

![artwork-medium ERD](../assets/erd_images/artwork_medium_erd.png)  
 The `artwork_medium` table joins the `artwork` and `mediums`.

## Keys

- **PRIMARY KEY**: is not referenced in any other table and is a composite of
  - `artwork_id`
  - `medium_id`

- **FOREIGN KEYs**:
  - `artwork_id` references `artwork.id` (1:N)- related artwork
  - `medium_id` references `mediums.id` (1:N)- related medium

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `artwork_id` | INT | Foreign key referencing the artwork | NOT NULL | Foreign Key, Part of Composite Primary Key |  |
| `medium_id` | INT | Foreign key referencing the medium | NOT NULL | Foreign Key, Part of Composite Primary Key |  |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation |  |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) |  | CURRENT_TIMESTAMP |
| `is_primary` | BOOLEAN | Indicates if the medium is the primary medium for the artwork | NOT NULL |  | `FALSE` |

### Table validations and constraints

- none

### Added indexes

- none

## Usage Scenarios

TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ

TBD... Commonly misunderstood points or areas of confusion.

## Record Lifecycle

TBD.. A brief mention of how records are generally added, updated, and deleted

### Change log
