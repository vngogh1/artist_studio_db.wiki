# Series Table

Table `series` holds values for the series name, description, and year range.
![artwork ERD](assets/erd_images/series_ERD.png)  

## Keys

- **PRIMARY KEY**: `id` referenced in
  - [`artwork`](101-artwork) table (1:N)- a series can have many artworks
- **FOREIGN KEYS**:
  - None

## Fields

| Field Name    | Data Type      | Description                      | Constraints / Validations                       | Keys | Indexed | Default Value     |
|---------------|----------------|----------------------------------|-------------------------------------------------|------|---------|-------------------|
| `id`          | INT            | Unique identifier for the series | Auto-increment (+1) from previous record's `id` | PK   | indexed | Auto-increment    |
| `created_at`  | TIMESTAMP (TZ) | Date and time of creation        | Auto: current timestamp                         |      |         | CURRENT_TIMESTAMP |
| `updated_at`  | TIMESTAMP (TZ) | Date and time of last update     | Auto [`update_updated_at_column`](#) trigger    |      |         | CURRENT_TIMESTAMP |
| `name`        | VARCHAR(255)   | Name of the series               | NOT NULL, UNIQUE                                |      | indexed |                   |
| `description` | TEXT           | Description of the series        |                                                 |      |         |                   |
| `year_start`  | INT            | Year the series started          | > 0 and <= current year                         |      |         |                   |
| `year_end`    | INT            | Year the series ended            | <= current year                                 |      |         |                   |

## Table Validations and Constraints

- None

## FAQ

<details>
<summary> Can a piece be assigned to more than one series?</summary>
No. It is common practice within the art industry to assign a piece to only one series.
</details>
