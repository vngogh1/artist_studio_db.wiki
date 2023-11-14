# Edition Table

The `edition` table records a single edition (i.e. 'copy') of an editioned artwork.
![edition ERD](assets/erd_images/edition_ERD.png)  

## Keys

**PRIMARY KEY** `id` referenced in tables

- [`artwork_location`](109-artwork-location) (1:N)- a table that tracks the location (ie. ownership or custodianship) of an artwork or edition
- [`damage`](111-damage) (1:N)- a table that tracks damage reports for an artwork or edition

**FOREIGN KEYS**:

- `edition_meta_id` references [`edition_meta.id`](107-edition-meta) (1:1)- brief description
- `artwork_storage_id` references [`artwork_storage.id`](112-artwork-storage) (1:0..1)- brief description
- `singular_attributes_id` references [`singular_attributes.id`](110-singular-attributes) (1:0..1)- brief description

## Fields

| Field Name               | Data Type      | Description                                        | Constraints / Validations                       | Keys | Indexed | Default Value     |
|--------------------------|----------------|----------------------------------------------------|-------------------------------------------------|------|---------|-------------------|
| `id`                     | INT            | Unique identifier                                  | Auto-increment (+1) from previous record's `id` | PK   | indexed | Auto-increment    |
| `created_at`             | TIMESTAMP (TZ) | Date and time of creation                          | Auto: current timestamp                         |      |         | CURRENT_TIMESTAMP |
| `updated_at`             | TIMESTAMP (TZ) | Date and time of last update                       | Auto[`update_updated_at_column`](#) trigger     |      |         | CURRENT_TIMESTAMP |
| `edition_meta_id`        | INT            | references the edition metadata                    | NOT NULL                                        | FK   | indexed |                   |
| `type`                   | `edition_type` | Type of the individual piece within an edition     | NOT NULL                                        |      |         |                   |
| `number`                 | INT            | Number (along with `type`) piece within an edition | `CHECK (number >= 0)` NOT NULL                  |      |         |                   |
| `artwork_storage_id`     | INT            | references the artwork storage location            |                                                 | FK   |         |                   |
| `singular_attributes_id` | INT            | references optional data for individual piece      |                                                 | FK   |         |                   |
| `notes`                  | TEXT           | Additional notes                                   |                                                 |      |         |                   |

## Table validations and constraints

- The check_edition_totals is a trigger function that makes sure that the `number` and `type` are within the totals specified in the `edition_meta` table.
- `UNIQUE (edition_meta_id, type, number)` ensures the their can only be one combination of `type` and `number` for each `edition_meta_id`.

## FAQ

<details>
<summary>What is the <code>type</code> field?</summary>
See [`edition_type`](#) for values.  Tracks the type of the individual piece within an edition.
</details>

<details>
<summary>What id the difference between `edition` and `edition_meta` tables?</summary>
The `edition_meta` table tracks the metadata for an entire edition, while the `edition` table holds data specific to this one copy in the edition.
</details>

<details>
<summary> What is the significance of the type and number fields?</summary>
The `type` and `number` fields are used to identify the individual piece within an edition.  For example, if an edition has 5 "printer's proofs", the `type` would be `pp` and the `number` would be a number between 1 and 5.
</details>
