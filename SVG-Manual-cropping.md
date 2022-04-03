# SVG: Manual cropping

| *ANNOUNCEMENT* | 
| :---: |
| **OOoLilyPond has moved to a new repository:** |
| **https://github.com/OOoLilyPond** |
| **All past/present/future development can be found at the new location. The page you are viewing right here contains all development up to V. 1.0.1, but it will no longer be maintained.** |



Standard templates in OLy make use of <code>include "lilypond-book-preamble.ly"</code>. This will <em>not</em> work with the <code>.svg</code> backend. Therefore, for every template there is a "[SVG]" version that works without <code>lilypond-book-preamble</code>. 

That means, however, there's no automatic **cropping** (removing empty whitespace around the musical snippet).
Those templates use the <em>Line Width</em> field for "paper" width, and a "paper" height must be specified as well:

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/image-height-02.gif">

After compiling, the resulting image will have <em>exactly</em> the intended dimensions:

<a href="http://lilypondblog.org/wp-content/uploads/2017/04/OLy02-Uncropped-Snippet-01.gif"><img src="http://lilypondblog.org/wp-content/uploads/2017/04/OLy02-Uncropped-Snippet-01-300x141.gif" alt="OLy02-Uncropped-Snippet-01" class="aligncenter size-medium wp-image-4747" width="300" height="141"></a>

To get rid of the unnecessary white margins, one could adjust the width and height values by trial-and-error and recompile several times. But I think it's much easier to manually crop the image by selecting it and hitting the appropriate button (or right-clicking it and choosing the "Crop" command from the context menu):

<a href="http://lilypondblog.org/wp-content/uploads/2017/04/OLy02-Cropping-01b.gif"><img src="http://lilypondblog.org/wp-content/uploads/2017/04/OLy02-Cropping-01b-300x157.gif" alt="OLy02-Cropping-01b" class="aligncenter size-medium wp-image-4755" width="300" height="157"></a>

The green dots turn into red cropping marks that can be dragged to a new position:

<a href="http://lilypondblog.org/wp-content/uploads/2017/04/OLy02-Cropping-02.gif"><img src="http://lilypondblog.org/wp-content/uploads/2017/04/OLy02-Cropping-02-300x133.gif" alt="OLy02-Cropping-02" class="aligncenter size-medium wp-image-4750" width="300" height="133"></a>

When editing an existing OLy object, you won't always have to repeat the cropping procedure. In the main OLy window, you can choose to keep the object's current size and crop settings:


<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/keep-size-02.gif">

In the <em>Config</em> dialog, you can specify if you want this option to be turned on or off by default. There are independent settings for Writer and Impress/Draw.