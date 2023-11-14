# Edition-Meta Table

The `edition-meta` records the  participants in an edition of an artwork-- a publisher and manufacturer. It also defines the totals for the different types of reproductions within the editioned work and whether the edition production is complete.
![edition_meta ERD](assets/erd_images/edition_meta_ERD.png)  

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`edition`](108-edition) (1:N)- a table to record specific pieces in an edition

- **FOREIGN KEYS**:  
  - `artwork_id` references [`artwork.id`](101-artwork) (1:1)- the artwork record which this edition is for
  - `publisher_id` references [`organization.id`](201-organizations) (1:0..1)- a table of organizations
  - `manufacturer_id` references [`organization.id`](201-organizations) (1:0..1)- a table of organizations

## Fields

| Field Name        | Data Type      | Description                                        | Constraints / Validations                       | Keys | Indexed | Default Value     |
|-------------------|----------------|----------------------------------------------------|-------------------------------------------------|------|---------|-------------------|
| `id`              | INT            | Unique identifier for the edition metadata         | Auto-increment (+1) from previous record's `id` | PK   | indexed | Auto-increment    |
| `created_at`      | TIMESTAMP (TZ) | Date and time of creation                          | Auto: current timestamp                         |      |         | CURRENT_TIMESTAMP |
| `updated_at`      | TIMESTAMP (TZ) | Date and time of last update                       | Auto [`update_updated_at_column`](#) trigger    |      |         | CURRENT_TIMESTAMP |
| `artwork_id`      | INT            | References the artwork                             | NOT NULL                                        | FK   | indexed |                   |
| `publisher_id`    | INT            | References the publisher organization              |                                                 | FK   |         |                   |
| `manufacturer_id` | INT            | References the manufacturer organization           |                                                 | FK   |         |                   |
| `total_cost`      | NUMERIC(10, 2) | Total cost of the edition                          | `CHECK (total_cost >= 0)`                       |      |         |                   |
| `total_ed`        | INT            | Total number of editioned copies                   | `CHECK (total_ed >= 0)` NOT NULL                |      |         | 0                 |
| `total_pp`        | INT            | Total number of printer's proofs                   | `CHECK (total_pp >= 0)` NOT NULL                |      |         | 0                 |
| `total_hc`        | INT            | Total number of Hors de Commerce copies            | `CHECK (total_hc >= 0)` NOT NULL                |      |         | 0                 |
| `total_ap`        | INT            | Total number of artist's proofs                    | `CHECK (total_ap >= 0)` NOT NULL                |      |         | 0                 |
| `total_tp`        | INT            | Total number of trial proofs                       | `CHECK (total_tp >= 0)` NOT NULL                |      |         | 0                 |
| `total_bat`       | INT            | Total number of Bon à Tirer (good to print) copies | `CHECK (total_bat >= 0)` NOT NULL               |      |         | 0                 |
| `total_st`        | INT            | Total number of state proofs                       | `CHECK (total_st >= 0)` NOT NULL                |      |         | 0                 |
| `is_completed`    | BOOLEAN        | Indicates if the edition is complete               | NOT NULL                                        |      |         | `TRUE`            |
| `notes`           | TEXT           | Additional notes                                   |                                                 |      |         |                   |

## Table validations and Constraints

- None

## FAQ

<details>
<summary>What is the distinction between the edition_meta and edition table?</summary>
The edition_meta table establishes participants in the making of the edition, and quantifies the number of copies in the edition. It also indicates if the edition has been completed. The edition table records the specific pieces/copies in the edition.
</details>

<details>
<summary>What is the distinction between the publisher and the manufacturer?</summary>
The publisher is the organization that commissions the edition. The manufacturer is the organization that produces the edition.
</details>

<details>
<summary>What is the distinction between the different types of proofs?</summary>
<ul>
  <li>Editioned copies are the copies that are sold.</li>
  <li>Printer's proofs are copies outside of the official edition to be kept by the printer.</li>
  <li>Artist's proofs are copies outside of the official edition to be kept by the artist.</li>
  <li>Hors de Commerce (H.C.) copies are used for promotional purposes. </li>
  <li>Trial proofs are copies that record different attempts to achieve the final standard.</li>
  <li>Bon à Tirer (B.A.T.) is a copy approved by the artist to be used as a standard.</li>
  <li>State proofs are copies that record different stages of the printing process.</li>
</ul>
</details>
