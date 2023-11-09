# Organizations Table

![Organizations ERD](#)
The Organizations table holds the core details about various organizations such as publishers, manufacturers, or any institutions associated with the artist's work. This information includes names and descriptions of the organizations, and it serves as a central reference that can be associated with people, publications, locations, and artworks through other relational tables.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`org_locations`](#) (1:N) - Each organization can have multiple locations. The relationship is defined through the organization's ID.
  - [`people_organizations`](#) (N:M) - Organizations can be related to multiple people, with each association possibly representing a different role.
  - [`publications_organizations`](#) (N:M) - Organizations may have various roles in different publications.
  - [`edition_meta`](#) (1:N) - An organization can be a publisher or manufacturer for multiple editions of artworks.

- **FOREIGN KEYS**: 
None

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for each organization | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Record creation timestamp | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Record last update timestamp | Auto updates with [`update_updated_at_column`](#) trigger | | CURRENT_TIMESTAMP |
| `name` | VARCHAR(255) | The name of the organization | NOT NULL, UNIQUE | | |
| `description` | TEXT | A text describing the organization | | | |

## Table validations and constraints

- None at the table level.

### Added indexes

No additional indexes beyond primary and foreign keys

## Usage Scenarios

Typical operations involving the `organizations` table include creating new organization records when a new publisher or manufacturer is associated with an artwork, updating organization details, and referencing organization IDs in other tables to establish relationships.

## FAQ

<details>
  <summary>What is the relationship between organizations and locations?</summary>
Each organization can have multiple locations. These are managed in the `org_locations` table where each location references the `id` of an organization.
</details>

<details>
  <summary>Can an organization be both a publisher and a manufacturer?</summary>
Yes, an organization can take on multiple roles, such as publisher and manufacturer, which would be reflected in the `edition_meta` table with different role entries.
</details>

<details>
<summary>How are organizations linked to artworks?</summary>
Organizations are linked to artworks through the `edition_meta` table, where an organization's ID can be specified as a publisher or manufacturer for an artwork's edition.
</details>

## Record Lifecycle

A record in the Organizations table is typically created when a new organization is introduced to the database. It is updated when details about the organization change. If an organization ceases to exist or is no longer relevant, the record may be deactivated or deleted, ensuring to maintain referential integrity within the database.

---

### Changelog