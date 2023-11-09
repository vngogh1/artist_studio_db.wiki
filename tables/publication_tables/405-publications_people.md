# publications_people Table

![publications_people ERD](#)
The `publications_people` table establishes a many-to-many relationship between `publications`, `people`, and `publications_people_roles`, defining the roles people have in relation to specific publications.

## Keys

- **PRIMARY KEY**: `publication_id`, `person_id`, `role_id` - Composite primary key referenced in no other tables.

- **FOREIGN KEYS**:
  - `publication_id` references [`publications.id`](#) (N:1) - This FK links a publication to a person with a specific role.
  - `person_id` references [`people.id`](#) (N:1) - This FK links a person to a publication where they fulfill a specific role.
  - `role_id` references [`publications_people_roles.id`](#) (N:1) - This FK associates the role that a person has in the context of a publication.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `publication_id` | INT | Identifier for the publication | NOT NULL | FK | |
| `person_id` | INT | Identifier for the person | NOT NULL | FK | |
| `role_id` | INT | Identifier for the role of the person in the publication | NOT NULL | FK | |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | | | CURRENT_TIMESTAMP |

## Table validations and constraints

- No additional table-level constraints beyond primary and foreign keys.

### Added indexes

- No additional indexes beyond primary and foreign keys.

## Usage Scenarios

Typical operations involving the `publications_people` table might include querying to find all people associated with a particular publication, or all publications a person has contributed to in a certain role.

## FAQ

<details>
<summary>How can I find all publications a person has contributed to?</summary>
You can perform a JOIN query between `publications_people`, `publications`, and `people` based on `person_id` to retrieve all related publication records.
</details>

<details>
<summary>Can a person have multiple roles in the same publication?</summary>
Yes, since the primary key is a composite of `publication_id`, `person_id`, and `role_id`, a person can have multiple distinct roles in the same publication.
</details>

<details>
<summary>How do I add a new role to a person for a publication?</summary>
Insert a new record in the `publications_people` table with the `person_id`, `publication_id`, and the new `role_id`.
</details>

## Record Lifecycle

Records in the `publications_people` table are typically added when a person is assigned a role in a publication. They are updated when there are changes to the role or the relationship between the person and the publication. Records are deleted when a person's role in a publication is no longer applicable or has been erroneously added.

---

### Change log
