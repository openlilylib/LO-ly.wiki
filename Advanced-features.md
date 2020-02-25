# Advanced features

## Easier editing

Probably you are used to a particular text editor when working on LilyPond files. Of course you can use it for OLy templates as well. The path to the template files can be found (and changed) in the configuration dialog. 

![external editor](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/template-path-01.png)

Here you can also specify where your text editor's executable file is located. You can use any text editor like Mousepad, Notepad etc., but if you don't yet know <a href="http://frescobaldi.org/">Frescobaldi</a>, you really should give it a try.

Back in the main OLy window, another button might be useful: "Open as temp. file in Ext. Editor". It saves the <em>entire</em> snippet into a <code>*.ly</code> file - not only the contents of the "Code" field, but including the other fields and the "invisible" parts between them. This file is opened in the external editor you've specified before. If you use an IDE like Frescobaldi, you can instantly preview your changes.

![external editor](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/external-editor-01.png)

As soon as editing is finished, save your changes (without changing the file name). You can now close your external editor.

Back in OLy, hit the "Import from temp. file" button to load the updated file back into OLy. In the text fields you will recognize the changes you have applied. Hit the "LilyPond" button to insert the graphic into your document.

A word of caution: Only changes to the <em>Code,</em> <em>Line Width</em>, <em>Staff Size</em>, <em>Custom 1</em> and <em>Custom 2</em> fields are recognized. Changes to the "invisible" parts of the template are ignored! If you intend to modify those sections as well, you need to create a new template.

A very last word of caution: If you use a template that is modified or created by yourself, and you share your Office document with other collaborators, you have to share your template as well.

## Graphic file formats

## Insert as separate images (system-by-system)

## Include template in OLy object

## Batch button (only in Writer)