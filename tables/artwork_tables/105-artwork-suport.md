# Artwork-Support Table

![artwork ERD](assets/erd_images/artwork_support_ERD.png)  
 The `artwork_support` table joins the `artwork` and `supports`. 

## Keys

- **PRIMARY KEY**: is not referenced in any other table and is a composite of
  - `artwork_id`
  - `support_id`

- **FOREIGN KEYS**:
  - `artwork_id` references [`artwork.id`](101-artwork.md) (1:N)- related artwork
  - `support_id` references [`supports.id`](104-supports.md) (1:N)- related support

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `artwork_id` | INT | Foreign key referencing the artwork | NOT NULL | Foreign Key, Part of Composite Primary Key |  |
| `support_id` | INT | Foreign key referencing the support | NOT NULL | Foreign Key, Part of Composite Primary Key |  |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation |  |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update |  | Auto updates with [`update_updated_at_column`](#) trigger | CURRENT_TIMESTAMP |

## Table validations and constraints

- none

## Added indexes

- 'artwork_id'
- 'support_id'

## Usage Scenarios

TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ

<details>
<summary>The artwork_medium join table has a 'is_primary' boolean.  Why is this omitted for the artwork_support join table?</summary>
When dealing with multiple-supports for an artwork, common practice gives no hierarchy to supports.
</details>

## Record Lifecycle

- **Create:** When a new artwork is created, a record is created in the `artwork_support` table to link the artwork to its support(s).
- **Read:** To view an artwork's support(s), a query is performed against the `artwork_support` table by the `artwork_id`. This can be used to display support details in studio applications or for reporting purposes.
- **Update:** It is best practice to not update records in this table.  If a support is no longer used by an artwork, the record should be deleted and a new record created for the new support.
- **Delete:** When an artwork is no longer in use or was added in error, its record can be deleted from the `artwork_support` table. Care must be taken to ensure that no artworks are currently associated with the support to maintain referential integrity.

---
### Change log
