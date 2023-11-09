# Exhibitions People Table

![Exhibitions People ERD](#)
The `exhibitions_people` table is a junction table that establishes a many-to-many relationship between exhibitions, people, and the roles they play within those exhibitions (such as curator, artist, etc.). This table is essential for recording the involvement of various individuals in an exhibition and their respective roles, allowing for a comprehensive understanding of the contributions to each exhibition.

## Keys

- **PRIMARY KEY**: Composite key of `exhibition_id`, `person_id`, and `role_id`

- **FOREIGN KEYS**: 
  - `exhibition_id` references [`exhibitions.id`](#) (N:1) - links to the exhibition in which a person plays a role.
  - `person_id` references [`people.id`](#) (N:1) - links to the person involved in an exhibition.
  - `role_id` references [`exhibitions_people_roles.id`](#) (N:1) - links to the role that a person plays in an exhibition.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
|------------|-----------|-------------|---------------------------|------|---------------|
| `exhibition_id` | INT | Identifier for the exhibition | NOT NULL, Foreign Key: `exhibitions.id` | PK, FK | |
| `person_id` | INT | Identifier for the person | NOT NULL, Foreign Key: `people.id` | PK, FK | |
| `role_id` | INT | Identifier for the role of the person in the exhibition | NOT NULL, Foreign Key: `exhibitions_people_roles.id` | PK, FK | |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time the record was created | | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time the record was last updated | | | CURRENT_TIMESTAMP |

## Table validations and constraints

None beyond foreign key constraints.

## Added indexes

No additional indexes beyond primary and foreign keys.

## Usage Scenarios

This table is pivotal when generating reports on exhibitions, detailing who was involved and in what capacity. It's also used when tracking the contributions of individuals across different exhibitions, which is valuable for historical records and for recognizing the work of contributors.

## FAQ

<details>
<summary>How can someone's role in an exhibition be updated?</summary>
To update a role, you would need to modify the `role_id` in the corresponding record of the `exhibitions_people` table.
</details>

<details>
<summary>Can a person have multiple roles in a single exhibition?</summary>
Yes, a person can have multiple roles in the same exhibition, which would be represented as separate records in the `exhibitions_people` table.
</details>

<details>
<summary>Is it possible to list all people involved in a particular exhibition?</summary>
Yes, by querying the `exhibitions_people` table with a specific `exhibition_id`, you can retrieve all related records showing the people and their roles in that exhibition.
</details>

## Record Lifecycle

Records are typically created in the `exhibitions_people` table when an exhibition is being organized and roles are assigned. Updates may occur if there are changes in roles or participation. Records would be deleted if an exhibition is canceled or if there is a need to remove someone's involvement retrospectively.

---

### Change log
