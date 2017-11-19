## The Main Window and Its Structure
### Windows and Widgets Objects
PyQt creates window objects. Within the window object, widget objects can be created and placed. A window object typically revolves around the shape and structure of a window, such as the menu bar, tooltips, resizability, and functions such as what occurs when the user tries to close the window. Widget objects are what the user interacts with within the window, such as buttons, text boxes, or visual displays. Widgets can be placed around the window in two ways: using **absolute positioning** or **layout positioning**.

Note: for the purposes of this page, assume "GUI" to mean the window object that appears when the program is run.

### Absolute Positioning
Absolute positioning is, well, absolute. If a window is defined to be 400 by 400 pixels, and a button widget is placed at the coordinates (200, 200), then that button object will always appear at 200 pixels downward from the top of the window and 200 pixels inward from the left of the window no matter how the user might resize the window. The (probably) obvious issue here is that when the user runs the GUI on their machine, the widget objects will not scale with the window if the user resizes it to match the size of their screen.

### Layout Positioning: Just Use It
The better option is layout positioning. For an example, let's look at the code in the Window class:

Two "important" types of layout boxes are used in the ChemKED GUI: **Vertical Box Layouts** and **Horizontal Box Layouts**. When widget objects are added to vertical box layouts, they are added consecutively from top to bottom. Likewise, objects are added consecutively from left to right when added to a horizontal box layout. 

Layouts automatically resize and reposition their contained widgets as the window size changes. Note that the widgets contained do not change size automatically. Only the positioning of the widgets within the layout changes to compensate for the changing size.

### The ChemKED GUI's Structure
In the Window class's `__init__`, there exist just two lines that fill in the contents of the GUI. The rest of the Window class is devoted entirely to the GUI's menu bar, the functions that occur when it is closed, and what its default size and positioning on the screen are.

These two _very_ important lines are:

`self.tabs_widget = Tabs(self)`

`self.setCentralWidget(self.tabs_widget)`

The first line calls the Tabs class, which outputs a single widget. The second line then sets the central widget of the GUI to be this output widget of the Tabs class. No other widgets can be added to the GUI.

## The Tabs Class
### What the Tabs Class Makes
In the previous section, we discussed that the GUI sets its central widget to be the output widget of the Tabs class. This output widget, which we'll refer to as the `tabs_widget`, is made up of a single large vbox, called `self.layout`. This head-honcho vbox contains two subwidgets: a `QTabWidget` object and the Export button.