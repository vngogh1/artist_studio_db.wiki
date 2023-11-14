# Artwork Storage Table

 `artwork_storage` specifies how and where the piece is stored within the studio.
![table ERD](assets/erd_images/artwork_storage_ERD.png)  

## Keys

**PRIMARY KEY**: `id` referenced in  tables

- [`artwork`](101-artwork) (1:1)- brief description
- [`edition`](108-edition) (1:N)- brief description

**FOREIGN KEYS**:  

- none

## Fields

| Field Name     | Data Type      | Description                                              | Constraints / Validations                       | Keys | Indexed | Default Value     |
|----------------|----------------|----------------------------------------------------------|-------------------------------------------------|------|---------|-------------------|
| `id`           | INT            | Unique identifier for the series                         | Auto-increment (+1) from previous record's `id` | PK   | indexed | Auto-increment    |
| `created_at`   | TIMESTAMP (TZ) | Date and time of creation                                | Auto: current timestamp                         |      |         | CURRENT_TIMESTAMP |
| `updated_at`   | TIMESTAMP (TZ) | Date and time of last update                             | Auto [`update_updated_at_column`](#) trigger    |      |         | CURRENT_TIMESTAMP |
| `wrapping`     | VARCHAR(255)   | Type or description of the wrapping used for the artwork |                                                 |      |         |                   |
| `location`     | VARCHAR(255)   | General location where the artwork is stored             |                                                 |      |         |                   |
| `sub_location` | VARCHAR(255)   | More specific sub-location within the general location   |                                                 |      |         |                   |

### Table validations and constraints

- none

## FAQ

<details>
<summary> what differentiates this table form the `artwork_location`` join table?</summary>
</br>
The <code>`artwork_location`</code> table tracks the movement of the artwork from one location to another. The `artwork_storage` table tracks the storage of the artwork within the studio.
</details>
