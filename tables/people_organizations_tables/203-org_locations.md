# org_locations Table

![org_locations ERD](#)

The `org_locations` table stores information about various organizational locations related to an art studio. This includes the physical addresses where organizations operate or have a presence. This table plays a critical role in linking organizations to their multiple locations, exhibitions, and artwork locations.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
- [`exhibitions_organizations`](#) (N:1)- This table references `org_locations` to track different locations where an exhibition can take place.
- [`artwork_location`](#) (N:1)- This table references `org_locations` to keep track of the current and past locations of an artwork or an edition.
- [`phone_numbers`](#) (N:1)- This table references `org_locations` to associate phone numbers with organization locations.
- [`emails`](#) (N:1)- This table references `org_locations` to link email addresses with organization locations.
- [`addresses`](#) (N:1)- This table references `org_locations` to connect physical addresses with organization locations.

- **FOREIGN KEYS**: 
- `organization_id` references [`organizations.id`](#) (N:1)- This foreign key establishes a many-to-one relationship between `org_locations` and `organizations`, connecting each location to its respective organization.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
|------------|-----------|-------------|---------------------------|------|---------------|
| `id` | INT | Unique identifier for the organization location | Auto-increment | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Timestamp when the record was created | | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Timestamp when the record was last updated | | | CURRENT_TIMESTAMP |
| `organization_id` | INT | The identifier for the organization to which the location belongs | NOT NULL, Foreign Key: `organizations.id` | Foreign Key | |
| `name` | VARCHAR(255) | The name of the location; defaults to the name of the organization if left blank | | | |


## Table validations and constraints

- There are no additional table-level constraints beyond foreign keys.

### Added indexes
- `idx_organization_id` on `organization_id`

## Usage Scenarios
- To find all locations associated with a specific organization.
- To update location details when an organization expands or relocates.
- To retrieve location names for organizing exhibitions and artwork displays.

## FAQ
<details>
<summary>What happens if the `name` field is left blank?</summary>
If the `name` field is left blank, the name of the organization from the `organizations` table will be used.
</details>

<details>
<summary>Can a location be associated with multiple organizations?</summary>
No, each `org_location` is associated with exactly one organization through the `organization_id` foreign key.
</details>

<details>
<summary>How are organization locations used in relation to exhibitions?</summary>
Organization locations are used to track the various places where an exhibition is displayed. This is managed by the `exhibitions_organizations` table, which references `org_locations`.
</details>

## Record Lifecycle
- **Creation**: A new record is added when an organization acquires a new location or needs to register an existing location in the database.
- **Update**: Records are updated when there are changes to the location's details, such as a name change or when the organization information is updated.
- **Deletion**: A record is deleted if an organization location is no longer in use or relevant to the studio's operations.

---

### Change log
