# Edition-Meta Table

![edition_meta ERD](../assets/erd_images/edition_meta_ERD.png)  
The `edition-meta` records the  participants in an edition of an artwork-- a publisher and manufacturer. It also defines the totals for the different types of reproductions within the editioned work and whether the edition production is complete.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`edition`](Table-08-edition.md) (1:N)- a table to record specific pieces in an edition

- **FOREIGN KEYS**:  
  - `artwork_id` references [`artwork.id`](Table-01-artwork.md) (1:1)- the artwork record which this edition is for
  - `publisher_id` references [`organization.id`](#) (1:0..1)- a table of organizations
  - `manufacturer_id` references [`organization.id`](#) (1:0..1)- a table of organizations

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier for the edition metadata | Auto-increment by one from previous record's `id` | Primary Key | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp |  | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger |  | CURRENT_TIMESTAMP |
| `artwork_id` | INT | Foreign key referencing the artwork | NOT NULL | Foreign Key |  |
| `publisher_id` | INT | Foreign key referencing the publisher organization |  | Foreign Key |  |
| `manufacturer_id` | INT | Foreign key referencing the manufacturer organization |  | Foreign Key |  |
| `total_cost` | NUMERIC(10, 2) | Total cost of the edition | `CHECK (total_cost >= 0)` |  |  |
| `total_ed` | INT | Total number of editioned copies | `CHECK (total_ed >= 0)` NOT NULL |  | 0 |
| `total_pp` | INT | Total number of printer's proofs | `CHECK (total_pp >= 0)` NOT NULL |  | 0 |
| `total_hc` | INT | Total number of Hors de Commerce copies | `CHECK (total_hc >= 0)` NOT NULL |  | 0 |
| `total_ap` | INT | Total number of artist's proofs | `CHECK (total_ap >= 0)` NOT NULL |  | 0 |
| `total_tp` | INT | Total number of trial proofs | `CHECK (total_tp >= 0)` NOT NULL |  | 0 |
| `total_bat` | INT | Total number of Bon à Tirer (good to print) copies | `CHECK (total_bat >= 0)` NOT NULL |  | 0 |
| `total_st` | INT | Total number of state proofs | `CHECK (total_st >= 0)` NOT NULL |  | 0 |
| `is_completed` | BOOLEAN | Indicates if the edition is complete | NOT NULL |  | `TRUE` |
| `notes` | TEXT | Additional notes |  |  |  |

## Table validations and Constraints

- None

## Added Indexes

- `artwork_id`

## Usage Scenarios

- TBD... A quick section or examples that show typical queries or operations involving the table.

## FAQ

- What is the distinction between the edition_meta and the edition table?
- How does the edition_meta table relate to the artwork table?
- What is the distinction between the publisher and the manufacturer?
- What is the distinction between the different types of proofs?

## Record Lifecycle

- TBD.. A brief mention of how records are generally added, updated, and deleted

---

### Change log