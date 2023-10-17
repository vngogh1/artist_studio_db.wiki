<!-- 
catalog_number CHAR(14) NOT NULL UNIQUE,
    title VARCHAR(255) DEFAULT 'Untitled' NOT NULL,
    series_id INT REFERENCES series (id),
    category artwork_category NOT NULL,
    -- * DATES
    date_started DATE CHECK (date_started <= CURRENT_DATE AND date_started <= date_completed),
    date_completed DATE NOT NULL CHECK (date_completed <= CURRENT_DATE),
    date_circa BOOLEAN DEFAULT FALSE,
    -- * MEASUREMENTS
    height_in NUMERIC(8, 4) CONSTRAINT valid_height_fractions CHECK (is_valid_fraction(height_in)),
    width_in NUMERIC(8, 4) CONSTRAINT valid_width_fractions CHECK (is_valid_fraction(width_in)),
    depth_in NUMERIC(8, 4) NULL CONSTRAINT valid_depth_fractions CHECK (depth_in IS NULL OR is_valid_fraction(depth_in)),
    weight_lbs NUMERIC(5, 2),
    pieces_number INT DEFAULT 1 CHECK (pieces_number >= 1),
    size_approximate BOOLEAN DEFAULT FALSE,
    size_irregular BOOLEAN DEFAULT FALSE,
    -- * ANCILLARY
    singular_attributes_id INT REFERENCES singular_attributes (id),
    artwork_storage_id INT REFERENCES artwork_storage (id),

 -->
![artwork ERD](assets/erd_images/artwork_tables.png)  
Brief summary of table

---
### Keys:  
PRIMARY KEY: `id` (referenced in  tables `artwork_location`, `artwork_medium`, `artwork_support`, `damage`, `edition_meta`, `valuations`,`exhibitions_artworks`, `images_artwork`, `artwork_models`, `publication_artworks` )  
FOREIGN KEYS:  
`series_id` REFERENCES `series.id`,  
`singular_attributes_id` REFERENCES `singular_attributes.id`

---
### Fields:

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

---
### Table validations and constraints:  
If `category` is "Sculpture" then `depth_in` is required, else `depth_in` is optional.  

---
### Added indexes:  
`singular_attributes_id`