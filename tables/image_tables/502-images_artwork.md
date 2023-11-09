# Images Artwork Table

![Images Artwork ERD](#)  
The Images Artwork table is designed to associate images with specific artworks. It allows for multiple images to be connected to a single artwork, but ensures that only one image is designated as the main image for each artwork. This many-to-many relationship table also provides fields for adding captions to each image, which can be used to describe or provide context to the image in relation to the artwork.

## Keys

- **PRIMARY KEY**:  is not referenced in other tables. It is a composite key of
  - `image_id`
  - `artwork_id`

- **FOREIGN KEYS**:  
  - `image_id` references [`images.id`](#) (N:1) - Specifies the image associated with an artwork.
  - `artwork_id` references [`artworks.id`](#) (1:N) - Specifies the artwork with which an image is associated.

## Fields

| Field Name | Data Type | Description | Constraints / Validations | Keys | Default Value |
|------------|-----------|-------------|---------------------------|------|---------------|
| `image_id` | INT | Foreign key to the images table | References `images.id` | PK, FK | |
| `artwork_id` | INT | Foreign key to the artworks table | References `artworks.id` | PK, FK | |
| `created_at` | TIMESTAMP WITH TIME ZONE | Date and time of creation | | | CURRENT_TIMESTAMP |
| `updated_at` | TIMESTAMP WITH TIME ZONE | Date and time of last update | Auto updates with [`update_updated_at_column`](#) trigger | | CURRENT_TIMESTAMP |
| `is_main_image` | BOOLEAN | Indicates if the image is the main image | NOT NULL, DEFAULT FALSE | | FALSE |
| `caption` | TEXT | Caption describing the image | | | |

## Table validations and constraints

- A unique constraint ensures that there can only be one main image per artwork.

```sql
UNIQUE (artwork_id) WHERE (is_main_image = TRUE)
```

### Added indexes

- No additional indexes are specified beyond primary and foreign key constraints.

## Usage Scenarios

This table is used to link artworks to their visual representations. It can be used to query for all images associated with an artwork, to find the main image for display purposes, or to update the main image.

## FAQ

<details>
<summary>How do I find the main image for an artwork?</summary>
To find the main image, query for the image where `is_main_image` is `TRUE` for the specified `artwork_id`.
</details>

<details>
<summary>Can an image be associated with more than one artwork?</summary>
Yes, an image can be associated with multiple artworks, but it can only be the main image for one artwork.
</details>

<details>
<summary>How are captions used in this table?</summary>
Captions are optional texts that can be added to an image to provide context or additional information about the image's relationship to the artwork.
</details>

## Record Lifecycle

Records in this table are typically created when a new image is associated with an artwork. Updates may occur when changing the main image or editing a caption. Deletion of a record would occur if an image is no longer associated with an artwork.

---

### Change log

- Initial creation of the markdown documentation for the `images_artwork` table.
