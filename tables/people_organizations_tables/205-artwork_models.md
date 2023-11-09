# Artwork Models Table

![Artwork Models ERD](#)
The `artwork_models` table establishes a many-to-many relationship between artworks and models (people). It records the instances where a person has been a model for a particular piece of artwork. Each record in this table signifies an individual modeling session or contribution, linking a single artwork to a person who modeled for it.

## Keys

- **PRIMARY KEY**: `model_id`, `artwork_id` composite key

- **FOREIGN KEYS**: 
- `model_id` references [`people.id`](#) (N:M)- models from the `people` table who have modeled for artwork.
- `artwork_id` references [`artwork.id`](#) (N:M)- artworks from the `artwork` table that have used people as models.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `model_id` | INT | Reference to the model (person) | NOT NULL | FK, PK | |
| `artwork_id` | INT | Reference to the artwork | NOT NULL | FK, PK | |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time the record was created | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time the record was last updated | Auto updates with update_updated_at_column trigger | | CURRENT_TIMESTAMP |

## Table validations and constraints

- This table uses a composite primary key consisting of `model_id` and `artwork_id` which ensures that the same model-artwork pairing cannot be inserted more than once.
- Each `model_id` and `artwork_id` must exist within the `people` and `artwork` tables respectively before they can be used here.

### Added indexes

No additional indexes beyond primary and foreign keys.

## Usage Scenarios

This table is used to track which models have been used for specific artworks. Typical queries might involve finding all models for a certain artwork or all artworks a particular person has modeled for.

## FAQ

<details>
<summary>How can you find all the artworks a person has modeled for?</summary>
You can perform a query joining `artwork_models` with the `artwork` table on `artwork_id` filtering by the `model_id`.
</details>

<details>
<summary>Can a person be associated with the same artwork multiple times?</summary>
No, the composite primary key prevents duplicate model-artwork pairings.
</details>

<details>
<summary>What happens if a referenced artwork or person is deleted?</summary>
The corresponding records in `artwork_models` would also need to be deleted to maintain referential integrity, typically managed by a cascading delete or a manual cleanup operation.
</details>

## Record Lifecycle

A record in the `artwork_models` table is created when a new modeling session is recorded. It may be updated if there are changes to the modeling details. If either the artwork or the model is no longer relevant (e.g., the artwork is deleted or the person's data is removed), the corresponding record in this table will be deleted.

---

### Change log

