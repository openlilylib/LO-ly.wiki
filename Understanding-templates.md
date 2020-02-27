# Understanding templates

Templates are `*.ly` files that are located in OLy's template folder. You can view (and change) its location in the Config dialogue: see [Template path](https://github.com/openlilylib/LO-ly/wiki/Config#template-path).

## Input fields

As explained in the [tutorial](https://github.com/openlilylib/LO-ly/wiki/Tutorial#templates), each input field (Code, Line width, Staff size, Custom1, Custom2) has a corresponding pair of **tags** in the template:

<pre class="lilypond">
%{OOoLilyPond<b>Code</b>%}  ........  %{OOoLilyPond<b>End</b>%}
%{OOoLilyPond<b>LineWidth</b>%}  ...  %{OOoLilyPond<b>End</b>%}
#!OOoLilyPond<b>StaffSize</b>!#  ...  #!OOoLilyPond<b>End</b>!#
%{OOoLilyPond<b>Custom1</b>%}  .....  %{OOoLilyPond<b>End</b>%}
%{OOoLilyPond<b>Custom2</b>%}  .....  %{OOoLilyPond<b>End</b>%}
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

Of course, the "Code" section must be in use. All other tag pairs can be omitted if you don't need them. The example above does not use the "Custom2" tag pair. Then this field appears greyed out in the Editor window: 

<a href="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/oly-fields-01.png"><img class="aligncenter size-full wp-image-4673" src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/oly-fields-01.png" alt="oly-fields-01" width="509" height="439" /></a>

**If you want to past ordinary code from existing `*.ly`files** into OLy, use the template `Direct to LilyPond`. It only consists of a "Code" tag pair and contains no "invisible" parts at all. But please keep in mind that the resulting graphic should be **smaller than your paper size**.

There are two ways to achieve this: 

1. (The complicated way) In your LilyPond code, set `paper-width` and `paper-height` to appropriate values manually.

2. (The easier way) As in other templates, make use of <code>\include "lilypond-book-preamble.ly"</code>.

Most templates (the ones without <em>[SVG]</em> inside the file name) contain the line <code>\include "lilypond-book-preamble.ly"</code> which will make the compilation result in a cropped image. That means, any whitespace around the music is automatically removed. 

(In [SVG -dcrop] versions of OLy's templates, you won't find the "preamble" line. Here the cropping is achieved by calling LilyPond with an additional `-dcrop` parameter. 

## Editing templates

The "Edit" button  will open a new dialog where you can edit the current template. Optionally, you can save it under a new file name.

Be careful: Changing an existing template will affect **all** OLy objects that are based on it. Therefore it might be preferrable to choose a new name. 

OLy's Template editor window only has very limited capabilities. It will be much more comfortable to use a text editor of your choice. You can select all the text in the text field by pressing [Ctrl]-[A], copy it into the clipboard with [Ctrl]-[C] and paste it into your text editor - usually with [Ctrl]-[V]. After modifying, move it back to OLy's template editor window in the same way. 

You can have direct access to your template files by opening the template folder in your File Manager / Explorer. All `*.ly` files from there will be listed in OLy's template dropdown box. If you don't know where your template folder is located on your computer, open the Config dialogue and see [Template path](https://github.com/openlilylib/LO-ly/wiki/Config#template-path).



## Customizing captions for input fields

## "Option" checkboxes

## Include template in OLy object
