# Understanding templates

| *ANNOUNCEMENT* | 
| :---: |
| **OOoLilyPond has moved to a new repository:** |
| **https://github.com/OOoLilyPond** |
| **All past/present/future development can be found at the new location. The page you are viewing right here contains all development up to V. 1.0.1, but it will no longer be maintained.** |



Templates are `*.ly` files that are located in OLy's template folder. You can view (and change) its location in the Config dialogue: see [Template path](https://github.com/openlilylib/LO-ly/wiki/Config#template-path).

## Input fields

As explained in the [tutorial](https://github.com/openlilylib/LO-ly/wiki/Tutorial#templates), each input field (Code, Line width, Staff size, Custom1, Custom2, Custom3, Custom4) has a corresponding pair of **tags** in the template:

<pre class="lilypond">
%{OOoLilyPond<b>Code</b>%}  ........  %{OOoLilyPond<b>End</b>%}
%{OOoLilyPond<b>LineWidth</b>%}  ...  %{OOoLilyPond<b>End</b>%}
#!OOoLilyPond<b>StaffSize</b>!#  ...  #!OOoLilyPond<b>End</b>!#
%{OOoLilyPond<b>Custom1</b>%}  .....  %{OOoLilyPond<b>End</b>%}
%{OOoLilyPond<b>Custom2</b>%}  .....  %{OOoLilyPond<b>End</b>%}
%{OOoLilyPond<b>Custom3</b>%}  .....  %{OOoLilyPond<b>End</b>%}
%{OOoLilyPond<b>Custom4</b>%}  .....  %{OOoLilyPond<b>End</b>%}
</pre>

Whatever is enclosed by such a pair of tags will be displayed and can be edited in the corresponding field of the OLy Editor window. 

<pre class="lilypond"><span class="lilypond-command function">\transpose</span> <b><span class="lilypond-comment comment" style="background-color: #ffd2aa;"><u>%{OOoLilyPondCustom1%}</u></span><span style="background-color: #fff5aa;">c c</span><span style="background-color: #fff5aa;">'</span><span class="lilypond-comment comment" style="background-color: #ffd2aa;"><u>%{OOoLilyPondEnd%}</u></b>
</span><span class="lilypond-delimiter keyword">{
  </span><b><span style="background-color: #ffd2aa;"><u>%{OOoLilyPondCode%}</u></span><span style="background-color: #fff5aa;">
  \key </span><span style="background-color: #fff5aa;">e</span><span style="background-color: #fff5aa;"> \major 
  </span><span style="background-color: #fff5aa;">e</span><span style="background-color: #fff5aa;">8 </span><span style="background-color: #fff5aa;">fis gis e fis</span><span style="background-color: #fff5aa;">8 </span><span style="background-color: #fff5aa;">b</span><span style="background-color: #fff5aa;">,</span><span style="background-color: #fff5aa;">4. </span><span style="background-color: #fff5aa;">| 
  </span><span style="background-color: #fff5aa;">e</span><span style="background-color: #fff5aa;">2</span><span style="background-color: #fff5aa;">\fermata </span><span style="background-color: #fff5aa;">\bar </span><span style="background-color: #fff5aa;">"|."
  </span><span style="background-color: #ffd2aa;"><u>%{OOoLilyPondEnd%}</u>
</span></b><span class="lilypond-delimiter keyword">}

</span><span class="lilypond-keyword keyword">\include</span> <span class="lilypond-string string">"lilypond-book-preamble.ly"
</span><span class="scheme-scheme">#</span><span class="scheme-delimiter">(</span><span class="scheme-function function">set-global-staff-size</span> <b><span style="background-color: #ffd2aa;"><u>#!OOoLilyPondStaffSize!#</u></span><span style="background-color: #fff5aa;"> 20 </span><span style="background-color: #ffd2aa;"><u>#!OOoLilyPondEnd!#</u></span></b><span class="scheme-delimiter">)

</span><span class="lilypond-keyword keyword">\paper</span> <span class="lilypond-delimiter keyword">{
  </span><span class="scheme-scheme">#</span><span class="lilypond-variable variable">ragged-right</span> = <span class="scheme-scheme">##t
  </span><span class="lilypond-variable variable">line-width</span> = <b><span style="background-color: #ffd2aa;"><u>%{OOoLilyPondLineWidth%}</u></span><span style="background-color: #fff5aa;">17</span><span style="background-color: #fff5aa;">\cm</span><span style="background-color: #ffd2aa;"><u>%{OOoLilyPondEnd%}</u>
</span></b><span class="lilypond-delimiter keyword">}

</span><span class="lilypond-keyword keyword">\layout</span> <span class="lilypond-delimiter keyword">{
  </span><span class="lilypond-variable variable">indent</span> = <span class="scheme-scheme">#</span><span class="scheme-number value">0
  </span><span class="lilypond-keyword keyword">\context</span> <span class="lilypond-delimiter keyword">{
    </span><span class="lilypond-context">\Score
    </span><span class="lilypond-keyword keyword">\remove</span> <span class="lilypond-string string">"Bar_number_engraver"
  </span><span class="lilypond-delimiter keyword">}
}
</span>
<b><span class="lilypond-comment comment" style="background-color: #ffd2aa;">% <u>%{OOoLilyPondCustom1Label%}</u></span><span style="background-color: #fff5aa;">Transpose:</span><span style="background-color: #fff5aa;"></span><span class="lilypond-comment comment" style="background-color: #ffd2aa;"><u>%{OOoLilyPondEnd%}</u></b>
</pre>

When you hit the "LilyPond" button, OLy inserts the contents of the editor fields at their position in the template and saves all this to a file `OOoLilyPond.ly`. Then LilyPond is called to compile this file to an image which is then inserted into your document. 

Of course, the "Code" section must be in use. All other tag pairs can be omitted if you don't need them. The example above does not use the "Custom2" to "Custom4" tag pairs. Then those field appear greyed out in the Editor window: 

<a href="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/oly-fields-01.png"><img class="aligncenter size-full wp-image-4673" src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/oly-fields-02.gif" alt="oly-fields-01" width="509" height="439" /></a>

**If you want to paste ordinary code from existing `*.ly`files** into OLy, use the template `Direct to LilyPond`. It only consists of a "Code" tag pair and contains no "invisible" parts at all. But please keep in mind that the resulting graphic should be **smaller than your paper size**.

There are two ways to achieve this: 

1. (The complicated way) In your LilyPond code, set `paper-width` and `paper-height` to appropriate values manually.

2. (The easier way) As in other templates, make use of <code>\include "lilypond-book-preamble.ly"</code>.

Typical templates (the ones without `SVG` inside the file name) contain the line <code>\include "lilypond-book-preamble.ly"</code> which will make the compilation result in a cropped image. That means, any whitespace around the sheet music is automatically removed. 

(In [SVG -dcrop] versions of OLy's templates, you won't find the "preamble" line. Here the cropping is achieved by calling LilyPond with an additional `-dcrop` parameter. With [SVG] templates, there is no cropping.)




## Editing templates

The "Edit" button  will open a new dialog where you can edit the current template. Optionally, you can save it under a new file name.

![editor object](https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/template-editor-01.png)

Be careful: Changing an existing template will affect **all** OLy objects that are based on it. Therefore it might be preferrable to choose a new name. 

OLy's Template editor window only has very limited capabilities. It will be much more comfortable to use a text editor of your choice. You can select all the text in the text field by pressing [Ctrl]-[A], copy it into the clipboard with [Ctrl]-[C] and paste it into your text editor - usually with [Ctrl]-[V]. After modifying, move it back to OLy's template editor window in the same way. 

You can have direct access to your template files by opening the template folder in your File Manager / Explorer. All `*.ly` files from there will be listed in OLy's template dropdown box. If you don't know where your template folder is located on your computer, open the Config dialogue and see [Template path](https://github.com/openlilylib/LO-ly/wiki/Config#template-path).

## How to use tags

When you create templates of your own, make sure you have a LilyPond file that compiles without errors. The part of your code that you want to be accessible through the big editor pane in the OLy window must be enclosed in the tag pair  
<code>%{OOoLilyPond<b>Code</b>%}  ...  %{OOoLilyPond<b>End</b>%}</code>. If you want to use the small text fields, do the same with the `LineWidth`, `StaffSize`, `Custom1`, `Custom2`, `Custom3`  and `Custom4` tag pairs. 

The tags themselves don't disturb your Ly file because they are **block comments**, that means anything between the character sequence `%{` and `%}` is ignored by LilyPond upon compilation.

You might have noticed above that the "StaffSize" tag pair looks somewhat different:  
<code><b>#!</b>OOoLilyPondStaffSize<b>!#</b>  ...  <b>#!</b>OOoLilyPondEnd<b>!#</b></code>

The sequences `#!` and `!#` are the ***scheme*** block comments. This is required because a line like  
`#(set-global-staff-size 20)` is a command in *scheme* (a programming language that you don't necessarily have to love, but that you cannot avoid either when working with LilyPond).

Therefore, no matter if your templates use the <code><b>#!</b>OOoLilyPond...<b>!#</b></code> or <code><b>%{</b>OOoLilyPond...<b>%}</b></code> writing, OLy will use the *scheme* version for the "StaffSize" tags and the normal version for anything else.

## Input fields can be turned to checkboxes

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/custom-field-02.gif">

The six input fields _Line Width_, _Staff Size_, _Custom 1_, _Custom 2_, _Custom 3_ and _Custom 4_ will change from text input fields to checkboxes if they are filled with a boolean value (`##t` or `##f`) AND if the current template intends to use a boolean value there. This can be helpful for usages like  
`ragged-right = %{OOoLilyPondCustom2%}##t%{OOoLilyPondEnd%}`  
which can now be treated like this:

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/custom-checkbox-04.gif">

As setting the staff size in LilyPond requires a scheme command, the *Staff Size* field uses scheme block comments `#!` and `!#`. Therefore, when turned into a checkbox, it also produces the scheme versions of boolean values: `#t` and `#f`.



## Customizing captions for input fields


<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/custom-fields-unlabeled-04.gif"> 

The captions of the four input fields can be customized inside the template using the new `OOoLilyPond...Label` command. For example, to change the "Custom 1" caption into "Transpose:", put the following line into the template code:  
<code>% <b>%{OOoLilyPondCustom1Label%}</b>Transpose:<b>%{OOoLilyPondEnd%}</b></code>

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/custom-fields-labeled-03.gif">

Similar tag pairs also exist for the "LineWidth", "StaffSize" and "Custom2" to "Custom4" fields:

<pre class="lilypond">
% <b>%{OOoLilyPondLineWidthLabel%}</b> ... <b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondStaffSizeLabel%}</b> ... <b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondCustom2Label%}</b> ..... <b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondCustom3Label%}</b> ..... <b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondCustom4Label%}</b> ..... <b>%{OOoLilyPondEnd%}</b>
</pre>



