# Phone Numbers Table

![Phone Numbers ERD](#) 
The Phone Numbers table stores contact information for individuals and organizations. Each phone number is unique and is associated with either a person or an organization location, ensuring that there is a direct line of contact for each entity.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`people`](#) (1:N)- A phone number is associated with a person, allowing for direct contact information for that individual.
  - [`org_locations`](#) (1:N)- A phone number is associated with an organization location, providing a direct line to that specific location.

- **FOREIGN KEYS**:
  
  - `person_id` references [`people.id`](#) (1:0..1)- A phone number relates to a person, providing a means of contact.
  - `org_location_id` references [`org_locations.id`](#) (1:0..1)- A phone number relates to an organization location for contact purposes.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for each phone number record | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time when the phone number record was created | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time when the phone number record was last updated | Auto updates with current timestamp on record modification | | CURRENT_TIMESTAMP |
| `person_id` | INT | Reference to the person associated with the phone number | Optional Foreign Key: `people.id` | Foreign Key | |
| `org_location_id` | INT | Reference to the organization location associated with the phone number | Optional Foreign Key: `org_locations.id` | Foreign Key | |
| `phone_number` | VARCHAR(255) | The actual phone number | NOT NULL, UNIQUE | | |
| `phone_type` | VARCHAR(100) | The type of phone number (e.g., main, mobile, etc.) | NOT NULL | | 'main' |

## Table validations and constraints

- Ensure that each phone number is linked to either a person or an organization location, but not both.

### Added indexes

- `person_id`
- `org_location_id`

## Usage Scenarios

Typical operations on the Phone Numbers table might include querying for all phone numbers associated with a particular person or organization location, updating phone types, and adding or removing phone numbers as contact information changes.

## FAQ

<details>
<summary>How can I find all phone numbers for a specific person?</summary>
You can query the `phone_numbers` table using the `person_id` to retrieve all associated phone numbers.
</details>

<details>
<summary>Can a phone number be linked to both a person and an organization location?</summary>
No, a phone number must be associated with either a person or an organization location, not both.
</details>

<details>
<summary>What happens to the phone numbers when a person or organization location is removed?</summary>
Typically, the associated phone numbers would be deleted or archived, depending on the data retention policy of the studio.
</details>

## Record Lifecycle

A phone number record is typically added when a new contact is established. It is updated when there are changes to the phone number or type, and it is deleted when the associated person or organization no longer requires the phone number.

---

### Change log
