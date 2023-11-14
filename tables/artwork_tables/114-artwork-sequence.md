# Artwork Sequence Table

 The `artwork_sequence` holds the latest integer based on year and category. It is used to generate the next sequence number for an artwork's catalog number.
![table ERD](#)  

## Keys

- **PRIMARY KEY**: is not referenced by any other table and is made up of the following fields:
  - `year` (INTEGER) - The year associated with the artwork sequence
  - `category` (artwork_category) - The category of the artwork

- **FOREIGN KEYS**:  
  - none

## Fields

| Field Name             | Data Type         | Description                                             | Constraints / Validations                    | Keys           | Indexed  | Default Value     |
|------------------------|-------------------|---------------------------------------------------------|----------------------------------------------|----------------|----------|-------------------|
| `created_at`           | TIMESTAMP (TZ)    | Timestamp when the record was created                   |                                              |                |          | CURRENT_TIMESTAMP |
| `updated_at`           | TIMESTAMP (TZ)    | Timestamp when the record was last updated              | Auto [`update_updated_at_column`](#) trigger |                |          | CURRENT_TIMESTAMP |
| `year`                 | INTEGER           | The year associated with the artwork sequence           | NOT NULL                                     | PK (Composite) | indexed  |                   |
| `category`             | artwork_category  | The category of the artwork                             | NOT NULL                                     | PK (Composite) | indexed  |                   |
| `last_sequence_number` | INTEGER           | The last sequence number used for the year and category | NOT NULL                                     |                |          |                   |

### Table validations and constraints

- none

## FAQ
TBD... Commonly misunderstood points or areas of confusion.
