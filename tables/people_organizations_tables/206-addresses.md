# Addresses Table

![Addresses ERD](#)

The `addresses` table is designed to store postal addresses for individuals (`people`) and organization locations (`org_locations`). Each record represents a unique address entry that can be tied to either a person or an organization location but not both. The structure of the table ensures that an address must be linked to one entity at a time through a check constraint.

## Keys

- **PRIMARY KEY**: `id` - This key is not referenced in any other table as a foreign key (None).

- **FOREIGN KEYS**:

  - `person_id` references [`people.id`](#) (1:0..1)- This foreign key establishes a relationship between an address and a person, where each address is used by zero or one person.
  - `org_location_id` references [`org_locations.id`](#) (1:0..1)- This foreign key links an address to an organization location, indicating where the organization is situated.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
|---|---|---|---|---|---|
| `id` | INT | Unique identifier for the address record | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with current timestamp | | CURRENT_TIMESTAMP |
| `person_id` | INT | Foreign key to people table | Optional Foreign Key: `people.id` | Foreign Key | |
| `org_location_id` | INT | Foreign key to org_locations table | Optional Foreign Key: `org_locations.id` | Foreign Key | |
| `address_type` | VARCHAR(100) | Type of address | NOT NULL | | 'main' |
| `line_1` | VARCHAR(255) | First line of the address | NOT NULL | | |
| `line_2` | VARCHAR(255) | Second line of the address (optional) | | | |
| `city` | VARCHAR(255) | City of the address | NOT NULL | | |
| `prov_state` | VARCHAR(255) | Province or state of the address | NOT NULL | | |
| `postal_zip` | VARCHAR(255) | Postal or ZIP code of the address | NOT NULL | | |
| `country` | VARCHAR(255) | Country of the address | NOT NULL | | |
| `notes` | TEXT | Additional notes about the address | | | |

## Table validations and constraints

- Ensure that an address is linked to either a person or an organization location but not both:
The table has a CHECK constraint to ensure that either `org_location_id` or `person_id` is set, but not both.

### Added indexes

- `idx_addresses_person_id` on `person_id`
- `idx_addresses_org_location_id` on `org_location_id`

## Usage Scenarios

Typical operations involving the `addresses` table might include:

- Inserting a new address when a person or an organization location is added to the database.
- Updating an address when an individual moves or an organization location changes.
- Deleting an address if it is no longer in use or the related person/organization is removed from the database.

## FAQ

<details>
<summary>How do you ensure an address is associated with only a person or an organization location?</summary>
The table uses a CHECK constraint to ensure that only one of `person_id` or `org_location_id` is non-null for any given record.
</details>

<details>
<summary>Can an address be shared between a person and an organization?</summary>
No, an address is unique to either a person or an organization location in this schema.
</details>

<details>
<summary>How are address types used in this table?</summary>
The `address_type` field is used to specify the kind of address, with 'main' as the default value indicating the primary address.
</details>

## Record Lifecycle

- **Creation**: A new record is added with either a `person_id` or `org_location_id`, along with the address details. The `created_at` field is auto-populated with the current timestamp.
- **Update**: An existing record is updated when address details change, which auto-updates the `updated_at` field.
- **Deletion**: A record is removed from the table when the associated person or organization no longer requires the address.

---

### Change log

