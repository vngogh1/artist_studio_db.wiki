# Artwork - Medium Table

![artwork-medium ERD](assets/erd_images/artwork_medium_erd.png)  
The `artwork_medium` table is a join table between the [`artwork`](101-artwork.md) and [`mediums`](102-mediums.md) tables. It is used to associate artworks with the mediums used to create them. It also provides a field to indicate if the medium is the primary medium for the artwork.

## Keys

- **PRIMARY KEY** is not referenced in any other table and is a composite of:
  - `artwork_id`
  - `medium_id`

- **FOREIGN KEYs**:
  - `artwork_id` references [`artwork.id`](101-artwork.md) (1:N)- related artwork
  - `medium_id` references [`mediums.id`](102-mediums.md) (1:N)- related medium

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `artwork_id` | INT | Foreign key referencing the artwork | NOT NULL | Foreign Key, Part of Composite Primary Key |  |
| `medium_id` | INT | Foreign key referencing the medium | NOT NULL | Foreign Key, Part of Composite Primary Key |  |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation |  |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) |  | CURRENT_TIMESTAMP |
| `is_primary` | BOOLEAN | Indicates if the medium is the primary medium for the artwork | NOT NULL |  | `FALSE` |

## Table validations and constraints

- none

### Added indexes

- artwork_id
- medium_id

## Usage Scenarios

This table is used to link artworks to the mediums used to create them. It can be used to query for all artworks that use a particular medium or to find the medium used by a particular artwork. Additionally, the `is_primary` field can be used to indicate the primary medium used in an artwork.

## FAQ

<details>
<summary>What does the boolean `is_primary` indicate?</summary>
The `is_primary` field indicates if the medium is the primary medium for the artwork. This is used to indicate the medium that is most prominent in the artwork. When the artwork is displayed, the primary medium is the one that is listed first.
</details>

<details>
<summary>Can an artwork have more than one primary medium?</summary>
Do so judiciously.  It is possible to have more than one primary medium, but it is not recommended.  If an artwork has more than one primary medium, the mediums will be listed in the order they are entered in the `artwork_medium` table.
</details>

## Record Lifecycle

- **Create:** When an artwork is produced using a specific medium, a record is created in the `artwork_medium` table to establish the relationship between the artwork and the medium. The `is_primary` field is set to indicate whether the medium is the primary one used in the artwork.

- **Read:** To understand the materials used in an artwork, queries are performed against the `artwork_medium` table using `artwork_id` and `medium_id`. This facilitates insights into the mediums applied to each artwork and identifies primary mediums.

- **Update:** The relationship between an artwork and a medium may change (for example, a different medium may become the primary one used). In such cases, the record in the `artwork_medium` table is updated, which includes changing the `is_primary` status and updating the `updated_at` timestamp.

- **Delete:** If a particular medium is no longer associated with an artwork, perhaps due to a reassessment of the materials used, the corresponding record in the `artwork_medium` table is deleted. This action should be performed with caution to avoid disrupting the historical data on the artwork's composition.

Managing these records with precision ensures that the database accurately reflects the materials and techniques associated with each artwork in the studio's collection.

### Change log
