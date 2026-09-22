# Glossary
## Intro
UI in this game is built from elements - each element containing its own defined behaviour. They're internally called **UIElements**, and this is the name they'll be referenced by from now on. UIElements can be created either by defining them in a menu's .txt file (found in `/gd3ds/romfs/menus/`) or by calling their appropriate ui_create function.

## Accessing and modifying existing UI elements
UIElements can be referenced by optional tags - think of them like HTML classes if you've worked with web development. 

You can directly access a UIElement in code by defining a static UIElement *variable and setting it to the pointer of your target with the `ui_get_element_by_tag` function. They can also be modified in bulk by calling `ui_run_func_on_tag`, which allows you to run any function with the structure of `func(UIElement *element)` (plus a few default functions), on all elements with the provided tag. One element may have multiple tags, separated by a comma.

## Related functions:
ui_get_element_by_tag(UIScreen *screen, char *tag) - returns a pointer to the first found UIElement with matching tag. if none are found, returns NULL.
ui_run_func_on_tag(UIScreen *screen, char *tag, void function) - runs a function of your choice on every element with provided tag. 
ui_disable_element(UIElement *element) - disables provided element.
ui_enable_element(UIElement *element) - re-enables provided element.

# Dictionary of UI elements
## UIElement (base)
### Description
This is the base template upon which all other elements are built. The UIElement struct contains all of the core initialisation, updating, drawing and destructing logic + properties that other elements share and build upon. 

### .txt declaration:
`[NOT APPLICABLE]`

***

# List of UIElement properties
x - [float] element's horizontal position. counted from the left, in pixels.  
y - [float] element's vertical position. counted from the top, in pixels.  
w - [float] element's width, in pixels.  
h - [float] element's width, in pixels.  
scale - [float] element's combined x and y scale.  
sx - [float] element's horizontal scale.  
sy - [float] element's vertical scale.  
userdata - custom data is stored here. the specifics of custom properties are explained here.  
tag - [char] tag by which an element can be accessed from later in code. separate multiple tags using commas.  

# Default UIElement property values

