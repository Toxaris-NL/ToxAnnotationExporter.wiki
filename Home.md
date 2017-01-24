#Annotation Exporter

This wiki is a collection of notes and information I have gathered around the subject so far. It also has notes for features which are not (yet) available, but are considered for the future.

At the moment the program supports export of annotations from the Sony PRS-Tx and the Kobo readers. Support for Pocketbook is being investigated.

## Directory structure of the readers

The various readers can have different directory structures. Not only the database structure and location differs, also the structure of the books. This can be important for testing, as the program will use the structure to identify the correct reader. 
The create a test structure, for example an USB stick could be used. On it should be the database (in the correct folder) and some books that have annotations, also in the correct folder.

### Directory structure of the Sony PRS-Tx

Below is the directory structure needed: 

```
Root level
\|
|-\database
| |
| |-\books.db   <--- this is the database
|
|-\media
| |
| |-\books
|   |
|   |-\<author_name>
|     |
|     |-\ <books> <--- here are the books of the author
```

### Directory structure of the Kobo readers

Below is the directory structure needed: 

```
Root level
|
|-\.kobo
| |
| |-\KoboReader.sqlite   <--- this is the database
|
|-\<author_name>
| |
| |-\ <books> <--- here are the books of the author
```

Now, for the Kobo bought books have a number (I think the UUID) as a name without the .epub extension. At the moment the program cannot read them yet.

### Directory structure of the Pocketbook

This information is not complete yet, but this is what I know.

```
Root level
|
|-\system
| |
| |-\config
|   |
|   |-\books.db   <--- this is the database
```

## Recommended tools

In order to be able to test, you need to simulate a reader or attach a real reader. An USB drive could be used for that, but there are other methods. It is possible to create an image of a drive and mount that image. However, the image must resemble an USB drive in order to be recognized by the program.

### SplImgCreator

The first program I use to create an image, is this program. It can be retrieved here: http://reboot.pro/files/file/92-splimgcreator/
It can create an small size image (I recommend something like 64MB) and formatted as FAT32.

### ImDisk Virtual Disk Driver

This program can mount the image created earlier. It can be found here: http://www.ltr-data.se/opencode.html/
There are several programs out there that can mount image files, but this one has a very useful feature. It can be mounted as a removable drive, making it resemble an USB drive and thus detectable by the application.

## Structure of the database

This part describes the important tables in the database.

### Sony PRS-Tx

To be filled in...

### Kobo

To be filled in...

### Pocketbook

To be filled in...

## Annotation notation

The exact location of annotations is stored in the database with a specific notation, e.g. **point(/1/4/12/1:248)**. This notation is not documented (at least not public) and has been reversed enginered. An ePUB contains at least one XHTML file containing the text. The notation describes the exact node and position of the annotation. It is a bit technical (but not too much), but there are multiple types of XML nodes (XHMTL is XML after all). A node can be, more or less, seen as a tag in the structure. The exact location can be found by traveling the DOM structure of the document according to certain rules.

The following rules have been identified:
* Nodes types other than "Element" or "Text" are ignored;
* Numbers after the slash must be interpreted depending on the position in the XML document:
  * Outside of the `<html>` node it represents the count of first level children;
  * Inside of the `<html>` node and outside of an `<p>` node it represents the count of first level children combined with their "inner xml" blocks. This can be translated to the double cnt of first level children;
  * Inside of the <html> node and inside of an `<p>` node it represents the count of first level children;
* The number after colon is byte offset in utf8-encoded text node. If the file uses Windows formated line break (`\r\n` instead of `\n`), is must be counted as one character.

Now, there is an known issue here, which can so far not be reproduced. Sometimes the notation takes you to a place that does not exist. Somehow the double count of first level children is than a single count. Under what circumstances this happens is not clear, but I do have some ideas. This issue is entered together with my thoughts around it.
