# Artwork - Location Table

The `artwork_location` joins either an artwork or edition piece to either a person or an organization. It captures additional data about why and when the piece is at the location. 
![table ERD](assets/erd_images/artwork_location_ERD.png)  

## Keys

**PRIMARY KEY**: `id`  is not referenced in any other tables

**FOREIGN KEYS**:  
- `artwork_id` references [`artwork.id`](101-artwork) (1:0..1)- brief description 
- `edition_id` references [`edition.id`](107-edition) (1:0..1)- brief description
- `org_location_id` references [`org_location.id`](203-org-location) (1:0..1)- brief description
- `person_id` references [`people.id`](202-people) (1:0..1)- brief description

## Fields

| Field Name            | Data Type       | Description                                                 | Constraints / Validations                       | Keys | Indexed | Default Value     |
|-----------------------|-----------------|-------------------------------------------------------------|-------------------------------------------------|------|---------|-------------------|
| `id`                  | INT             | Unique identifier for the artwork location                  | Auto-increment (+1) from previous record's `id` | PK   | indexed | Auto-increment    |
| `artwork_id`          | INT             | References the artwork                                      |                                                 | FK   | indexed |                   |
| `edition_id`          | INT             | References the edition                                      |                                                 | FK   | indexed |                   |
| `org_location_id`     | INT             | References the organization location                        |                                                 | FK   | indexed |                   |
| `person_id`           | INT             | References the person                                       |                                                 | FK   | indexed |                   |
| `created_at`          | TIMESTAMP (TZ)  | Date and time of creation                                   |                                                 |      |         | CURRENT_TIMESTAMP |
| `updated_at`          | TIMESTAMP (TZ)  | Date and time of last update                                | Auto [`update_updated_at_column`](#) trigger    |      |         | CURRENT_TIMESTAMP |
| `location_type`       | `location_type` | Type of location relationship                               | NOT NULL                                        |      |         | `in storage`      |
| `is_current_location` | BOOLEAN         | Indicates if this is the current location                   |                                                 |      |         | `FALSE`           |
| `movement_date`       | DATE            | Date of movement                                            |                                                 |      |         |                   |
| `due_date`            | DATE            | Due date if applicable                                      |                                                 |      |         |                   |
| `provenance_record`   | BOOLEAN         | Indicates if this location is part of the provenance record |                                                 |      |         | `FALSE`           |
| `notes`               | TEXT            | Additional notes                                            |                                                 |      |         |                   |

## Table validations and constraints

- Either an `artwork_id` or an `edition_id` must be present
- Either an `organization_location_id` or a `person_id` must be present  

## FAQ

<details>
<summary>What is the <code>location_type</code> field?</summary>
See <code>[`location_type`](enums)</code> for values.  Tracks the purpose of the location relationship.
</details>

<details>
<summary>What is the <code>is_current_location</code> field?</summary>
Indicates if this is the current location of the artwork.  Only one location can be current at a time.
</details>

<details>
<summary>What is the <code>movement_date</code> field?</summary>
Indicates the date of the location change.
</details>

<details>
<summary>What is the <code>provenance_record</code> field?</summary>
A boolean flag that indicates if the record should be included as official provenance.  
</details>
