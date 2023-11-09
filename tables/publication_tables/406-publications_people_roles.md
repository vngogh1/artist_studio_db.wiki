# Publications People Roles Table

![Publications People Roles ERD](#)
This table stores the different roles that people can have in relation to publications. It includes a description of each role. Roles might include positions such as author, editor, contributor, etc., and are referenced by the `publications_people` table to define the relationship between people and publications.

## Keys

- **PRIMARY KEY**: `id` - This field is the unique identifier for each role and is not referenced in any other table as a foreign key, indicating a "None" scenario for foreign key references.

- **FOREIGN KEYS**: None

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for the role | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time the role record was created | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time the role record was last updated | Auto updates with current timestamp upon row update | | CURRENT_TIMESTAMP |
| `role` | VARCHAR(100) | The name of the role | NOT NULL | | |
| `description` | TEXT | Detailed description of the role |  | | |

## Table validations and constraints

- The `role` field must be unique and not null to ensure that each role is clearly defined and distinguishable from others.

### Added indexes

No additional indexes beyond primary and foreign keys.

## Usage Scenarios

Typically, a new role is added to this table when a new type of relationship between people and publications is identified. This role can then be assigned to individuals in the `publications_people` table.

## FAQ

<details>
<summary>How do I add a new role?</summary>
Insert a new record into the `publications_people_roles` table with the `role` and `description` defined.
</details>

<details>
<summary>Can a role be assigned to multiple people?</summary>
Yes, roles are designed to be reusable and can be associated with multiple people through the `publications_people` table.
</details>

<details>
<summary>What happens if a role needs to be updated?</summary>
You can update the role by modifying the `role` and `description` fields in this table, which will then apply to all linked records in `publications_people`.
</details>

## Record Lifecycle

A record in the `publications_people_roles` table is created when a new role is identified. It can be updated when changes to the role definition are required. If a role is no longer in use, it may be deleted, assuming there are no dependencies in the `publications_people` table.

---

### Change log