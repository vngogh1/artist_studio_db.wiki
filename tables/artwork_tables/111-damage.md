# Damage Table

The `damage` table records incidents of damage to a particular artwork or edition piece and provides information on when, where, and how the damage occurred, as well as the estimated and actual costs of repair.  
![table ERD](assets/erd_images/damage_ERD.png)  

## Keys

**PRIMARY KEY**: `id` is not referenced in any other tables

**FOREIGN KEYS**:

- `artwork_id` references [`artwork.id`](101-artwork) (1:0..1)- brief description
- `edition_id` references [`edition.id`](108-edition) (1:0..1)- brief description

## Fields

| Field Name       | Data Type      | Description                             | Constraints / Validations | Keys | Indexed | Default Value     |
|------------------|----------------|-----------------------------------------|---------------------------|------|---------|-------------------|
| `id`             | INT            | Unique identifier for the damage record | Auto-increment (+1)       | PK   | Indexed | Auto-increment    |
| `created_at`     | TIMESTAMP (TZ) | Date and time of creation               |                           |      |         | CURRENT_TIMESTAMP |
| `updated_at`     | TIMESTAMP (TZ) | Date and time of update                 |                           |      |         | CURRENT_TIMESTAMP |
| `artwork_id`     | INT            | Foreign key referencing the artwork     |                           | FK   | Indexed |                   |
| `edition_id`     | INT            | Foreign key referencing the edition     |                           | FK   | Indexed |                   |
| `damage`         | TEXT           | A short description of the damage       |                           |      |         |                   |
| `date_reported`  | DATE           | The date when the damage was reported   | NOT NULL                  |      |         |                   |
| `date_occurred`  | DATE           | The date when the damage occurred       |                           |      |         |                   |
| `is_restorable`  | BOOLEAN        | Indicates if the damage is restorable   |                           |      |         |                   |
| `date_repaired`  | DATE           | The date when the damage was repaired   |                           |      |         |                   |
| `estimated_cost` | NUMERIC(10, 2) | Estimated cost of repair                | estimated_cost >= 0       |      |         |                   |
| `actual_cost`    | NUMERIC(10, 2) | Actual cost of repair                   | actual_cost >= 0          |      |         |                   |
| `notes`          | TEXT           | Additional notes regarding the damage   |                           |      |         |                   |

## Table validations and constraints

- Either `artwork_id` or `edition_id` must be present, and the other must be null.

## FAQ

TBD... Commonly misunderstood points or areas of confusion.
