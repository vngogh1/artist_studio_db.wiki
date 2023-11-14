# Singular Attributes Table

 The `singular_attributes table serves as a repository for the distinctive characteristics of individual art pieces, applicable to both singular artworks and those that are part of an edition. It captures specific details such as signatures, inscriptions, and their locations, which are intrinsic to the authenticity and identity of each piece. Additionally, the table tracks the current status of the artwork, including its availability for exhibition and purchase, its condition, and whether it is framed, enabling a detailed inventory of each item's unique properties and exhibition readiness.

![singular attributes ERD](assets/erd_images/singular_attributes_ERD.png)

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`artwork`](Table-01-artwork.md) (1:0..1)- table of artworks
  - [`edition`](Table-08-edition.md) (1:0..1)- table of edition pieces

- **FOREIGN KEYS**:  
  - none

## Fields

| Field Name              | Data Type           | Description                                 | Constraints / Validations                       | Keys | Indexed | Default Value     |
|-------------------------|---------------------|---------------------------------------------|-------------------------------------------------|------|---------|-------------------|
| `id`                    | INT                 | Unique identifier for singular attributes   | Auto-increment (+1) from previous record's `id` | PK   | indexed | Auto-increment    |
| `created_at`            | TIMESTAMP (TZ)      | Date and time of creation                   |                                                 |      |         | CURRENT_TIMESTAMP |
| `updated_at`            | TIMESTAMP (TZ)      | Date and time of last update                |                                                 |      |         | CURRENT_TIMESTAMP |
| `signature`             | `signature_status`  | Status of the artwork's signature           | NOT NULL                                        |      |         | 'unknown'         |
| `signature_location`    | VARCHAR(255)        | Location of the signature on the artwork    |                                                 |      |         |                   |
| `inscription`           | VARCHAR(255)        | Inscription details on the artwork          |                                                 |      |         |                   |
| `inscriptions_location` | VARCHAR(255)        | Location of the inscriptions on the artwork |                                                 |      |         |                   |
| `available_exhibition`  | BOOLEAN             | Availability of the artwork for exhibition  | NOT NULL                                        |      |         | `TRUE`            |
| `available_purchase`    | BOOLEAN             | Availability of the artwork for purchase    | NOT NULL                                        |      |         | `TRUE`            |
| `condition`             | `artwork_condition` | Condition status of the artwork             | NOT NULL                                        |      |         | 'unknown'         |
| `is_framed`             | BOOLEAN             | Indicates if the artwork is framed          | NOT NULL                                        |      |         | `FALSE`           |

### Table validations and constraints

- none

## FAQ

<!-- Why separate this data into its own table? Signature, condition, etc could be fields in either artwork or edition table. -->
<details>
<summary>Why separate this data into its own table? Signature, condition, etc could be fields in either artwork or edition table.</summary>
<br>
If a piece is editioned, these fields at the artwork table level are no longer applicable to the artwork table and would have to be left blank or indicated as "Not applicable".  By placing the fields in a separate table, the data is more normalized and the fields are applicable to both singular artworks and edition pieces.
</details>

<details>
<summary>But other material aspects are included in the artwork table-- dimension fields, for example. Why keep those in the artwork table?</summary>
<br>
The dimensions are the same throughout the whole edition. The signature, inscription, condition, and framing status are not.
</details>
