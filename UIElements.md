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

## UIRectangle
Basic rectangle. Often used as a background for list element entries.

### element's .txt definition:
`rectangle x=? y=? w=? h=? tag="???" tint=??????`

### Related functions:

`ui_create_rectangle(*screen)` - creates a UIRectangle struct and returns its pointer.
`ui_rectangle_set_color(*UIRectangle, u32 color)` - tints rectangle to provided C2D_Color32.

***

## UIBackgroundGradient
### Description
Background gradient. Stretches across the entire screen, is used as the background in most fullscreen menus. If servers are set to the 1.9 GDPS, the texture changes to the one from their client.

### .txt definition:
`bggradient tint=??????? tag="???"`

### Related functions: 

`ui_create_bg_gradient(UIScreen *screen)` - creates and returns a UIBackgroundGradient struct.
`ui_gradient_set_tint(UIBackgroundGradient *bggradient, u32 color)` - sets background gradient's tint to provided C2D_Color32.

***

## UIDarken
### Description
The shadow layer behind most popups - black rectangle with a customisable opacity and fade duration. If desired, position and dimensions can be customised.


### .txt definition:
`darken x=? y=? w=? h=? opacity=? darkenTime=?` 

### Related functions:

`ui_create_darken(UIScreen *screen)` - creates a UIDarken struct and returns its pointer.
`ui_darken_set_opacity(UIDarken *darken, float opacity)` - instantly sets a darken's opacity to provided value.
`ui_darken_reset_opacity(UIDarken *darken)` - resets darken's opacity to 1.

***

## UIImage 
### Description
Basic image element. Displays the image at an index of your choosing, with adjustable scale and tint. The displayed image can be changed at any time by modifying its sprite index and/or spritesheet index. Base dimensions are identical to that of the image at the provided index.

### .txt definition:
`image x=? y=? id=? sheet=? scale=? sx=? sy=? tint=?`

### related functions:
`ui_create_image(UIScreen *screen)` - creates a UIImage struct and returns a pointer to it.
`ui_image_set_tint(UIImage *image, u32 color)` - sets the provided UIImage's tint to provided C2D_Color32.
`ui_image_clear_tint(UIImage *image)` - resets the image's tint.
`ui_image_set_image(UIImage *image, int sprite_index, int sheet)` - sets the element's image to the one corresponding to provided index and spritesheet.

*** 

## UIWindow
### Description
Draws a window (9 slice) of target style at target position with target dimensions. Can be tinted to any colour and opacity. The style can also be changed at any time by modifying the window's atlas. 

### .txt definition: 
`windows x=? y=? w=? h=? style=? tint=??????`

### Related functions: 
`ui_create_window(UIScreen *screen) - creates a UIWindow struct and returns its pointer.`
`ui_window_set_tint(UIWindow *window, u32 color) - sets window's tint to provided C2D_Color32.`
`ui_window_set_atlas(UIWindow *window, int index) - sets atlas (style) of the target window. for a table of currently existing ones, click here.`

# List of UIElement properties
* x - [float] element's horizontal position. counted from the left, in pixels.  
* y - [float] element's vertical position. counted from the top, in pixels.  
* w - [float] element's width, in pixels.  
* h - [float] element's width, in pixels.  
* scale - [float] element's combined x and y scale.  
* sx - [float] element's horizontal scale.  
* sy - [float] element's vertical scale.  
* userdata - custom data is stored here. the specifics of custom properties are explained here.  
* tag - [char] tag by which an element can be accessed from later in code. separate multiple tags using commas.  
* tint - [char] color to which the element should be tinted. can be provided in the following formats: #RRGGBB, #RRGGBBAA, rr,gg,bb and rr,gg,bb,aa.  
* opacity - [float] element' target opacity.  
* darkenTime - [float] how long it takes a UIDarken to reach its target opacity, measured in seconds.  
* id: [int] index of target image in its corresponding spritesheet. you can check an image's index by copying its name from the gfx folder and checking what (line number - 2) said name is located at in the appropriate spritesheet's .t3s file.  
* sheet: [int] index of your desired spritesheet.
* style - [int] index of a window's style. 

# Default UIElement property values

