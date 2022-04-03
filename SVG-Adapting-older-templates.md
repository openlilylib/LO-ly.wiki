# SVG: Adapting older templates

| *ANNOUNCEMENT* | 
| :---: |
| **OOoLilyPond has moved to a new repository:** |
| **https://github.com/OOoLilyPond** |
| **All past/present/future development can be found at the new location. The page you are viewing right here contains all development up to V. 1.0.1, but it will no longer be maintained.** |



If you have updated your templates during the installation of OLy 1.0.0 or later (with the "Restore templates" button) or this OLy version was the first you have ever installed, you can leave this page because there is nothing more to prepare.

If your templates come from an OLy version starting with 0.5 and you did not yet prepare the templates with an `[SVG]` in their name, here is some more work for you.

We now have to explicitely <a href="http://lilypond.org/doc/v2.19/Documentation/notation/fonts.html#entire-document-fonts">specify</a> the <a id=footnote1source>font families</a>[\*<sup>1</sup>](#footnote1). Therefore we need to go to the template folder (its location can be viewed in the OLy <em>Config</em> dialog) and manually edit the template files that have <em>[SVG]</em> in their name.
Inside the <code>paper{...}</code> section, there is a paragraph that has been prepared for that purpose:

<pre class="lilypond"><span class="lilypond-comment comment">% If LilyPond's default fonts are not installed and therefore "invisible" to other applications,
% you can define a replacement font here:

<span style="background-color: #ffd2aa;">%{</span><span style="background-color: #fff5aa;">
#(define fonts
   (make-pango-font-tree
    "TeXGyreSchola"           ; adjust this font name according to your needs
    "TeXGyreHeros"            ; adjust this font name according to your needs
    "TeXGyreCursor"           ; adjust this font name according to your needs
    (/ staff-height pt 20)))
</span><span style="background-color: #ffd2aa;">%}</span></span></pre>

The command itself is enclosed in <em>block comment</em> signs <code>%{</code> and <code>%}</code>. Putting a simple blank space between <code>%</code> and <code>{</code> will turn the first into an ordinary comment, and the code between them will become visible for LilyPond:

<pre class="lilypond"><b>% {</b>
<span class="scheme-scheme">#</span><span class="scheme-delimiter">(</span><span class="scheme-keyword keyword">define</span> <span class="scheme-scheme">fonts
   </span><span class="scheme-delimiter">(</span><span class="scheme-function function">make-pango-font-tree
    </span><span class="scheme-string string">"TeXGyreSchola"           </span><span class="scheme-comment comment">; adjust this font name according to your needs
    </span><span class="scheme-string string">"TeXGyreHeros"            </span><span class="scheme-comment comment">; adjust this font name according to your needs
    </span><span class="scheme-string string">"TeXGyreCursor"           </span><span class="scheme-comment comment">; adjust this font name according to your needs
    </span><span class="scheme-delimiter">(</span><span class="scheme-keyword keyword">/</span> <span class="scheme-scheme">staff-height pt</span> <span class="scheme-number value">20</span><span class="scheme-delimiter">)))
</span><b>%}</b></pre>

Now save the template and repeat the procedure with the other <em>[SVG]</em> templates.

If your templates date from OLy 0.5.0 to 0.5.3, the paragraph will rather look like this:

<pre class="lilypond"><span class="lilypond-comment comment">% If LilyPond's default fonts are not installed and therefore "invisible" to other applications,
% you can define a replacement font here:

% {
% for LilyPond 2.19.11 and older, it only works like this:
</span><span class="scheme-scheme">#</span><span class="scheme-delimiter">(</span><span class="scheme-keyword keyword">define</span> <span class="scheme-scheme">fonts
   </span><span class="scheme-delimiter">(</span><span class="scheme-function function">make-pango-font-tree
    </span><span class="scheme-string string">"Century Schoolbook"  </span><span class="scheme-comment comment">; adjust this font name according to your system
    </span><span class="scheme-string string">"sans-serif"
    "monospace"
    </span><span class="scheme-delimiter">(</span><span class="scheme-keyword keyword">/</span> <span class="scheme-scheme">staff-height pt</span> <span class="scheme-number value">20</span><span class="scheme-delimiter">)))
</span><span class="lilypond-comment comment">%}</span></pre>

In that case, just replace it by the code given above.

Phew! Now you should be able to use that SVG feature without further issues.

------

[\*<sup>1)</sup>](#footnote1source)
<a id="footnote1">Unfortunately</a>, the LilyPond developers decided to make another change after V. 2.18: <code>.svg</code> graphic files created by LilyPond 2.19 no more contain font names by default. Instead, they use aliases like "serif", "sans-serif" and "monospace". While there might be <a href="http://lilypond.1069038.n5.nabble.com/markup-sans-does-not-always-give-sans-serif-output-in-svgs-in-2-19-36-td187143.html">some reasons for that decision</a>, we are therefore required to make the adjustments described above.

To simplify this whole mess, as of version 1.0.0 OLy will assume that you have installed the necessary fonts as described in *[SVG formats: Providing fonts](https://github.com/openlilylib/LO-ly/wiki/SVG-formats-Providing-fonts#svg-formats-providing-fonts)*. All `[SVG]` and `[SVG -dcrop]` templates already contain the required declarations. 
[<sup>(back)</sup>](#footnote1source)