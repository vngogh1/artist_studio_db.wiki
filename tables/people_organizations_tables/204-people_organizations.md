# People_Organizations Table

![People_Organizations ERD](#) 
The `people_organizations` table creates a many-to-many relationship between `people` and `organizations` through `org_location_id`. It records the roles that individuals have within various organization locations.

## Keys

- **PRIMARY KEY**: `people_id`, `org_location_id` referenced in tables
  - None

- **FOREIGN KEYS**: 
  - `people_id` references [`people.id`](#) (1:N)- This foreign key relationship connects a person to their organizational roles.
  - `org_location_id` references [`org_locations.id`](#) (1:N)- This foreign key relationship associates an organization location with the roles of different people within it.

## Fields

| Field Name       | Data Type                   | Description                          | Constraints / Validations       | Keys         | Default Value     |
|------------------|-----------------------------|--------------------------------------|--------------------------------|--------------|-------------------|
| `people_id`      | INT                         | Reference to a person                | NOT NULL                        | PK, FK       |                   |
| `org_location_id`| INT                         | Reference to an organization location| NOT NULL                        | PK, FK       |                   |
| `created_at`     | TIMESTAMP WITH TIME ZONE    | Date and time of creation            | Auto: current timestamp         |              | CURRENT_TIMESTAMP |
| `updated_at`     | TIMESTAMP WITH TIME ZONE    | Date and time of last update         | Auto updates with [`update_updated_at_column`](#) trigger | | CURRENT_TIMESTAMP |
| `role`           | VARCHAR (100)               | The role of the person in the organization | NOT NULL               |              |                   |

## Table validations and constraints

- The primary key is a composite of `people_id` and `org_location_id`, ensuring unique combinations of people and their roles in various organization locations.

### Added indexes
- No additional indexes beyond primary and foreign keys

## Usage Scenarios
- Inserting a new role for a person within an organization.
- Updating the role of a person in an organization.
- Deleting a role if it no longer exists or if there's a need to remove the person's association with the organization.

## FAQ
<details>
<summary>How do I add a new role for a person to an organization?</summary>
Insert a new record with the person's `people_id`, the `org_location_id`, and the `role` they will occupy.
</details>

<details>
<summary>Can a person have multiple roles in the same organization?</summary>
Yes, a person can have multiple roles, but each role needs to be associated with a different `org_location_id`.
</details>

<details>
<summary>How do we handle role changes for a person within an organization?</summary>
Update the `role` field for the relevant `people_id` and `org_location_id` combination.
</details>

## Record Lifecycle
- **Creation**: A record is created when a person takes on a role within an organization location.
- **Update**: A record is updated if the role of the person changes within the organization.
- **Deletion**: A record is deleted if a person's role within the organization is removed or if the person is no longer associated with the organization.

---

### Change log

