# Publications_Artworks Table

![Publications_Artworks ERD](#)

This table is designed to create a many-to-many relationship between publications and artworks. It records the instances where an artwork is included in a publication, detailing the specific pages on which the artwork is featured.

## Keys

- **PRIMARY KEY**: `artwork_id`, `publication_id` - Composite key referencing `artwork` and `publications` tables.

- **FOREIGN KEYS**:
  - `artwork_id` references [`artwork.id`](#) (N:1)- Connects an artwork to its appearance in one or more publications.
  - `publication_id` references [`publications.id`](#) (N:1)- Connects a publication to the artworks featured within it.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| --- | --- | --- | --- | --- | --- |
| `artwork_id` | INT | Foreign key to artwork table | Must reference an existing `artwork.id` | PK, FK | |
| `publication_id` | INT | Foreign key to publications table | Must reference an existing `publications.id` | PK, FK | |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with `update_updated_at_column` trigger | | CURRENT_TIMESTAMP |
| `page_number` | INT | Page number where the artwork is featured | | | |

## Table validations and constraints

- Composite primary key ensures that each artwork is associated with a publication only once per page number.

### Added indexes

No additional indexes beyond primary and foreign keys.

## Usage Scenarios

Typical operations may include querying which artworks are included in a specific publication, adding new artwork-publication relationships when an artwork is featured, or updating the page number when an artwork is moved within a publication.

## FAQ

<details>
<summary>How can I find all publications an artwork is featured in?</summary>
You can query the `publications_artworks` table using the `artwork_id` to find all related publication entries.
</details>

<details>
<summary>What does a composite primary key entail in this table?</summary>
It means that the combination of `artwork_id` and `publication_id` must be unique, representing a single occurrence of an artwork within a publication.
</details>

<details>
<summary>Can an artwork be associated with multiple publications?</summary>
Yes, an artwork can be linked to multiple publications, but it will have separate records for each publication it's featured in.
</details>

## Record Lifecycle

New records are added whenever an artwork is included in a publication. The `page_number` can be updated if the artwork's feature page changes. A record is deleted if the artwork is no longer associated with the publication.

---

### Change log

- Initial creation based on the schema provided.
