# emails Table

![emails ERD](#) 
The `emails` table is responsible for storing email addresses that are related to either people or organizations. Each record in this table represents a unique email address associated with a single person or organization location. The table enforces that an email must be associated with either a person or an organization location, but not both.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
- None

- **FOREIGN KEYS**:
- `person_id` references [`people.id`](#) (1:0..1)- An email can be associated with a person, linking to the `people` table.
- `org_location_id` references [`org_locations.id`](#) (1:0..1)- An email can be linked to an organization location, indicating where the email is used within organizational context.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for each email | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time the email record was created | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time the email record was last updated | Auto updates with [`update_updated_at_column`](#) trigger | | CURRENT_TIMESTAMP |
| `person_id` | INT | ID of the person associated with the email | Optional Foreign Key: `people.id` | FK | |
| `org_location_id` | INT | ID of the organization location associated with the email | Optional Foreign Key: `org_locations.id` | FK | |
| `email` | VARCHAR(255) | The email address | NOT NULL, UNIQUE | | |
| `email_type` | VARCHAR(100) | Type of the email like 'main', 'work', etc. | NOT NULL | | 'main' |

## Table validations and constraints

- An email record must be associated with either a person or an organization location, but not both.

```sql
CHECK (
  (CASE WHEN org_location_id IS NOT NULL THEN 1 ELSE 0 END) +
  (CASE WHEN person_id IS NOT NULL THEN 1 ELSE 0 END) = 1
)
```

### Added indexes

- `person_id`
- `org_location_id`

## Usage Scenarios

- Inserting a new email for a person or organization.
- Updating an email address or type.
- Querying for all emails associated with a particular person or organization.

## FAQ

<details>
<summary>Can an email be associated with both a person and an organization location?</summary>
No, an email must be linked to either a person or an organization location, but not both.
</details>

<details>
<summary>How are emails uniquely identified in the system?</summary>
Each email has a unique `id` and the `email` field itself is also required to be unique.
</details>

<details>
<summary>Is it mandatory to specify an email type when adding a new email?</summary>
Yes, the email type is mandatory and if not specified, it defaults to 'main'.
</details>

## Record Lifecycle

- **Creation**: A new email record is created with a unique `email` and associated with either a `person_id` or `org_location_id`. 
- **Update**: The `email` or `email_type` can be updated as needed. The `updated_at` timestamp is automatically updated on each change.
- **Deletion**: When an email is no longer required, the record can be deleted. Care must be taken if the email is associated with transactions or historical records.

---

### Change log
<!-- Record of significant changes to the table schema -->
