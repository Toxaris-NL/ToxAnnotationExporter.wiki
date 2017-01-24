This part describes the important tables in the database.

## Sony PRS-Tx

For Sony two tables are important, `books` and `annotation`. The `books` table contains the references and metadata of the book and the `annotation` table the actual annotation.
The identifier field of the `books` table (`_id`) is used in the `annotation` table to link them. In the `annotation` table the id is stored in the field `content_id`.

The `mark` and `mark_end` fields in the `annotation` table are _blob_ fields in which the pointers are stored. They need to be decoded in order to be read, the are basic UTF-8 codes.

## Kobo

For the Kobo everything important is stored in two tables, `Bookmark` and `content`. The `content` table contains the references and metadata of the book and the `Bookmark` table the actual annotation.
The `ContentID` field of the `content` table is linked to the `ContentID` field of the `Bookmark` table.
The start- and endpoint of the annotation are stored in the `StartContainerPath` and `EndContainerPath` fields in plain text.

## Pocketbook

The Pocketbook database is more complex from the first study. It seems that four tables are needed to extract the annotations. The `Books` table contains the basic metadata of the book like title and author. It has a key field `ID`, that is used in the table `Files`. In that table the storage location and name is stored. However, the actual storage location is in the fields `PathID` and `StorID` which points to the table `Paths` to the fields `ID` and `StorID` respectively. In the last table the actual filepath is stored where the books are stored.
The `BookID` field in the table `BookObjs` is linked to the same `ID`-field in the `Books` table. The blob field `Data` in that table contains the reference to the annotation. The blob has an internal structure with the following fields:
* `anchor` - seems to give an indication which file it is, but a file is not always given
* `bgn` - specifies the begin of the marking, however the format is different than for Kobo and Sony.
* `end` - specifies the end of the marking, again the format is different
* `lastno` - ??
* `pageno` - ??
* `text` - The actual marked text

More research with actual files are required to find out the actual format of the marking.