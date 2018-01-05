## View a CSV

The simplest thing you can do with CSV data is view it.

If you're working with Data in Python, CSV is a convenient import/export format for tabular data, which is more commonly represented in Python as a Pandas Dataframe. Consequently there are two steps needed to view a CSV: load it into a Pandas Dataframe, then view it in a spreadsheet.

For those unfamiliar with Jupyter, this will reveal a significant improvement on the "vanilla" Jupyter Notebook interface, which shows you only truncated views of your data, and in somewhat inconveniently formatted blocks of monospace text. Wouldn't a spreadsheet be nice? Read on.

For the purposes of this example, we'll need some publicly available CSV data. I'll choose a simple one that's likely familiar to data scientists: the Iris data set. Go ahead and copy/paste this link into your clipboard:

https://gist.githubusercontent.com/strandedcity/a352e549bed3941decc01565091e572c/raw/57e2bc58c76f1974faa8ca973035b4d299872bf3/Iris.csv

To view this as a spreadsheet in Orchestra:
- Open Orchestra (start with a fresh cell)
- Search for the `Read CSV` component:

![image](https://user-images.githubusercontent.com/1693906/34597131-af27983a-f199-11e7-853b-3c9a4b99c68f.png)
- Click the input (which represents the *L*ocation of the CSV data, either on your computer or the internet)
- Paste the CSV URL above:

![image](https://user-images.githubusercontent.com/1693906/34597157-dc0d257c-f199-11e7-9869-16cae12a8e1c.png)

- Search for the `Spreadsheet` component. Add it to your workspace, and wire the two together:

![image](https://user-images.githubusercontent.com/1693906/34597186-1035f7fc-f19a-11e7-8292-2d50cc1c871a.png)
- Left-click the `Spreadsheet` component once. You'll see a spreadsheet interface take over the screen:

![image](https://user-images.githubusercontent.com/1693906/34597950-d0e4b778-f19e-11e7-99ec-1d66606a25a2.png)
- Note that this spreadsheet view has some conveniences that Jupyter presentations of CSVs don't:
1. You can select arbitrary sections of cells and copy/paste them into your spreadsheet program of choice
2. It should be able to handle fairly large amounts of data at once, and continue to scroll performantly. There are limits of course, but these limits are much higher than many other forms of CSV viewing.

## Add a Column to CSV Data

Say you wanted to add a column full of random numbers to your CSV, perhaps for some sort of data sampling purpose later in your workflow.

- To get started, it helps to work backwards through the problem. What do I want to do?

![image](https://user-images.githubusercontent.com/1693906/34597365-047ff9de-f19b-11e7-811c-6531325ca9af.png)
- Right! What are all those inputs, and what do they mean?

![image](https://user-images.githubusercontent.com/1693906/34597389-26082680-f19b-11e7-9f9a-61a83f80df3e.png)
- Those inputs are mostly pretty easy. We need to wire up the *D*ataframe in question, then choose where the new column appears (*I*ndex), its *L*abel, and what *V*alues it should have. Simple enough. 
- For the *D*ataframe, we can wire up the Iris CSV from the previous example.
- For the purposes of this example, the first column is fine (`I` can be left empty, using the default value of `0`)
- `L` should be something helpful. Let's call it "random"

![image](https://user-images.githubusercontent.com/1693906/34597500-dfca8022-f19b-11e7-8d17-de592242f3fb.png)
- *V*alues is a bit harder. The tooltip on `Insert Column` tells us to attach a "Numpy Array", but we need to make that first. Fortunately, the search bar helps provide a path forward:

![image](https://user-images.githubusercontent.com/1693906/34597557-46d008aa-f19c-11e7-8686-279bd524f0ac.png)
- There's even a "random" NumPy option. Let's start there and wire it up, even though we don't know what inputs _that_ will need, yet.

![image](https://user-images.githubusercontent.com/1693906/34597585-88305ca0-f19c-11e7-8779-9608b29f3c8a.png)
- Ok, now I need to provide the "shape" of the NumPy array. This term, "shape", may be unfamiliar. It refers to the size of each dimension of an n-dimensional array. More simply, a list of 150 numbers would be a "150,1" shape. So basically, we need a list of random numbers the same length as the number of rows in the CSV.

..... count rows in CSV

..... create an array representing that shape

...... then parameterize that based on the dataframe