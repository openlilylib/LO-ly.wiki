# Tutorial

| *ANNOUNCEMENT* | 
| :---: |
| **OOoLilyPond has moved to a new repository:** |
| **https://github.com/OOoLilyPond** |
| **All past/present/future development can be found at the new location. The page you are viewing right here contains all development up to V. 1.0.1, but it will no longer be maintained.** |


This page will guide you through your first steps with OLy.

<h2>Launching for the first time</h2>

Here we go: Create a new Writer document and click the OLy button. 

![OLy button](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/oly-button-01.png)

At the very first launch you will get two message boxes telling you that some folders ("language" and "templates") have been created.  
Just click "OK" to close the message boxes. Next time they won't show up again.

Also don't worry if one message box says that LilyPond could not be executed. Again, just click "OK". We'll fix that in a moment.

Now you should see the OOoLilyPond Editor window.

![Editor two-buttons](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/editor-two-buttons-02.gif)

First, let's open the configuration dialog by clicking the "Config" button at the bottom.

A new window will pop up:

![Config basic](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/config-basic-04.gif)

Of course, you need to have LilyPond installed on your system. In the "LilyPond Executable" field, you need to specify the executable file for LilyPond. On startup, OLy has tried to guess its correct (default) location. If that didn't work, you already got an error message. In that case, you will have to correct it manually.

* For a **Windows** system, you need to know the program folder (probably  
<code>C:\Program Files (x86)\LilyPond</code> on 64-bit Windows or  
<code>C:\Program Files\LilyPond</code> on 32-bit Windows systems).  
In the subfolder <code>\usr\bin</code> you will find the executable file <code>lilypond.exe</code>. If you have installed LilyPond to a different location, enter it here. The "Select" button launches a dialogue that helps you to pick the right file. 

* If you are working with **Linux**, relax and smile. Usually, you simply need to specify <code>lilypond</code> as command, without any path settings. As far as I know, that also applies for the **Mac OS** family which is based on Unix as well.

For the moment, all remaining settings can be left at their default values. In case you've messed up anything, there's also a "Reset to Default" button.

At the right bottom, click "OK" to apply the settings and close the dialog. 

(If this results in an error message "LilyPond cannot be executed", you should re-open the Config dialog by clicking the "Config" button again and make sure that "LilyPond Executable" provides the correct command.)

<h2>How to work with OLy</h2>

Now you are back in the main Editor window. It contains some sample code, so just click the "LilyPond" button at the bottom right.

In the background, LilyPond is now translating the code into a <code>*.png</code> graphic file which will be inserted into Writer. The code itself is invisibly saved inside the document.

After a few seconds, the editor window should disappear, and a newly created image should show up. (If you are running LilyPond for the very first time _or_ if you have installed or removed some fonts, it can take significantly longer because LilyPond has to rebuild a _font cache_. Just have a little patience, this only applies to the first time.)

If you want to modify an existing OLy object, click on it to select it in Writer. Then, hit the "OLy" button.

![editor object](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/editor-object-02.gif)

The Editor window will show the code as it has been entered before. Here you can modify it, e.g. change some pitches (there's also no need to keep the comments) and click the "LilyPond" button again. OLy will generate a new image and replace the old one.

To insert a new OLy object, just make sure that no existing object is selected when hitting the "OLy" button.

In Writer, the OLy editor window offers you some "Anchor" and "Wrap" settings that determine how the resulting image will be placed into the text. These are the same settings you probably know from Writer when formatting images inside a text document.

<h2>Templates</h2>

In the Editor window, you might have noticed that you were not presented an entire LilyPond file, but only an excerpt of it. This is because OLy always works with a *template*. 

The concept of templates is to show you only relevant parts of a LilyPond file while other parts that don't need to be changed will not be displayed. 

Let's have a look at an example: The snippet you just created is based on the template <code>Default.ly</code>. The editor window and the template content look (more or less) like this:

<a href="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/oly-fields-02.gif"><img class="aligncenter size-full wp-image-4673" src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/oly-fields-02.gif" alt="oly-fields-01" width="509" height="439" /></a>  
<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/oly-template-05.svg">

In the Editor window, there are seven text fields: the big "Code" area on top, and six additional small fields named "Line Width", "Staff Size", "Custom 1", "Custom 2", "Custom 3" and "Custom 4" by default. They contain the template parts that are enclosed by <em>tags</em>, i.e. preceeded by <code>%{OOoLilyPond<strong>Code</strong>%}</code>, <code>%{OOoLilyPond<strong>LineWidth</strong>%}</code>, <code>%{OOoLilyPond<strong>StaffSize</strong>%}</code>, <code>%{OOoLilyPond<strong>Custom1</strong>%}</code>, <code>%{OOoLilyPond<strong>Custom2</strong>%}</code>, <code>%{OOoLilyPond<strong>Custom3</strong>%}</code> and <code>%{OOoLilyPond<strong>Custom4</strong>%}</code> respectively, each terminated by <code>%{OOoLilyPond<strong>End</strong>%}</code>.  
(Those tags themselves are ignored by LilyPond because they are comments.)

The last line changes the appearance of the editor window. It tells OLy to replace the "Custom 1" caption by "Transpose:". The comment (percent) sign at the beginning is necessary to keep the line invisible for LilyPond. As of version 0.5.12, OLy can use this mechanism to replace the caption of the _Line Width_, _Staff Size_, _Custom 1_, _Custom 2_, _Custom 3_ and _Custom 4_ Fields. Older OLy versions will simply ignore that.

All remaining parts of the template stay "invisible" to the user and cannot be changed. Don't worry, you can modify existing templates and create your own.

Below the code view, there is a dropdown field that lets you choose which template to use:

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/template-dropdown-03.gif">

Now you can select another template, compile (i.e. hit the "LilyPond" button) and see what you'll get. Just make sure you select templates *without* `SVG` in their name (they should only be used if you've switched to a SVG format, see [Advanced features - Other graphic file formats](https://github.com/openlilylib/LO-ly/wiki/Advanced-features#other-graphic-file-formats).)

Of course, different templates have different default code in their <em>Code</em> sections.
When switching the template, the code field always will update to the corresponding default code - as long as you haven't made any edits yet. However, this will not happen automatically if you already made any changes. To have your current code replaced anyway, click the "Default Code" checkbox.

If you want to modify templates or create your own, here is a detailed explanation of OLy's template concept: [Understanding templates](https://github.com/openlilylib/LO-ly/wiki/Understanding-templates#understanding-templates).

## Language settings

The language of the user interface can be changed by selecting a [language file](https://github.com/openlilylib/LO-ly/wiki/Config#language-file) in the Config dialog. 

At the moment, apart from English, there are translations into French, German and Spanish.

------

Up to here you have learned everything you need to know to use OLy. Now you can start creating exercise sheets, class test etc.  :-)

If you want to know what else OLy can offer you beyond that, you can continue reading here: [Advanced features](https://github.com/openlilylib/LO-ly/wiki/Advanced-features#advanced-features).