* The comment sign `%` at the beginning of the line is necessary because otherwise the `Transpose:` string would be "visible" to LilyPond and certainly cause a compilation error. 
* `OOoLilyPond` tags cannot be nested, so the above `OOoLilyPond...Label` command cannot be used inside another tag pair, e.g. the `OOoLilyPondCode` section.



## "Option" checkboxes

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/options-unlabeled-03.gif">

In addition to the input fields, there are four checkboxes that produce the boolean values `True` or `False`.
Those values can "switch" sections of code on or off. For example, any code between the two tags `%{OOoLilyPondOption3True%}` and `%{OOoLilyPondEnd%}` will stay visible to LilyPond if *Option 3* is `True`. It will be commented out using block comments `%{` and `%}` if *Option 3* is `False`. Therefore it must not contain any further block comment signs.

Likewise, code between the tags `%{OOoLilyPondOption3False%}` and `%{OOoLilyPondEnd%}` will stay visible to LilyPond if *Option 3* is `False` and will be commented out if *Option 3* is `True`.

You can use both those pairs of tags in a template, but none of them can be used multiple times. 

Here is a (simplified) example from a [demo template](https://raw.githubusercontent.com/openlilylib/LO-ly/master/extension/templates/2.12/School%20Demo.ly). When *Option 3* is set to `True`, this is what will be passed to LilyPond:


<pre id="document"><b>\layout {
  \context {
    \Staff</b>
<span class="lilypond-comment comment">    %{OOoLilyPond<u>Option3False</u>%}</span><span class="lilypond-keyword keyword"><b>%{ </b>\remove</span> <span class="lilypond-string string">"Time_signature_engraver"<b> %}</b></span><span class="lilypond-comment comment">%{OOoLilyPondEnd%}</span><span class="lilypond-comment comment">
    %{OOoLilyPond<u>Option3True</u>%}</span><span class="lilypond-keyword keyword"><b>\numericTimeSignature</b></span><span class="lilypond-comment comment">%{OOoLilyPondEnd%}</span>
<b>  }
}</b></pre>

With *Option 3* set to `False`, you will get

<pre id="document"><b>
\layout {
  \context {
    \Staff</b>
<span class="lilypond-comment comment">    %{OOoLilyPond<u>Option3False</u>%}</span><b><span class="lilypond-keyword keyword">\remove</span> <span class="lilypond-string string">"Time_signature_engraver"</span></b><span class="lilypond-comment comment">%{OOoLilyPondEnd%}</span>
<span class="lilypond-comment comment">    %{OOoLilyPond<u>Option3True</u>%}</span><span class="lilypond-keyword keyword"><b>%{ </b>\numericTimeSignature<b> %}</b></span><span class="lilypond-comment comment">%{OOoLilyPondEnd%}</span><b>
  }
}</b></pre>

The captions for option checkboxes can be customized in the same way as for the input fields described above:

<pre id="document">
% <b>%{OOoLilyPondOption1Label%}</b>Bar numbers<b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondOption2Label%}</b>Bars<b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondOption3Label%}</b>Time sig.<b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondOption4Label%}</b>Stems<b>%{OOoLilyPondEnd%}</b>
</pre>

