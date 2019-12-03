The features described here are still in development state. They are not yet available in a release.

# Insert as separate images
If the snippet contains multiple lines, OLy can insert each of them as a separate image. 

However, there are some requirements:

* The snippet must include `lilypond-book-preamble.ly`. The preamble not only removes white borders but also produces separate image files. Instead of one file `OOoLilyPond.*` you get multiple files `OOoLilyPond-1.*`, `OOoLilyPond-2.*` etc. OLy inserts them and starts new paragraphs between them.
* For this to work, the "Anchor" setting must be "as character".
* File format must be "pdf to svg" (recommended) or "eps". (`lilypond-book-preamble.ly` only produces separate `eps` and `pdf` files.)

A checkbox in the OLy Editor window lets you choose whether you want your snippet to be inserted as separate images. In the Config dialogue, you can specify a default setting which will be applied to new snippets. (Oly will not change this setting for existing snippets by itself.)

The contents of the Editor fields (code, staff size, line width etc.) is stored in each of the images belonging to the snippet, so you won't lose anything if some of the images are erased. 

To edit such a multi-image snippet, just select *one* of its images and click the OLy button, perform your changes and click the LilyPond button as usual. After compiling, OLy will detect all images belonging to the snippet (except for the one you selected) and erase them (as well as the line breaks between them). After that, the newly created images are inserted at the cursor position. 

Multi-image objects have a timestamp (date and time) indicating when the Ly file was compiled. Images with the same timestamp are assumed to belong to the same object. 

Attention, there is a trap: If you copy an image from a multi-image object, it still has the same timestamp as the "original". When you edit and compile it, only the "original" image that you copied will remain, the other images that belong to the original object will disappear. Don't worry: The "copy" you just compiled now has a new timestamp. You can now re-compile the remaining image from the "original" object to get the missing images back. Now both object are complete again. 

# Include template in OLy object
It's now posible to include a template inside the OLy object (the config dialogue offers you a checkbox to switch on this feature).

If you send your document to someone else, now you don't have to worry about missing templates.

To save an included template as `*.ly` file again, click the "Edit" button at the template section of the OLy Editor window. The template editor opens and shows the content of the template. Here you can modify it and save it under the default name or a new name. 

