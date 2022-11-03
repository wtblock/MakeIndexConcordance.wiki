Welcome to the MakeIndexConcordance wiki!

A Windows command line program to convert an index text file into a two-column table to be used as an index concordance file.

When entered without any parameters, Usage information is displayed:

![image](https://user-images.githubusercontent.com/44687173/199637519-4e531bdf-e104-46de-a346-d51ad241f621.png)

This is an example of the input.txt file:

![image](https://user-images.githubusercontent.com/44687173/199637806-09eabdda-0b82-4a1a-8985-224b1ae53f40.png)

This is an example of the output file:

![image](https://user-images.githubusercontent.com/44687173/199638064-98bcb149-3146-4c70-a1de-ccc1a854e1b4.png)

To create a Microsoft Word concordance file:

* Paste the output into a new Microsoft Word document.
* Select the text that is pasted in.
* Perform an "Insert | Table | Convert text to table..." operation

![image](https://user-images.githubusercontent.com/44687173/199639174-359a4f8f-afa5-48e3-9440-51b8f2fb8451.png)

Be sure to set the "Separate text at" to use the tilde character (~) under "Other."

The output will become a table like this:

![image](https://user-images.githubusercontent.com/44687173/199639293-06f7f324-fe01-44be-8cd2-49133f6a643d.png)

The concordance file can then be saved as a Word document, "Concordance.docx" for example.

The concordance file can be used in the Microsoft Word document the index is intended for by doing a "References | Insert Index" operation which displays the following dialog:

![image](https://user-images.githubusercontent.com/44687173/199639641-d12134c1-dfaf-4066-986a-4d06b32c164e.png)

Pressing the "AutoMark..." button will launch a browser dialog to allow you to select the concordance document.

When the concordance file is picked, all of the names in the left column of the table will be found in the document and marked to be included in the index. The "Insert Index" dialog will then need to be launched again and this time instead of pressing the "AutoMark..." button, press the "OK" button to insert the index into your document at your current location (preferably the end of the document).
 

