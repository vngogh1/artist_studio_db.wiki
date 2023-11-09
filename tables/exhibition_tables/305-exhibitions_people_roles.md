# exhibitions_people_roles Table

![exhibitions_people_roles ERD](#) 
This table holds the names of roles that people can assume in exhibitions, such as curator, artist, etc. It provides a lookup for roles that are used in association with people and exhibitions to describe the capacity in which individuals were involved.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`exhibitions_people`](#) (N:1) - This table references `exhibitions_people_roles` to denote the role played by a person in an exhibition.

- **FOREIGN KEYS**: 
  - None

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
|------------|-----------|-------------|---------------------------|------|---------------|
| `id` | INT | Unique identifier | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger | | CURRENT_TIMESTAMP |
| `role` | VARCHAR(100) | Name of the role | NOT NULL | | |
| `description` | TEXT | Description of the role | | | |

## Table validations and constraints

- There are no additional table-level constraints beyond the default values and not null constraints specified in the fields section.

## Added indexes

- No additional indexes beyond primary and foreign keys.

## Usage Scenarios
<!-- A quick section or examples that show typical queries or operations involving the table. -->

## FAQ
<details>
<summary>How is this table related to people and exhibitions?</summary>
The `exhibitions_people_roles` table is used to reference the specific roles people have in exhibitions, such as being an artist or a curator. It is linked to the `exhibitions_people` table, which records the many-to-many relationships between people, their roles, and exhibitions.
</details>

<details>
<summary>Can a role be associated with multiple people and exhibitions?</summary>
Yes, a single role can be associated with multiple people across different exhibitions. The actual assignments are stored in the `exhibitions_people` table.
</details>

<details>
<summary>What happens if a role needs to be updated or deleted?</summary>
Updates to a role should be done with caution, as it could affect multiple records in the `exhibitions_people` table. Deletion of a role should only be done if it is not referenced by any existing exhibition-person association.
</details>

## Record Lifecycle

Records in the `exhibitions_people_roles` table are typically created when a new role is identified that isn't already captured. The records are updated when there is a need to modify the role's description. Deletion of records should be done cautiously, ensuring no exhibition-person links are broken.

---

### Change log
