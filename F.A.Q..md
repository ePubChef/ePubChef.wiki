# F.A.Q.
Q. How do I deal with special characters like umlauts?

A. Ensure your text editor is set to "encode in utf-8 (without BOM)." Special characters should flow through the system fine. You may also use HTML character codes as per http://webdesign.about.com/library/bl_htmlcodes.htm in your raw text files.

If you copy text from a word processor, web page, or another source it can include non-standard (utf-8) characters. Be sure to set your text editor to utf-8 without BOM before pasting.

Note that templates {{words}} will automatically attempt to deal with some characters such as "&". In most cases the ePbubChef will have already dealt with these. Use triple brackets to turn off the template functionality, eg. {{{words}}}.

***

Q. How do I create an Amazon Kindle book?

A. There are several tools, all will be based around Amzaon's kindlegen program which you can install on your PC. Also available is an online and free version at http://www.epub2mobi.com/.

***

Q. How can I add a section or chapter between ones I already have without renumbering all the files?

A. Using the suggested file naming scheme your first two chapters would be '010' and '020'. This way you can add up to 9 chapters between them without renumbering. Add chapter with file name '015' which will sit between existing  '010', 020' as your first three chapters. The same practice applies to sections.

***

Q. Can I use MS-Word or another word processor to write my book?

A. You can, but someone will have to un-do any formatting done by such word processors. Such word processors have their own ways of saving things like italics, section headers, etc. An EPUB requires plain text and HTML, the further you diverge from that at the start of a book the more work there will be later on. There are many fantastic text editors such as Notepad++ for windows. Such editors allow you to find and replace across multiple files, spell check, have multiple open windows and many other functions to make efficient work of books.

Saving your in a particular version of a given software package or EPUB version will not give it the longevity of text and HTML.

***

Q. Sometimes when I run python cook.py I get an error about a directory not being empty, but it is.

A. Sometimes an operating system does not actually delete the previously generated files as fast as it says it did. Simply run cook.py again.

Q. Why do I have to use a command line? Can ePubChef have a pretty interface?

A. It could have a pretty interface and perhaps a future cloud version will be operated through a web application, but to be portable across operating systems and be most likely to still run 10 years from now simple it best.

***

Q. Can I use version control tools such as GitHub when working with the ePubChef?

A. Yes, install the GitHub client for your OS, or use a command line. 
* At the GitHub web-site create a new repository, "mybook"
* At the GitHub web-site click "clone in desktop"
* from ePubChef github site click "download zip".
* unzip ePubChef contents into "mybook"
* commit and publish "mybook"

Open a git shell and move to an empty directory. Take a copy of the ePubChef with command: git clone https://github.com/ePubChef/ePubChef.git mybook.