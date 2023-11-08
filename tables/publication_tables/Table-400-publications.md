# Publications Table

![Publications ERD](#) 
The `publications` table stores records of various types of publications such as books, articles, videos, etc., that are related to the artist's work. It includes metadata about each publication, like title, publication date, page count, and bibliographic inclusions.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`publications_people`](#) (1:N) - Links a publication to people involved, with roles defined in a separate table.
  - [`publications_organizations`](#) (1:N) - Associates a publication with organizations, with roles defined in a separate table.
  - [`publications_exhibitions`](#) (1:N) - Connects publications to exhibitions, describing the nature of the relationship, such as catalog or review.
  - [`publications_artworks`](#) (1:N) - Relates publications to artworks, possibly including page numbers where the artworks are mentioned.

- **FOREIGN KEYS**:
  - None

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for each publication | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time the publication record was created | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time the publication record was last updated | Auto updates with current timestamp | | CURRENT_TIMESTAMP |
| `title` | VARCHAR(255) | Title of the publication | NOT NULL | | |
| `pub_date` | DATE | Publication date | NOT NULL | | |
| `pages` | VARCHAR(20) | Number of pages or page range | | | |
| `include_short_bib` | BOOLEAN | Flag to include a short bibliography | NOT NULL | | TRUE |
| `include_full_bib` | BOOLEAN | Flag to include a full bibliography | NOT NULL | | TRUE |
| `url` | VARCHAR(255) | URL where the publication can be accessed | | | |
| `pub_type` | publication_type | Type of the publication | NOT NULL | | 'book' |
| `description` | TEXT | A brief description of the publication | | | |

## Table validations and constraints

- None.

### Added indexes
- No additional indexes beyond primary and foreign keys.

## Usage Scenarios
Typical operations on the `publications` table include inserting new publication records, updating existing records with new information, and retrieving publication details for reporting or reference purposes.

## FAQ
<details>
<summary>What types of publications are supported?</summary>
The `publications` table supports several types of publications including books, audio, video, articles, and others as defined in the `publication_type` enum.
</details>

<details>
<summary>How are publications linked to other entities like people or exhibitions?</summary>
Publications are linked to people through the `publications_people` table and to exhibitions through the `publications_exhibitions` table, each with its own set of roles and types to describe the relationship.
</details>

<details>
<summary>Can a publication be updated after it is created?</summary>
Yes, publication records can be updated. The `updated_at` timestamp will automatically record the time of the latest update.
</details>

## Record Lifecycle

A publication record is typically created when a new work is published or acquired by the studio. It is updated when there is new information about the publication, such as a new edition or format. A publication record may be deleted if it was entered erroneously or is no longer relevant.

---

### Change log
<!-- Any changes to the table structure or constraints will be listed here with dates and descriptions. -->
