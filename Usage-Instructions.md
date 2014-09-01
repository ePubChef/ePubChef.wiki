# Using ePubChef
<h3>Initial Setup</h3>
<ul>
<li>Copy the demo_recipe.yaml file and name it mybook_recipe.yaml. Edit the recipe as much as you need to to get started. This will typically be the title and chapters section. Sections can be updated and added as you go.</li>
<li>Start with just one or two chapters as your high level outline. Ensure the filename field is set to "mybook" (without quotes).</li>
<li>In your ePubChef folder create a new folder "mybook_raw" and create at least one empty file for each chapter in the recipe. File names must begin with an underscore followed by the code of the chapter they are to be in.</li>
<li>You may make as many sections or scenes as files in the chapter as you wish. Give the files names which help you remember what is in them. This is like an outline. Ensure the filenames within a chapter are numbered in the order they are to appear in the book.</li>
</ul>

Example file names (first digits are the chapter, second set are scene number):
_001_0010_Introduction.txt
_002_0010_joe_meets_sally.txt
_002_0020_joe_and_sally_eat_pizza.txt

Only do as many files as you want at this stage, more can be added at any time
later.

<h3>Images and front/back matter</h3>
<ul>
<li>Create a subfolder "images" in "mybook". In it copy cover_image.jpg from the demo book or insert your own cover. Copy a jpg image file for each chapter into "images" and reference them from the recipe "photo" field tag.</li>
<li>Create text files in mybook_raw: description.txt and about_author.txt. Contents can be added now or later.</li>
</ul>

<h3>First EPUB Generation</h3>

From a command line in the ePubChef folder run: python cook.py mybook. This
will create the folder "mybook" and populate it with EPUB files. You can
browse the results in mybook/OEPBS/contents. These are primarily HTML files
which you can read with a web browser.

To validate the EPUB and zip it use a tool such as Pagina (Windows) or
similar. The book can then be read by any reader such as Readium, Caliber and
others. Amazon Kindle requires a further transformation called Kindlegen which
can be done with the Kindle Previewer or directly.

<h3>Example Recipe</h3>
<h4>Part 1 - meta-data</h4>
<p><img src="../images/recipe1.jpg" width="300" alt="recipe example 1" /></p>

<h4>Part 2 - Content</h4>
<p><img src="../images/recipe2.jpg" width="300" alt="recipe example 1" /></p>