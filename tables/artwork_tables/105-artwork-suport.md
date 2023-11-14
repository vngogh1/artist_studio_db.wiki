# Artwork-Support Table

The `artwork_support` table joins a support to an artwork.
![artwork ERD](assets/erd_images/artwork_support_ERD.png)  


## Keys

- **PRIMARY KEY**: is not referenced in any other table and is a composite of
  - `artwork_id`
  - `support_id`

- **FOREIGN KEYS**:
  - `artwork_id` references [`artwork.id`](101-artwork.md) (1:N)- related artwork
  - `support_id` references [`supports.id`](104-supports.md) (1:N)- related support

## Fields

| Field Name   | Data Type                | Description                         | Constraints / Validations                    | Keys   | Indexed | Default Value     |
|--------------|--------------------------|-------------------------------------|----------------------------------------------|--------|---------|-------------------|
| `artwork_id` | INT                      | Foreign key referencing the artwork | NOT NULL                                     | FK, PK | indexed |                   |
| `support_id` | INT                      | Foreign key referencing the support | NOT NULL                                     | FK, PK | indexed |                   |
| `created_at` | TIMESTAMP (TZ) | Date and time of creation           |                                              |        |         | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP (TZ) | Date and time of last update        | Auto [`update_updated_at_column`](#) trigger |        |         | CURRENT_TIMESTAMP |

## Table validations and constraints

- none

## Added indexes

- 'artwork_id'
- 'support_id'

## Usage Scenarios

TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ

<details>
<summary>The <code>`artwork_medium`</code> join table has a 'is_primary' boolean.  Why is this omitted for the `artwork_support` join table?</summary>
When dealing with multiple-supports for an artwork, common practice gives no hierarchy to supports.
</details>