Again, don't forget the comment sign `%` at the beginning of the line. 

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/options-labeled-05.gif">

A similar mechanism is used for providing a default value in the template:

<pre id="document">
% <b>%{OOoLilyPondOption1Value%}</b>##f<b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondOption2Value%}</b>##t<b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondOption3Value%}</b>##f<b>%{OOoLilyPondEnd%}</b>
% <b>%{OOoLilyPondOption4Value%}</b>##t<b>%{OOoLilyPondEnd%}</b>
</pre>

A word on backwards compatibility: Can templates that contain those new tags be used with older OLy versions? Short answer: It depends. 

Versions up to 0.5.12 don't know those new "Option" tags. They will ignore the tag pairs as well as the code enclosed by them. This will only be a problem if both tag pairs (...True and ...False) for a checkbox are in use and must not both be omitted at the same time. 


## Include template in OLy object

It's also possible to include a template inside the OLy object (the config dialogue offers you a checkbox to switch on this feature).

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/include-template-checkbox-02.gif">

If you send your document to someone else, now you don't have to worry about missing templates.

To save an included template as `*.ly` file again, click the "Edit" button at the template section of the OLy Editor window. The template editor opens and shows the content of the template. Here you can modify it and save it under the default name or a new name. 

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/template-included-02.gif">

Below the "Template" field, OLy will indicate if the template is found in a location other than the template folder, i.e. a subfolder or the containing LO document's folder or included in the OLy object.  
There is also a hint if no template with the given name is found.

If you have old templates that you don't actively use anymore, but which might still be needed for older documents, you can put them in an subfolder of your regular template folder. They won't be shown in the template list of the editor window, but OLy will still find them if an object needs them.

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/template-subfolder-02.gif">

When an OLy object is opened for editing, OLy will look for a template with a matching name in the following order: 

1. Templates that are included in the object have highest priority. They will be used even if a template with the same name can be found inside the template folder. 
2. Next, OLy checks if a matching template file can be found in the folder where the LibreOffice / OpenOffice document file is stored. Templates that are located there will also have priority over the built-in ones. 
3. Now OLy looks in its regular template folder. 
4. If the template folder does not contain a matching file, its subfolders will be scanned.

You can also directly type in a template's name. This also works with templates in subfolders or the LO document's folder.
