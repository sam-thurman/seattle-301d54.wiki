Responsive web design: is the practice of building a website suitable to work on every device and screen size. (very similar to adaptive web design)

RWD broken into 3 main components:
Flexible layouts - flexible grids are used that are capable of dynamically resizing to any width. Built using relative length units, most commonly percentages or EM units
Media queries -provide the ability to specify different styles for individual browser and device circumstances.  Width of the viewport or device orientation for example.
Flexible media - images videos and other media types need to be scalable, changing their sie as the size of the viewport changes.  One quick way to make media scalable is by using the max-width property with a value of 100%. doing so ensures that as the viewport gets smaller, any media will scale down according to it’s containers width.

Float- is a css positioning property
-floated elements remain a part of the flow of the web page, meaning text wraps around it
-absolutely positioned elements are removed from the flow of the page

Clear (float’s sister property)- has 4 values:
	-both which clears floats coming from either side
	- left and right can be used to clear the float from one direction respectively
	- none which is usually unnecessary unless removing a clear value from a cascade

SMACSS method categories:
base- default rules
layout - general rules for major sections of our document
modules - rules that target smaller reusable pieces
    -id's/classes go here
state - rules that are meant for providing styling for different app states ( hovering, visited link etc. )
theme - rules for general look and feel for our entire site