## Opening Orchestra For the First Time
Orchestra attaches itself to the metadata properties of a normal Jupyter Notebook code cell. Once a given cell has been used for Orchestra, it is strongly recommended that you not edit the code in that cell directly, as it will be overwritten by Orchestra. When you highlight a given cell that has no Orchestra metadata attached to it, you'll see a warning reminding you that the cell will be "taken over":

![image](https://user-images.githubusercontent.com/1693906/34551701-1abaa14c-f0d1-11e7-8aab-04b8829c5a42.png)

If you click "ok", you'll be taken straight to the Orchestra interface, which is very spare. So that you don't completely lose context, you can see the Jupyter notebook behind Orchestra. But as you can see, there's not a lot of help out of the gate:

![image](https://user-images.githubusercontent.com/1693906/34551741-617b769c-f0d1-11e7-934d-332b97dd20ca.png)

Clicking "return to Jupyter" takes you back to where you were, but the highlighted cell now contains a Python comment:

![image](https://user-images.githubusercontent.com/1693906/34551784-b29b039e-f0d1-11e7-8a3a-0e407e757aa2.png)

## Controls & Interactions

Getting around Jupyter is designed around simple mouse interactions. There are only a few you need to know:
- Zooming, via your mousewheel or dragging up/down on your trackpad
- Double-Clicking the background brings up the "component search" so you can add components to your definition
- When a component is on screen, left-clicking its inputs will bring up a spreadsheet-like text-entry interface, so you can directly enter numeric and string values
- Right-clicking components gives you context options, such as giving it a friendly name that you can recognize, or deleting it
- Hovering brings up a tooltip full of information about the component's behavior, inputs, and outputs

Let's put all of this to use by creating a simple "Hello World" definition: one that adds 1+1 and prints the result.

## 1+1=2

- Open Jupyter as before
- Double click the background. You should see a search bar:
![image](https://user-images.githubusercontent.com/1693906/34551861-597af2f0-f0d2-11e7-8fee-130da5c2951d.png)
- Type "ad" and look at the autocomplete options (you may see slightly different options, as the list of components is growing all the time!):
![image](https://user-images.githubusercontent.com/1693906/34551884-82a1e350-f0d2-11e7-997e-f1078fb34112.png)
- Notice the first option, `base.numeric.add` which "Adds two inputs together". Awesome. Select it by clicking, or tapping the arrow key until it's highlighted, and hitting "enter".
- Congrats, an addition component!
![image](https://user-images.githubusercontent.com/1693906/34551905-b8844ce2-f0d2-11e7-9af3-b9e2396fd894.png)
- It's worth noting the color of the component: orange. That means that the component doesn't have enough data to run. It's missing inputs. When components _do_ have enough data, they turn grey. When they have errors, they turn red. More on that later.
- Single click the `A` input, and enter the number `1` into the dropdown.
- Single click the `B` input, and enter the number `1` into the dropdown.
******** 
screencap with handsontable isn't working because handsontable broke? Gotta investigate....