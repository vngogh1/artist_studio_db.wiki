<!-- Include the image using HTML -->
<img src="assets/erd_images/mediums_ERD.png" alt="mediums ERD" />

The `mediums` table holds the names and optional descriptions of art mediums. It is joined to the `artworks` table through the `artwork_mediums` table.

---
## Keys:  
- **PRIMARY KEY**: `id` referenced in table
  - <a href="#">`artwork_medium`</a> (1:N)- join table between artworks and mediums

- **FOREIGN KEYS**:
  - none

## Fields:
<table>
  <thead>
    <tr>
      <th>Field Name</th>
      <th>Data Type</th>
      <th>Description</th>
      <th>Constraints / Validations</th>
      <th>Keys</th>
      <th>Default Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>id</code></td>
      <td>INT</td>
      <td>Unique identifier</td>
      <td>Auto-increment by one from the previous record's <code>id</code></td>
      <td>Primary Key</td>
      <td>Auto-increment</td>
    </tr>
    <tr>
      <td><code>created_at</code></td>
      <td>TIMESTAMP WITH TIME ZONE</td>
      <td>Date and time of creation</td>
      <td>Auto: current timestamp</td>
      <td></td>
      <td>CURRENT_TIMESTAMP</td>
    </tr>
    <tr>
      <td><code>updated_at</code></td>
      <td>TIMESTAMP WITH TIME ZONE</td>
      <td>Date and time of the last update</td>
      <td>Auto updates with <code>update_updated_at_column</code> trigger</td>
      <td></td>
      <td>CURRENT_TIMESTAMP</td>
    </tr>
    <tr>
      <td><code>name</code></td>
      <td>VARCHAR(255)</td>
      <td>A string naming a single art medium</td>
      <td>NOT NULL, UNIQUE</td>
      <td></td>
      <td></td>
    </tr>
    <tr>
      <td><code>description</code></td>
      <td>TEXT</td>
      <td>A short description of the medium</td>
      <td>Optional</td>
      <td></td>
      <td></td>
    </tr>
  </tbody>
</table>


### Table validations and constraints:  
- none

### Added indexes:  
- none

## Usage Scenarios:
TBD... A quick section or examples that show typical queries or operations involving the table. 

## FAQ:
TBD... Commonly misunderstood points or areas of confusion.

## Record Lifecycle:
TBD.. A brief mention of how records are generally added, updated, and deleted

---
### Change log:
