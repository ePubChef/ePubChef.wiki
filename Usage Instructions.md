# Using ePubChef
<h3>Initial Setup</h3>
First, see the "Installation" page if you havn't already.

To create a book titled: "My Book":
<ul>
<li>Open a command prompt and move to the directory containing ePubChef files and type: <em>python cook.py mybook</em>, hit enter.</li>
</ul>
Your (empty) eBook will be generated. Open it with a EPUB reader from mybook.epub in the ePubChef root directory.

<ul>
<li>open mybook_recipe.yaml. As a minimum, edit the title, author and chapters section. Other details can be updated and added as you go.</li>
<li>Start with just one or two chapters as your high level outline.</li>
<li>Add words by populating the files in the newly created mybook_raw folder. Give the scenes (.txt) files sensible names to help you. Chapters are identified by the first three digits, scenes within chapters by the next 4 digits.</li>
</ul>
Example file names (first digits are the chapter, second set are scene number):
_001_0010_Introduction.txt
_002_0010_joe_meets_sally.txt
_002_0020_joe_and_sally_eat_pizza.txt

Repeat <em>python cook.py mybook as often as you wish. The generated book "mybook.epub" is in your ePubChef root folder. The book can be read by any EPUB reader such as Readium or Caliber. Unzipped epub files are in mybook/OEPBS/contents should you wish to examine them.

<h3>Images and front/back matter</h3>
The front and back matter sections of the recipe can be altered as you wish. Change the order or sections, add or delete them. Adding a new section will cause the creation of a .txt file in the mybook_raw folder. If you add a new type of page which does not have a template (templates folder) you must copy and existing, simlar template, rename it and modify it as you wish.

<h3>EPUB Validation</h3>
To validate the EPUB and zip it use a tool such as Pagina (Windows) or similar. 
You can also install the epubcheck tool in the directory above ePubChef and have it automatically triggered by added a "validate" argument, eg. python cook.py demo validate.

<h3>Kindle (.mobi), and PDF versions</h3>
The Calibre software can migrate an EPUB file to Kindle, PDF, or other formats. Kindle can also be produced more directly with Kindlegen or the Kindle Previewer available free Amazon.

 <h3>Creating your own style</h3>
The ePubChef templates as well as the CSS files can be freely modified and saved with your book. Multiple books can be created with one copy of the ePubChef files. These will all take the same style choices. Alternatively, each book can have its own set of ePubChef files and be indiependent.

### FAQ
* Special characters like umlauts - Ensure your text editor is set to "encode in utf-8 (without BOM)." Special characters should flow through the system fine. You may also use HTML character codes as per http://webdesign.about.com/library/bl_htmlcodes.htm in your raw text files.

* How do I create an Amazon Kindle book? - There are several tools, all will be based around Amzaon's kindlegen program which you can install on your PC. Also available is an online and free version at http://www.epub2mobi.com/.