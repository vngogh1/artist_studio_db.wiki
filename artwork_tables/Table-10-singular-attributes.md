# Singular Attributes Table

![singular attributes ERD](../assets/erd_images/singular_attributes_ERD.png)
 The `singular_attributes table serves as a repository for the distinctive characteristics of individual art pieces, applicable to both singular artworks and those that are part of an edition. It captures specific details such as signatures, inscriptions, and their locations, which are intrinsic to the authenticity and identity of each piece. Additionally, the table tracks the current status of the artwork, including its availability for exhibition and purchase, its condition, and whether it is framed, enabling a detailed inventory of each item's unique properties and exhibition readiness.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`artwork`](Table-01-artwork.md) (1:0..1)- table of artworks
  - [`edition`](Table-08-edition.md) (1:0..1)- table of edition pieces

- **FOREIGN KEYS**:  
  - none

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for singular attributes | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation |  |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update |  |  | CURRENT_TIMESTAMP |
| `signature` | `signature_status` | Status of the artwork's signature | NOT NULL |  | 'unknown' |
| `signature_location` | VARCHAR(255) | Location of the signature on the artwork |  |  |  |
| `inscription` | VARCHAR(255) | Inscription details on the artwork |  |  |  |
| `inscriptions_location` | VARCHAR(255) | Location of the inscriptions on the artwork |  |  |  |
| `available_exhibition` | BOOLEAN | Availability of the artwork for exhibition | NOT NULL |  | `TRUE` |
| `available_purchase` | BOOLEAN | Availability of the artwork for purchase | NOT NULL |  | `TRUE` |
| `condition` | `artwork_condition` | Condition status of the artwork | NOT NULL |  | 'unknown' |
| `is_framed` | BOOLEAN | Indicates if the artwork is framed | NOT NULL |  | `FALSE` |

### Table validations and constraints

- none

### Added indexes

- none

## Usage Scenarios

- TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ

- TBD... Commonly misunderstood points or areas of confusion.

## Record Lifecycle

- TBD.. A brief mention of how records are generally added, updated, and deleted

---

### Change log
