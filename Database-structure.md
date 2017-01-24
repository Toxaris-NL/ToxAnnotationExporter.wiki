This part describes the important tables in the database.

## Sony PRS-Tx

For Sony two tables are important, `books` and `annotation`. The `books` table contains the references and metadata of the book and the `annotation` table the actual annotation.
The identifier field of the `books` table (`_id`) is used in the `annotation` table to link them. In the `annotation` table the id is stored in the field `content_id`.

The `mark` and `mark_end` fields in the `annotation` table are _blob_ fields in which the pointers are stored. They need to be decoded in order to be read.

## Kobo

To be filled in...

## Pocketbook

To be filled in...