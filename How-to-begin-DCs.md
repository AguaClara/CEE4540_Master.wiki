# Tips for playing with design challenges

The design challenges are included in the textbook in a format that looks nice in a web browser, but they are not formatted for working in Markdown, the language that you will be using to create nicely formatted design documents. Before continuing, make sure that you have installed the [required software](https://github.com/AguaClara/aguaclara_tutorial/wiki/Installing-Software)!

## Get the design challenge raw unformatting text
* Find the design challenge on the [github textbook website](https://github.com/AguaClara/Textbook/tree/master/Introduction).
* Select the design challenge (in this case [Python_DC.rst](https://github.com/AguaClara/Textbook/blob/master/Introduction/Python_DC.rst)) and then click on the "raw" button to view the original text. You should see this [raw unformatted document](https://raw.githubusercontent.com/AguaClara/Textbook/master/Introduction/Python_DC.rst). 

* Select the entire raw text and copy it to your clipboard.
* Open up a new file in Atom and paste the text into the document.
* Save the document as Python_DC.rst.

## Install Pandoc
If you don't have Pandoc installed on your computer, then [install Pandoc](https://pandoc.org/installing.html).

## Convert RST to Markdown
Now go to the command line. Use change directory (cd) to navigate to the directory where you saved Python_DC.rst.
Then type in the following command to have pandoc convert the document to markdown formatting.
`pandoc -s -o Python_DC.md Python_DC.rst`

## Resources

 * [Markdown tutorial](https://github.com/AguaClara/aguaclara_tutorial/wiki/Markdown-Basics)
 * [Pyton tutorial](https://aguaclara.github.io/Textbook/Introduction/Python_Tutorial.html)

## Start the Design Challenge!
Now you have the Design Challenge in markdown where you can begin to go through the challenge step by step.

