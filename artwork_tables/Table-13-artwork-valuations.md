# Valuations Table

![table ERD](../assets/erd_images/valuations_ERD.png)  
The `valuations` table tracks the appraised value of artworks and editions over time, providing a historical record of their assessed worth. Each row in the table represents a unique valuation event, which can be associated with an artwork or an edition, and may involve an appraising organization or individual. The table includes details such as the type of valuation, the date it was conducted, and descriptive notes, offering a comprehensive overview of the artwork's or edition's value trajectory.

---
## Keys:  
- **PRIMARY KEY**: 
  - `id` is not referenced in other tables

- **FOREIGN KEYS**:  
  - `artwork_id` references [`artwork.id`](Table-01-artwork) (1:N)- An artwork can have many valuations, capturing its value assessments over time. 
  - `edition` references [`edition.id`](Table-08-edition) (1:N)- An edition can have many valuations, reflecting its appraised values across various instances.

## Fields:
| Field Name | Data Type | Description | Constraints/Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for the valuation record | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation of the valuation record |  |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update to the valuation record |  |  | CURRENT_TIMESTAMP |
| `artwork_id` | INT | Foreign key referencing the artwork |  | Foreign Key |  |
| `edition_id` | INT | Foreign key referencing the edition |  | Foreign Key |  |
| `organization_id` | INT | Foreign key referencing the organization |  | Foreign Key |  |
| `person_id` | INT | Foreign key referencing the person |  | Foreign Key |  |
| `amount` | NUMERIC(10, 2) | Valuation amount | NOT NULL |  |  |
| `valuation_type` | [`val_type`](#) | Type of valuation | NOT NULL |  |  |
| `valuation_date` | DATE | Date of the valuation |  |  |  |
| `valuation_description` | TEXT | Description of the valuation |  |  |  |

### Table validations and constraints:  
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

## Added indexes

- none

## Usage Scenarios

- TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ

- TBD... Commonly misunderstood points or areas of confusion.

## Record Lifecycle

TBD.. A brief mention of how records are generally added, updated, and deleted

---

### Change log
