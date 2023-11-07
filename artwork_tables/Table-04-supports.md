# Supports Table

![supports ERD](../assets/erd_images/supports_ERD.png)  
Table `supports` is a lookup table that holds the names and descriptions of supports. A support is the fundamental material the art object is made of. Examples include canvas, or paper (for 2D works) and bronze or marble for sculpture.

## Keys

- **PRIMARY KEY**: `id` referenced in table
  - [`artwork_support`](Table-05-artwork-support.md) (1:N)- join table between artwork and support(s)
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

TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ

TBD... Commonly misunderstood points or areas of confusion.

## Record Lifecycle

TBD.. A brief mention of how records are generally added, updated, and deleted

---
### Change log: