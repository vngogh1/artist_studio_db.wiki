# Valuations Table

The `valuations` table tracks the appraised value of artworks and editions over time, providing a historical record of their assessed worth. Each row in the table represents a unique valuation event, which can be associated with an artwork or an edition, and may involve an appraising organization or individual. The table includes details such as the type of valuation, the date it was conducted, and descriptive notes, offering a comprehensive overview of the artwork's or edition's value trajectory.
![table ERD](assets/erd_images/valuations_ERD.png)  

## Keys

- **PRIMARY KEY**: `id` is not referenced in other tables

- **FOREIGN KEYS**:  
  - `artwork_id` references [`artwork.id`](Table-01-artwork) (1:N)- An artwork can have many valuations, capturing its value assessments over time. 
  - `edition` references [`edition.id`](Table-08-edition) (1:N)- An edition can have many valuations, reflecting its appraised values across various instances.

## Fields

| Field Name              | Data Type           | Description                                          | Constraints/Validations | Keys | Indexed | Default Value     |
|-------------------------|---------------------|------------------------------------------------------|-------------------------|------|---------|-------------------|
| `id`                    | INT                 | Unique identifier for the valuation record           | Auto-increment (+1)     | PK   | indexed | Auto-increment    |
| `created_at`            | TIMESTAMP (TZ)      | Date and time of creation of the valuation record    |                         |      |         | CURRENT_TIMESTAMP |
| `updated_at`            | TIMESTAMP (TZ)      | Date and time of last update to the valuation record |                         |      |         | CURRENT_TIMESTAMP |
| `artwork_id`            | INT                 | Referencing the artwork                              |                         | FK   |         |                   |
| `edition_id`            | INT                 | Referencing the edition                              |                         | FK   |         |                   |
| `organization_id`       | INT                 | Referencing the organization                         |                         | FK   |         |                   |
| `person_id`             | INT                 | Referencing the person                               |                         | FK   |         |                   |
| `amount`                | NUMERIC(10, 2)      | Valuation amount                                     | NOT NULL                |      |         |                   |
| `valuation_type`        | [`val_type`](enums) | Type of valuation                                    | NOT NULL                |      |         |                   |
| `valuation_date`        | DATE                | Date of the valuation                                |                         |      |         |                   |
| `valuation_description` | TEXT                | Description of the valuation                         |                         |      |         |                   |

### Table validations and constraints

- An organization or person must be present for the valuation record

```sql
CHECK (
  (CASE WHEN organization_id IS NOT NULL THEN 1 ELSE 0 END) +
  (CASE WHEN person_id IS NOT NULL THEN 1 ELSE 0 END) = 1
)
```

- An artwork or edition must be present for the valuation record
  
```sql
CHECK (
  (CASE WHEN artwork_id IS NOT NULL THEN 1 ELSE 0 END) +
  (CASE WHEN edition_id IS NOT NULL THEN 1 ELSE 0 END) = 1
)
```

## FAQ

<details>
<summary>Why not simply put a value field in artwork and edition tables</summary>
