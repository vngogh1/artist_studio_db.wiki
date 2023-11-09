# Publications Exhibitions Table

![Publications Exhibitions ERD](#) 
The `publications_exhibitions` table captures the relationships between publications and exhibitions. This includes identifying what type of publication is associated with an exhibition, such as a catalog, review, or other. It is a junction table in a many-to-many relationship, connecting publications to their respective exhibitions and vice versa.

## Keys

- **PRIMARY KEY**: `publication_id`, `exhibition_id` referenced in tables
- None - The composite key is not referenced by any other tables as a foreign key.

- **FOREIGN KEYS**:
- `publication_id` references [`publications.id`](#) (1:N)- Connects a publication to multiple exhibition associations.
- `exhibition_id` references [`exhibitions.id`](#) (1:N)- Connects an exhibition to multiple publication associations.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| --- | --- | --- | --- | --- | --- |
| `publication_id` | INT | Identifier for the publication | NOT NULL | PK, FK | |
| `exhibition_id` | INT | Identifier for the exhibition | NOT NULL | PK, FK | |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | | | CURRENT_TIMESTAMP |
| `type` | pub_ex_type | Type of the publication-exhibition relationship | NOT NULL | | 'catalog' |

## Table validations and constraints

- No additional table-level validations or constraints.

### Added indexes

- No additional indexes beyond primary and foreign keys.

## Usage Scenarios

- Inserting a new relationship when a publication covers an exhibition.
- Updating the relationship type if the nature of the coverage changes.
- Deleting a relationship if a publication is no longer relevant to an exhibition.

## FAQ

<details>
<summary>What types of relationships can exist between publications and exhibitions?</summary>
The types include 'catalog', 'review', or 'other', which are defined in the `pub_ex_type` ENUM.
</details>

<details>
<summary>Can a publication be related to multiple exhibitions?</summary>
Yes, a publication can be associated with multiple exhibitions through separate records in this table.
</details>

<details>
<summary>Can an exhibition have multiple publications?</summary>
Yes, an exhibition can have multiple publications related to it, each represented by a separate record.
</details>

## Record Lifecycle

- Records are generally added when a publication makes a reference to an exhibition.
- Updates occur when there is a change in the nature of the relationship or in the referencing details.
- Deletion of a record is performed when a publication is no longer associated with an exhibition.

---

### Change log
