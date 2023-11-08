# Exhibitions Artworks Table

![Exhibitions Artworks ERD](#) 
The `exhibitions_artworks` table serves as a junction between exhibitions and artworks. It records which artworks are displayed in which exhibitions. This is a many-to-many relationship as each exhibition can display multiple artworks, and each artwork can be part of multiple exhibitions.

## Keys

- **PRIMARY KEY**: Composite key of `exhibition_id` and `artwork_id`

- **FOREIGN KEYS**: 
  - `exhibition_id` references [`exhibitions.id`](#) (N:1)- connects an artwork to an exhibition.
  - `artwork_id` references [`artwork.id`](#) (N:1)- associates the artwork with the exhibition it is part of.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
|------------|-----------|-------------|---------------------------|------|---------------|
| `exhibition_id` | INT | Reference to the exhibition | Foreign Key: `exhibitions.id` | PK, FK | |
| `artwork_id` | INT | Reference to the artwork | Foreign Key: `artwork.id` | PK, FK | |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger | | CURRENT_TIMESTAMP |

## Table validations and constraints

- Composite Primary Key: The combination of `exhibition_id` and `artwork_id` must be unique across the table.

## Added indexes

No additional indexes beyond primary and foreign keys.

## Usage Scenarios

This table is primarily used to associate artworks with exhibitions. Common operations include inserting a new relationship when an artwork is added to an exhibition, updating the relationship if there are changes in the exhibition details or artwork, and deleting the relationship if an artwork is removed from an exhibition.

## FAQ

<details>
<summary>Can an artwork be part of multiple exhibitions?</summary>
Yes, an artwork can appear in multiple exhibitions over time, which is reflected by having multiple entries in this table.
</details>

<details>
<summary>What happens to the entries in this table if an exhibition or an artwork is deleted?</summary>
If an exhibition or artwork is deleted, the corresponding entries in this table should also be removed to maintain referential integrity.
</details>

<details>
<summary>How are new exhibition-artwork relationships added?</summary>
New relationships are added by inserting records with the `exhibition_id` and `artwork_id` corresponding to the existing exhibition and artwork records.
</details>

## Record Lifecycle

Records in the `exhibitions_artworks` table are created when an artwork is confirmed to be part of an exhibition. These records are updated if there's any change in the exhibition or artwork details that affect the association. Records are deleted when an artwork is no longer part of an exhibition or when an exhibition is concluded and its records are being archived or cleaned up.

---

### Change log
