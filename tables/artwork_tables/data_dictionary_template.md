# demo Table

![demo ERD](#)  
 A succinct 4-5 sentence description of the table.

## Keys

- **PRIMARY KEY**: `id` referenced in tables
  - [`other_table_1`](#) (1:N)- a 1-2 sentence description of the relationship to `demo` table
  - [`other_table_2`](#) (1:N)- a 1-2 sentence description of the relationship to `demo` table

- **FOREIGN KEYS**:  
<!-- List foreign keys and references. "None" if applicable -->
  - `another_id` references [`another.id`](#) (1:0..1)- a 1-2 sentence description of the relationship to `demo` table 

<!-- `created_at` and `updated_at` should always have the values bellow. Do not use whitespace to format markdown table -->
## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
| ---------- | --------- | ----------- | ------------------------- | ---- | ------------- |
| `id` | INT | Unique identifier | Auto-increment by one from previous record's `id` | PK | Auto-increment |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | Auto: current timestamp | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger | | CURRENT_TIMESTAMP |
| `demofield1` | CHAR(14) | A description | NOT NULL, UNIQUE | | |
| `demofield2` | VARCHAR(255) | A description | NOT NULL | | "Untitled" |
| `demofield3` | INT | A description | Optional Foreign Key: `series.id` | Foreign Key | |

## Table validations and constraints

- A brief description of any table validations or table constraints
<!-- constraint code here -->

### Added indexes
<!--  Name fields with additional indexes -->
- `example_field`

## Usage Scenarios
<!-- A quick section or examples that show typical queries or operations involving the table.  -->

## FAQ
<!-- Various questions that may come up regarding the table -->
<details>
<summary>Question 1</summary>
Answer for Question 1
</details>

<details>
<summary>Question 2</summary>
Answer for Question 2
</details>

<details>
<summary>Question 3</summary>
Answer for Question 3
</details>

## Record Lifecycle
<!-- A brief mention of how records are generally added, updated, and deleted -->

---

### Change log
