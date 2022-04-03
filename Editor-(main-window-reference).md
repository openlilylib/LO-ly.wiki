# Editor (main window reference)

| *ANNOUNCEMENT* | 
| :---: |
| **OOoLilyPond has moved to a new repository:** |
| **https://github.com/OOoLilyPond** |
| **All past/present/future development can be found at the new location. The page you are viewing right here contains all development up to V. 1.0.1, but it will no longer be maintained.** |



### Text editor

The white editor pane at the top offers a simple text editor. 

When editing an existing snippet, you will find its current LilyPond code here.  
When creating a new snippet, the editor will contain some default code from the [template](https://github.com/openlilylib/LO-ly/wiki/Editor-(main-window-reference)#template) you've chosen. 

![editor-top-01](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/editor-top-01.png)

### Default Code
This checkbox shows if the editor still shows the unchanged default code from the selected template. The mark is removed once you apply any change to the code.  
When clicking on the checkbox, you will be asked if you want to reset your code to the template's default code. Be careful: If you confirm now, your changes will be lost. 

Below the editor pane there are two buttons that support the use of an external code editor (see [Using an external editor](https://github.com/openlilylib/LO-ly/wiki/Advanced-features#using-an-external-editor)):

* ### Open as temp. file in Ext. Editor
saves the current code into a temporary file which is then opened in the external editor.

* ### Import from temp. file
re-imports the contents of the same file back into OLy's editor.

------

![editor-right-01](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/editor-right-02.gif)

### Template
This dropdown box lets you choose a template on which your snippet will be based. 

Changing the template will complete the editor with the default code from the new template (only if you haven't yet applied changes in the editor pane). 

(See [Templates](https://github.com/openlilylib/LO-ly/wiki/Tutorial#templates) for more information OLy's template-based concept.)

If a template is found in a location other than the default template folder, this is indicated below the template dropdown box. This feature is described here:  
[Understanding templates - Include template in OLy object](https://github.com/openlilylib/LO-ly/wiki/Understanding-templates#include-template-in-oly-object)


### "Edit" button
Clicking this button opens a simple text editor that lets you modify the selected template or create a new one. Attention: Changes will affect every document on your system that uses this template, so be careful! 

### "Option" checkboxes

* ### Option 1
* ### Option 2
* ### Option 3
* ### Option 4

These checkboxes can "switch" sections of your template on or off.  
See [Understanding templates - "Option" checkboxes](https://github.com/openlilylib/LO-ly/wiki/Understanding-templates#option-checkboxes).

### Input fields

* ### Line Width
* ### Staff Size
* ### Custom 1
* ### Custom 2

These four fields provide access to certain sections of the current template.  
(See [Templates](https://github.com/openlilylib/LO-ly/wiki/Tutorial#templates) for more information OLy's template-based concept.)

The "**Default**" checkboxes below will get unmarked once you apply changes to those fields. Clicking on them brings back the default contents.

### "Ly Output" button
Every time LilyPond is called, its command line output will be stored in a file. This button opens a dialogue that displays the output from the last time LilyPond has been called.  
Here you can find any warnings or error messages that LilyPond has displayed.

### "Config" button
This button opens the [Configuration dialogue](https://github.com/openlilylib/LO-ly/wiki/Config#configuration-dialogue). 
### "LilyPond" button
This button calls LilyPond to render the contents of the editor window into musical notation. If an image file has been created, it will be inserted into the document. 

If LilyPond has reported errors or warnings, the editor will remain visible and LilyPond's messages will be displayed.   
As long as there are no messages from LilyPond, the editor window will disappear.  
In your office document, you should now see the musical snippet you've just created.

------


![editor-left-01](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/editor-left-02.gif)

## "Anchor" and "Wrap" options
(only for Writer documents)

Here you can pre-configure how LibreOffice / OpenOffice will treat the resulting image inside your text document.  
These options are the same as those you can apply to existing images inside the text.

## Keep size & crop settings

If you are editing an existing OLy object, this option makes OLy remember its dimensions and settings for eventually cropped edges. The same settings will be re-applied to the image after editing. 

This option can be helpful when you use the SVG file format which requires [manual cropping](https://github.com/openlilylib/LO-ly/wiki/SVG-Manual-cropping#svg-manual-cropping).

## Insert as separate images (system-by-system)

If your musical snippet consists of multiple lines (systems), OLy can insert them as separate images instead of one single image for the whole score. For details see [Advances features - Separate images](https://github.com/openlilylib/LO-ly/wiki/Advanced-features#insert-as-separate-images-system-by-system)

* ### from:
* ### to:

These fields allow [specifying a first and last image number to be inserted](https://github.com/openlilylib/LO-ly/wiki/Advanced-features#selecting-images). 

## Buttons at the bottom
### < (left arrow)
### > (right arrow)
When LilyPond reported errors during compilation, they are displayed at the bottom of the editor window.  
The blinking cursor will be placed at the location where LilyPond has found an error. 

Use the left / right arrow buttons here to switch to the previous / next error.

![editor-error-01](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/editor-error-01.png)


