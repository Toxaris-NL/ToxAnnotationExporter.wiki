The exact location of annotations is stored in the database with a specific notation, e.g. **point(/1/4/12/1:248)**. This notation is not documented (at least not public) and has been reversed enginered. An ePUB contains at least one XHTML file containing the text. The notation describes the exact node and position of the annotation. It is a bit technical (but not too much), but there are multiple types of XML nodes (XHMTL is XML after all). A node can be, more or less, seen as a tag in the structure. The exact location can be found by traveling the DOM structure of the document according to certain rules.
There is a strong relationship with CFI within ePUB. See for example [this](http://matt.garrish.ca/2013/03/navigating-cfis-part-1/).

The following rules have been identified:
* Nodes types other than "Element" or "Text" are ignored;
* Numbers after the slash must be interpreted depending on the position in the XML document:
  * Outside of the `<html>` node it represents the count of first level children;
  * Inside of the `<html>` node and outside of an `<p>` node it represents the count of first level children combined with their "inner xml" blocks. This can be translated to the double count of first level children;
  * Inside of the <html> node and inside of an `<p>` node it represents the count of first level children;
* The number after colon is byte offset in utf8-encoded text node. If the file uses Windows formated line break (`\r\n` instead of `\n`), is must be counted as one character.

Now, there is an known issue here, which can so far not be reproduced. Sometimes the notation takes you to a place that does not exist. Somehow the double count of first level children is than a single count. Under what circumstances this happens is not clear, but I do have some ideas. This issue is entered together with my thoughts around it.
