The various readers can have different directory structures. Not only the database structure and location differs, also the structure of the books. This can be important for testing, as the program will use the structure to identify the correct reader. 
The create a test structure, for example an USB stick could be used. On it should be the database (in the correct folder) and some books that have annotations, also in the correct folder.

## Directory structure of the Sony PRS-Tx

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

## Directory structure of the Kobo readers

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

Now, for the Kobo bought books (kepub) have a number (I think the UUID) as a name without the .epub extension. At the moment the program cannot read them yet.

## Directory structure of the Pocketbook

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

