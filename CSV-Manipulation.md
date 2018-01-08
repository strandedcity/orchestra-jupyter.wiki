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
- Those inputs are mostly pretty easy. We need to wire up the **D**ataframe in question, then choose where the new column appears (**I**ndex), its **L**abel, and what **V**alues it should have. Simple enough. 
- For the **D**ataframe, we can wire up the Iris CSV from the previous example.
- For the purposes of this example, the first column is fine (`I` can be left empty, using the default value of `0`)
- `L` should be something helpful. Let's call it "random"

![image](https://user-images.githubusercontent.com/1693906/34597500-dfca8022-f19b-11e7-8d17-de592242f3fb.png)
- *V*alues is a bit harder. The tooltip on `Insert Column` tells us to attach a "Numpy Array", but we need to make that first. Fortunately, the search bar helps provide a path forward:

![image](https://user-images.githubusercontent.com/1693906/34597557-46d008aa-f19c-11e7-8686-279bd524f0ac.png)
- There's even a "random" NumPy option. Let's start there and wire it up, even though we don't know what inputs _that_ will need, yet.

![image](https://user-images.githubusercontent.com/1693906/34597585-88305ca0-f19c-11e7-8779-9608b29f3c8a.png)
- Ok, now I need to provide the "shape" of the NumPy array. This term, "shape", may be unfamiliar. It refers to the size of each dimension of an n-dimensional array. More simply, a list of 10 numbers would be a "10,1" shape. So basically, we need a list of random numbers the same length as the number of rows in the CSV. `150` in the case of the Iris dataset. So this will be a 150x1 array. We can enter that into the `Random Array` input directly:

![image](https://user-images.githubusercontent.com/1693906/34636455-944d20f8-f256-11e7-90db-8c330cadc1ed.png)
- There's an important note to be made here: **the input is specified as being interpreted "as a list" in the tooltip**. That means that when we enter two values, `150` and `1`, they'll be interpreted as a single array, `[150,1]`, instead of as two individual numbers. This is the simplest part of list management, a complex topic of its own.

- This is what we've got at this point: four components wired up that together Read a CSV file into a Pandas Dataframe, Create an array of random numbers, add that as a column called "random" to the CSV, then make it possible to view that CSV data in a spreadsheet.

![image](https://user-images.githubusercontent.com/1693906/34636494-3202d252-f257-11e7-8adf-605e5b24a9c9.png)
- Click the "spreadsheet" component and we can confirm that there's a new column of random numbers. It's the first one on the left, at index `0` as we specified.

![image](https://user-images.githubusercontent.com/1693906/34636502-5f5da79a-f257-11e7-8c8a-8b8df6d26725.png)

## Export
Sometimes you may want to do more than view a spreadsheet. Sometimes, it's useful to export a CSV. Orchestra has you covered in two ways. Explore by typing "export" into the component search bar:

![image](https://user-images.githubusercontent.com/1693906/34636511-b738da3e-f257-11e7-88de-df61ffdf3889.png)

1. If you want to use the Dataframe in some python code directly in Jupyter, you can use the "export variable" component, which will let you name a variable for use in other cells in your notebook.

2. If you want the CSV exported as data, you can use the "export csv" component.

Both components are easy to use. Give it a shot -- the tooltips should help get you started with what inputs are required!

## Choosing the Right Parameters
In the previous example, we used four components to add a column to a CSV, then view or export it. This is already very powerful, but it could be usable in more contexts if we selected our parameters with care. In particular, there are two issues we should consider:

1. It assumes the CSV has 150 rows, because that value is the hard-coded length of the random numbers array. If the CSV changes, or we use another CSV, we'll have to make changes to the Orchestra definition. Not hard on this scale, but if we're juggling numerous files and large datasets, this gets painful fast.
2. It only works for one CSV at a time, and we have to paste the url or filepath for that CSV each time.

We'll tackle (1) here, and save (2) for the Microservice tutorial coming up.

## Data-Driven Parameters
We can improve the flexibility of our "add column to CSV" Orchestra definition if we derive the size of the Numpy Random Array from the size of the incoming CSV! Here's how:

- Type "shape" into the search bar, and select the option that extracts the shape of a Pandas Dataframe. Wire up "read CSV" to the shape component, and print its top output:

![image](https://user-images.githubusercontent.com/1693906/34636581-9a3e33b4-f259-11e7-970e-65046e92f8a2.png)
- Perfect! But... `150x5` needs to become `150x1` so that we don't get five columns of random numbers. To do that, we need to extract a value from the `shape` array. Add a Numpy Extract Item component to the workspace, and wire it up. The "Index" to extract defaults to `0`, which is correct in this case because we want to extract `150`, not `5`. Print the result:

![image](https://user-images.githubusercontent.com/1693906/34636711-8ef574ce-f25c-11e7-9e33-6920c57adf0b.png)
- Now we just need to pass that into the Numpy Random Array (**NOTE:** The connection, if present, will override our previously hard-coded value of 150!), and suddenly our definition does not require us to know the number of rows in our CSV! We can prove it by deleting the hard-coded `150`. Here's the whole definition together:

![image](https://user-images.githubusercontent.com/1693906/34636744-1f99f5a4-f25d-11e7-8faa-154f1bd80d4b.png)

## Sampling the CSV

Adding a random number column is one (somewhat roundabout) way of sampling data from a CSV. A more straightforward way would have been to use the `Sample` component which preserves the row indices. Note that this spreadsheet shows a random 10 rows from the iris dataset, but keeps them labeled correctly:

![image](https://user-images.githubusercontent.com/1693906/34637058-9d46eaf2-f262-11e7-914d-26311c4681c3.png)

But as an example, it's helpful to learn how to add a column. Additionally, if we did want to sample this way, we can learn one more topic: masks.

## Masking Rows

To sample the spreadsheet based on our random number column (or perhaps any other data you might be interested in "selecting" from the CSV), we primarily need to use the "Dataframe Mask" component. 

"Masking" is the idea that you can run a test on every cell of a Dataframe, filtering the dataframe such that it only includes rows where the test passes. You're basically asking a question like "is the value of a particular column greater than 0.5? If so, include the row in the resulting dataframe. Otherwise, don't." If you're familiar with graphics, you can think of masking as working like an alpha channel: it's a black and white filter that affects what's visible in the dataframe underneath.

The single-step way to use a mask for simple tests is the `Dataframe Mask` component, which simply filters a Dataframe to show only those rows where a particular column's value is greater than, less than, equal to, or not equal to, a provided value. For the sampling question at hand, if you wanted a 50% sample, you can mask with the following values:

- `D`: The Dataframe you want to mask
- `I`: The index you want to mask, in this case the string `random` (which is the name of our column)
- `C`: The Comparator to use (`<`,`>`,`==`,`!=`,`is`, or `is not`)
- `V`: The value to compare to. Type `0.5` for a 50% random sample

And voila!

![image](https://user-images.githubusercontent.com/1693906/34660304-19b190ee-f3f6-11e7-9114-2388c4f50d59.png)

![image](https://user-images.githubusercontent.com/1693906/34660313-2c53369e-f3f6-11e7-867c-50a98d4deadb.png)

(notice every row's "random" value is `>` `0.5` in the second screenshot)