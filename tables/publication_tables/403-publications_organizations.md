# Publications_Organizations Table

![Publications_Organizations ERD](#) 
The `publications_organizations` table maps the many-to-many relationships between publications and organizations, and includes the role of the organization in the context of a publication. It serves as a junction table that incorporates the role of the organization (like publisher or broadcaster) with respect to a specific publication.

## Keys

- **PRIMARY KEY**: The primary key is not referenced in any external tables.  It is a composite key based on
  - `publication_id`
  - `organization_id`
  - `role_id`

- **FOREIGN KEYS**:
  - `publication_id` references [`publications.id`](#) (1:N)- connects an organization to a publication.
  - `organization_id` references [`organizations.id`](#) (1:N)- links an organization to its role in a publication.
  - `role_id` references [`publications_organizations_roles.id`](#) (1:N)- specifies the role of the organization in the context of the publication.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
|------------|-----------|-------------|---------------------------|------|---------------|
| `publication_id` | INT | Foreign key to publications | NOT NULL | PK, FK | |
| `organization_id` | INT | Foreign key to organizations | NOT NULL | PK, FK | |
| `role_id` | INT | Foreign key to publications_organizations_roles | NOT NULL | PK, FK | |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | | | CURRENT_TIMESTAMP |

## Table validations and constraints

- The combination of `publication_id`, `organization_id`, and `role_id` must be unique to avoid duplicate entries.

### Added indexes

- No additional indexes beyond primary and foreign keys

## Usage Scenarios

- Inserting a new association between a publication and an organization with a specific role.
- Updating the role of an organization in the context of a publication.
- Retrieving all organizations associated with a specific publication along with their roles.

## FAQ

<details>
<summary>What is the role_id field?</summary>
The `role_id` field links to the `publications_organizations_roles` table to identify the role of the organization in relation to the publication, such as publisher, editor, etc.
</details>

<details>
<summary>Can an organization have multiple roles for the same publication?</summary>
Yes, but each role must be a separate entry in the `publications_organizations` table.
</details>

<details>
<summary>How are entries in the publications_organizations table removed?</summary>
Entries should be removed if the organization no longer holds that role for the publication or if the publication or organization is deleted.
</details>

## Record Lifecycle

- **Creation**: A record is created when a new relationship between a publication and an organization is established with a defined role.
- **Update**: An existing record can be updated when there is a change in the role of the organization with respect to the publication.
- **Deletion**: A record is deleted if the relationship between the organization and the publication ends or if either the publication or the organization is deleted from their respective tables.

---

### Change log
