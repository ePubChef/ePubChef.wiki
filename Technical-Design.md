# Technical Design

The ePubChef design is:
<ol>
<li>Text of the book is in multiple .txt files - one per scene or chapter.</li>
<li>For an average novel the .txt files will only need to include very minimal mark-up such as links to images, block quotes and emphasis tags. These can be HTMLor [Markdown](http://en.wikipedia.org/wiki/Markdown).</li>
<li>Modifiable templates exist for all the files of an EPUB (toc.html, toc.ncx, content.opf, about_author.html, chapters, etc.). Code will inject text into those templates. Templates are standard HTML which can be modified.</li>
<li>The author creates a "recipe" file with meta-data including: book name, chapter names, ISBN, etc.</li>
<li>The ePubChef code generates an EPUB compliant eBook from the recipe, templates and text files.</li>
</ol>

The ePubChef code is portable and open source. It can live with the book text and should not be separated from it. Save them together.