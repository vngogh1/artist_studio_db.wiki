# Artwork Table

![artwork ERD](assets/erd_images/artwork_tables.png)  
 The `artwork` table is the main table for the artwork database. It contains the basic information about the artwork.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`artwork_location`](109-artwork-location) (1:N)- join table tracks work's location and provenance
  - [`artwork_medium`](103-artwork-medium) (1:N)- join table for the work's medium(s)
  - [`artwork_support`](105-artwork-suport) (1:N)- join table for the work's support(s)
  - [`damage`](111-damage) (1:N)- table of damage reports
  - [`edition_meta`](107-edition-meta) (1:1)- table tracks overall edition information
  - [`valuations`](113-valuations) (1:N)- table of monetary valuations
  - [`exhibitions_artworks`](../exhibition_tables/302-exhibitions_artworks) (1:N)- join table links artwork to exhibitions
  - [`images_artwork`](../image_tables/502-images_artwork.md) (1:N)- join table links artwork to images
  - [`artwork_models`](../people_organizations_tables/205-artwork_models.md) (1:N)- join table links artwork to models or subjects
  - [`publication_artworks`](../publication_tables/402-publications_artworks.md) (1:N)- join table links artwork to publications

- **FOREIGN KEYS**:  
  - `series_id` references [`series.id`](106-series.md) (1:0..1)- related series 
  - `singular_attributes_id` references [`singular_attributes.id`](110-singular-attributes.md) (1:0..1)- table of object specific attributes
  - `artwork_storage_id` references [`artwork_storage.id`](112-artwork-storage.md) (1:0..1)- table of studio storage locations

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger |  | CURRENT_TIMESTAMP |
| `catalog_number` | CHAR(14) | A unique string based on the studio's cataloging system | NOT NULL, UNIQUE |  |  |
| `title` | VARCHAR(255) | Title of the artwork | NOT NULL |  | "Untitled" |
| `series_id` | INT | The series to which the artwork belongs | Optional Foreign Key: `series.id` | Foreign Key |  |
| `category` | [`artwork_category`](../enums/enums.md#artwork_category) | The category of the artwork | NOT NULL, uses enum `artwork_category` |  |  |
| `date_started` | DATE | The date the artwork was started | Optional, must be less than or equal to `date_completed` |  |  |
| `date_completed` | DATE | The date the artwork was completed | NOT NULL, must be less than or equal to `CURRENT_DATE` |  |  |
| `date_circa` | BOOLEAN | Whether the date is approximate | Optional |  | `FALSE` |
| `height_in` | NUMERIC(8, 4) | The height of the artwork in inches | NOT NULL, uses [`is_valid_fraction`](#) |  |  |
| `width_in` | NUMERIC(8, 4) | The width of the artwork in inches | NOT NULL, uses [`is_valid_fraction`](#) |  |  |
| `depth_in` | NUMERIC(8, 4) | The depth of the artwork in inches | Optional, uses [`is_valid_fraction`](#) |  | NULL |
| `weight_lbs` | NUMERIC(5, 2) | The weight of the artwork in pounds | Optional |  |  |
| `pieces_number` | INT | The number of pieces in the artwork | NOT NULL, must be greater than or equal to 1 |  | 1 |
| `size_approximate` | BOOLEAN | Whether the size is approximate | Optional |  | `FALSE` |
| `size_irregular` | BOOLEAN | Whether the size is irregular | Optional |  | `FALSE` |
| `singular_attributes_id` | INT | 1:0..1 table of optional data | Optional Foreign Key: `singular_attributes.id` | Foreign Key |  |
| `artwork_storage_id` | INT | The in-studio storage location of the artwork | Optional Foreign Key: `artwork_storage.id` | Foreign Key |  |

### Table validations and constraints

- If `category` is "Sculpture" then `depth_in` is required, else `depth_in` is optional.  

### Added indexes

- `singular_attributes_id`

## Usage Scenarios

TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ

<details> 
<summary>What is the singular_attributes_id field for?</summary>
Test syntax for collapsible section
</details>

<details> 
<summary>Can a piece belong to more than one series?</summary>
Test syntax for collapsible section
</details>

<details>
<summary>What is the difference between artwork_storage_id field and the artwork_location table?</summary>
Test syntax for collapsible section
</details>

## Record Lifecycle

TBD.. A brief mention of how records are generally added, updated, and deleted

---

### Change log
