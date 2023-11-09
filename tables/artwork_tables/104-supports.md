# Supports Table

![supports ERD](assets/erd_images/supports_ERD.png)  
Table `supports` is a lookup table that holds the names and descriptions of supports. A support is the fundamental material the art object is made of. Examples include canvas, or paper (for 2D works) and bronze or marble for sculpture.

## Keys

- **PRIMARY KEY**: `id` referenced in table
  - [`artwork_support`](105-artwork-support.md) (1:N)- join table between artwork and support(s)
- **FOREIGN KEYS**:
  - None

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for the supports | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger |  | CURRENT_TIMESTAMP |
| `name` | VARCHAR(255) | Name of the support | NOT NULL, UNIQUE |  |  |
| `description` | TEXT | Description of the support | None |  |  |

## Table validations and constraints

- none

## Added indexes

- none

## Usage Scenarios

This table is used to store information about the supports used in the studio. It can be used to query for all artworks that use a particular support or to find the support used by a particular artwork. Additionally, the description field can be used for optional hover text or to provide additional information about the support.

## FAQ

<details>
<summary>What is the difference between a medium and a support?</summary>
A medium is manipulated upon a support.  For example, oil paint is a medium that is applied to a canvas support. A support is what the art object is built from and the medium is what is applied to the support. In the case of a sculpture, the support is what the sculpture is cast or carved from. A plaster cast sculpture with paint applied to it would have a plaster support and a paint medium.
</details>

<details>
<summary>How are multiple supports related to an artwork?</summary>
An artwork can have multiple supports. For example, a painting on paper may be mounted on panel. In this case, the artwork would be linked to both the paper and canvas supports through the [`artwork_support`](Table-05-artwork-support.md) join table.

## Record Lifecycle

TBD.. A brief mention of how records are generally added, updated, and deleted

---

### Change log
