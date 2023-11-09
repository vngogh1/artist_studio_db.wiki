# Mediums Table

![mediums ERD](assets/erd_images/mediums_ERD.png)  
 The `mediums` table holds the name and optional description of an art medium. It is joined to the [`artwork`](101-artwork) table through the [`artwork_medium`](103-artwork-medium)  join table.

## Keys

- **PRIMARY KEY**: `id` referenced in table
  - [`artwork_medium`](103-artwork-medium) (1:N)- join table between artworks and mediums

- **FOREIGN KEYS**:
  - none

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger |  | CURRENT_TIMESTAMP |
| `name` | VARCHAR(255) | A string naming a single art medium | NOT NULL, UNIQUE |  |  |
| `description` | TEXT | A short description of the medium |  |  |  |

## Table validations and constraints

- none

## Added indexes

- none

## Usage Scenarios

This table is used to store information about the mediums used in the studio. It can be used to query for all artworks that use a particular medium or to find the medium used by a particular artwork. Additionally, the description field can be used for optional hover text or to provide additional information about the medium.

## FAQ

<details>
<summary>What is the difference between a medium and a support?</summary>
A medium is manipulated upon a support.  For example, oil paint is a medium that is applied to a canvas support. A support is what the art object is built from and the medium is what is applied to the support. In the case of a sculpture, the support is what the sculpture is cast or carved from. A plaster cast sculpture with paint applied to it would have a plaster support and a paint medium.
</details>

<details>
<summary>In the case of multi-media, can multiple mediums be entered within one medium record?</summary>
No, each medium should be entered as a separate record.  For example, if an artwork is made of oil paint and graphite, there would be two medium records, one for oil paint and one for graphite. The artwork would then be linked to both medium records through the artwork-medium join table.
</details>

## Record Lifecycle

- **Create:** When a new medium is introduced into the studio's repertoire, a record for it is created in the `mediums` table. .

- **Read:** To view a medium's information, a query is performed against the `mediums` table by the `id` or `name`. This can be used to display medium details in studio applications or for reporting purposes.

- **Update:** If details about a medium change (for example, additional information about the medium's properties is discovered), the relevant record can be updated. 

- **Delete:** When a medium is no longer in use or was added in error, its record can be deleted from the `mediums` table. Care must be taken to ensure that no artworks are currently associated with the medium to maintain referential integrity.

Records should be managed carefully to ensure accuracy and consistency within the database, reflecting the studio's current and past use of various art mediums.

---

### Change log
