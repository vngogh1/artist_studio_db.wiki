# People Table

![People ERD](#)

`people` is a simple but widely referenced table that stores a person's first and last name along with a unique id. It is referenced throughout the database to establish ownership of artworks, collaboration on exhibitions, authorship in publications, among various other relationships.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`people_organizations`](#) (N:M)- This table references `people` to define roles that individuals hold within different organizations.
  - [`phone_numbers`](#) (1:N)- The `phone_numbers` table holds references to `people` to store their contact numbers.
  - [`emails`](#) (1:N)- The `emails` table references `people` to store their email addresses.
  - [`addresses`](#) (1:N)- The `addresses` table references `people` to store their physical addresses.
  - [`artwork_models`](#) (N:M)- This table references `people` to associate them as models for artworks.
  - [`exhibitions_people`](#) (N:M)- This table connects `people` with exhibitions, detailing the roles they played.
  - [`publications_people`](#) (N:M)- This table links `people` with publications and the roles they played within those publications.
  - [`artwork_location`](#) (N:M)- This table references `people` to associate them with the locations of artworks.

- **FOREIGN KEYS**:
  - None

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for each person | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time the person's record was created | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time the person's record was last updated | Auto updates with [`update_updated_at_column`](#) trigger | | CURRENT_TIMESTAMP |
| `first_name` | VARCHAR(100) | First name of the person | NOT NULL | | |
| `last_name` | VARCHAR(100) | Last name of the person | NOT NULL | | |

## Table validations and constraints

- There are no additional table-level constraints or validations for the `people` table beyond the default values and the NOT NULL constraints on the `first_name` and `last_name` fields.

### Added indexes
No additional indexes beyond primary and foreign keys.

## Usage Scenarios
Typical operations on the `people` table would include inserting new records when a new individual is associated with the studio, updating existing records when a person's information changes, and querying the table to retrieve information about individuals for reports or contact purposes.

## FAQ
<details>
<summary>How do I add a new person to the database?</summary>
You can add a new person by inserting a record into the `people` table with the `first_name` and `last_name` fields.
</details>

<details>
<summary>Can a person be deleted from the database?</summary>
A person can be deleted from the database if they are no longer associated with the studio. However, you must ensure that there are no dependent records in other tables that reference the person's `id`.
</details>

<details>
<summary>How are updates handled for a person's details?</summary>
Updates to a person's details are handled by modifying the respective fields in the `people` table. The `updated_at` timestamp will automatically record the time of the update.
</details>

## Record Lifecycle
A record in the `people` table is typically added when a new individual is associated with the studio. The record is updated as needed to reflect any changes in the person's name or contact information. If a person is no longer associated with the studio and there are no dependencies, the record can be deleted. Otherwise, the record remains in the database to maintain historical integrity.

---

### Change log
