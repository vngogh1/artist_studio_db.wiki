# Mediums Table

![mediums ERD](assets/erd_images/mediums_ERD.png)  
 The `mediums` table holds the name and optional descriptions of art mediums. It is joined to the [`artwork`](101-artwork) table through the [`artwork_medium`](103-artwork-medium)  join table.

## Keys

- **PRIMARY KEY**: `id` referenced in table
  - [`artwork_medium`](103-artwork-medium) (1:N)- join table between artworks and mediums

- **FOREIGN KEYS**:
  - none

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger |  | CURRENT_TIMESTAMP |
| `name` | VARCHAR(255) | A string naming a single art medium | NOT NULL, UNIQUE |  |  |
| `description` | TEXT | A short description of the medium | Optional |  |  |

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

### Change log
