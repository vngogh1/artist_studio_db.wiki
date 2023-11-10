# Artwork - Medium Table

![artwork-medium ERD](assets/erd_images/artwork_medium_erd.png)  
The `artwork_medium` table is a join table between the [`artwork`](101-artwork.md) and [`mediums`](102-mediums.md) tables. It associates an artwork with a medium used to create them. It also provides a field to indicate if the medium is the primary medium for the artwork.

## Keys

- **PRIMARY KEY** is not referenced in any other table and is a composite of:
  - `artwork_id`
  - `medium_id`

- **FOREIGN KEYs**:
  - `artwork_id` references [`artwork.id`](101-artwork.md) (1:N)- related artwork
  - `medium_id` references [`mediums.id`](102-mediums.md) (1:N)- related medium

## Fields

| Field Name   | Data Type      | Description                                                   | Constraints / Validations | Keys   | INDEXED | Default Value     |
|--------------|----------------|---------------------------------------------------------------|---------------------------|--------|---------|-------------------|
| `artwork_id` | INT            | Reference to artwork                                          | NOT NULL                  | FK, PK | Indexed |                   |
| `medium_id`  | INT            | Reference to medium                                           | NOT NULL                  | FK, PK | Indexed |                   |
| `created_at` | TIMESTAMP (TZ) | Date and time of creation                                     |                           |        |         | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP (TZ) | Date and time of last update                                  | TIMESTAMP on update       |        |         | CURRENT_TIMESTAMP |
| `is_primary` | BOOLEAN        | Indicates if the medium is the primary medium for the artwork | NOT NULL                  |        |         | `FALSE`           |

## Table validations and constraints

- none

## FAQ

<details>
<summary>What does the boolean `is_primary` indicate?</summary>
The `is_primary` field indicates if the medium is the primary medium for the artwork. This is used to indicate the medium that is most prominent in the artwork. When the artwork is displayed, the primary medium is the one that is listed first.
</details>

<details>
<summary>Can an artwork have more than one primary medium?</summary>
It is possible to have more than one primary medium, but it is not recommended.  If an artwork has more than one primary medium, the mediums will be listed in the order they are entered in the `artwork_medium` table.
</details>
