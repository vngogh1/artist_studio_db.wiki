# Exhibitions Organizations Table

![Exhibitions Organizations ERD](#)
The `exhibitions_organizations` table links organizations and exhibitions, particularly useful for managing multi-venue traveling exhibitions. This table tracks the venues where exhibitions are held, along with the opening and closing dates for each exhibition at each venue, and specifies a primary organization for each exhibition if needed.

## Keys

- **PRIMARY KEY**: Composite key of `exhibition_id` and `org_location_id`

- **FOREIGN KEYS**:
  - `exhibition_id` references [`exhibitions.id`](#) (N:1) - identifies the exhibition associated with an organization.
  - `org_location_id` references [`org_locations.id`](#) (N:1) - identifies the organization location hosting an exhibition.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
|------------|-----------|-------------|---------------------------|------|---------------|
| `exhibition_id` | INT | Reference to the exhibition | NOT NULL, Foreign Key: `exhibitions.id` | PK, FK | |
| `org_location_id` | INT | Reference to the organization's location | NOT NULL, Foreign Key: `org_locations.id` | PK, FK | |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | | | CURRENT_TIMESTAMP |
| `opening_date` | DATE | Date when the exhibition opens at the organization | NOT NULL | | |
| `closing_date` | DATE | Date when the exhibition closes at the organization | CHECK (closing_date >= opening_date) | | |
| `is_primary` | BOOLEAN | Indicates if this is the primary organization for the exhibition | NOT NULL | | FALSE |

## Table validations and constraints

- Check Constraint: The `closing_date` must be greater than or equal to the `opening_date`.

## Added indexes

No additional indexes beyond primary and foreign keys.

## Usage Scenarios

This table is used to set up and manage exhibitions that may travel between different organization locations. It is also essential for generating schedules for the exhibitions, determining their duration at each venue, and specifying the main organization for each exhibition.

## FAQ

<details>
<summary>Can an exhibition be associated with multiple organizations?</summary>
Yes, exhibitions can be linked to multiple organization locations, allowing for the tracking of traveling exhibitions.
</details>

<details>
<summary>What is the significance of the primary organization field?</summary>
The `is_primary` field denotes the main or initial location for an exhibition, which could be relevant for administrative or promotional reasons.
</details>

<details>
<summary>How is the exhibition schedule managed for each location?</summary>
The `opening_date` and `closing_date` fields manage the schedule, ensuring that the exhibition cannot close before it opens.
</details>

## Record Lifecycle

Records in the `exhibitions_organizations` table are created when an exhibition is scheduled at an organization location. These records are updated when there are changes to the exhibition schedule. If an exhibition is no longer scheduled to take place at a location or the exhibition has concluded, the record can be deleted.

---

### Change log
