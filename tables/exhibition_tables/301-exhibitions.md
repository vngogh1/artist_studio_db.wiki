# Exhibitions Table

![Exhibitions ERD](#) 
The `exhibitions` table holds information about various art exhibitions. It includes details such as the title, type of exhibition, and whether to include bibliographic references in short or full format.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`exhibitions_artworks`](#) (1:N) - Relates exhibitions to the artworks displayed.
  - [`exhibitions_organizations`](#) (1:N) - Connects exhibitions to the organizations and locations.
  - [`exhibitions_people`](#) (1:N) - Associates exhibitions with people and their roles in the exhibition.

- **FOREIGN KEYS**: None

## Fields

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
|------------|-----------|-------------|---------------------------|------|---------------|
| `id` | INT | Unique identifier | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger | | CURRENT_TIMESTAMP |
| `title` | VARCHAR(255) | Title of the exhibition | NOT NULL | | |
| `type` | exhibition_type | Type of the exhibition (solo, group, etc.) | NOT NULL | | 'group' |
| `include_short_bib` | BOOLEAN | Indicates if a short bibliography is included | NOT NULL | | TRUE |
| `include_full_bib` | BOOLEAN | Indicates if a full bibliography is included | NOT NULL | | TRUE |

## Table validations and constraints

There are no additional table-level constraints beyond what is indicated in the fields section.

## Added indexes

No additional indexes beyond primary and foreign keys

## Usage Scenarios

Typical operations involving the `exhibitions` table include inserting new exhibition records, updating existing ones with new information, and querying the table to retrieve exhibition details for various reports and displays.

## FAQ

<details>
<summary>What types of exhibitions can be recorded in this table?</summary>
The table supports recording various types of exhibitions including solo, group, benefit, auction, and others.
</details>

<details>
<summary>How is the exhibition type represented in the database?</summary>
The exhibition type is stored as an enum with predefined values for different types of exhibitions.
</details>

<details>
<summary>Can an exhibition have multiple types?</summary>
No, each exhibition record can only have one type assigned to it.
</details>

## Record Lifecycle

A new exhibition record is typically created when an exhibition is being planned. The record is then updated as details are finalized and changes are made. The record may also be referenced by other tables that track artworks and roles associated with the exhibition. Deletion of exhibition records should be handled with care, considering the potential impact on related tables.

---

### Change log
