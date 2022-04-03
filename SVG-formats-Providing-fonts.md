# SVG formats: Providing fonts

| *ANNOUNCEMENT* | 
| :---: |
| **OOoLilyPond has moved to a new repository:** |
| **https://github.com/OOoLilyPond** |
| **All past/present/future development can be found at the new location. The page you are viewing right here contains all development up to V. 1.0.1, but it will no longer be maintained.** |



When using the `svg` or `svg [-dcrop]` format instead of the `png` format, it could happen to you that LilyPond's default text fonts appear to be replaced by <a id=footnote1source>different fonts</a>[\*<sup>1</sup>](#footnote1): 

<a href="http://lilypondblog.org/wp-content/uploads/2017/04/OLy02-Fonts-01.gif"><img src="http://lilypondblog.org/wp-content/uploads/2017/04/OLy02-Fonts-01-300x191.gif" alt="OLy02-Fonts-01" class="aligncenter size-medium wp-image-4762" width="300" height="191"></a>

To prevent that unwanted replacement, you need to have installed those three font families (each of them as regular, bold, italic and bold italic version):

* TeXGyreSchola
* TeXGyreHeros
* TeXGyreCursor

Please check if they are already available on your system. Probably they are not, so you will now have to **install them manually**:

If your LilyPond version starts with **2.19**, you can already find necessary files on your computer. If you have LilyPond **2.18.2** or older, you can download those files from the web. 

* **LilyPond 2.19:** look inside LilyPond's `otf` folder.

  * **on Linux systems:**
go to the folder `/usr/share/lilypond/2.19.83/fonts/otf/` (whereas `2.19.83` might have to be replaced by your actual version number),
  * **on Windows systems:**
inside your LilyPond program folder (typically `C:\Program Files (x86)\LilyPond` or `C:\Program Files\LilyPond`), go to the subfolder `\usr\share\lilypond\current\fonts\otf`.

* **LilyPond 2.18.2 and older:** You can download those font families from the web, e.g.
  * <a href="https://www.fontsquirrel.com/fonts/tex-gyre-schola">www.fontsquirrel.com/fonts/tex-gyre-schola</a>
  * <a href="https://www.fontsquirrel.com/fonts/tex-gyre-heros">www.fontsquirrel.com/fonts/tex-gyre-heros</a>
  * <a href="https://www.fontsquirrel.com/fonts/tex-gyre-cursor">www.fontsquirrel.com/fonts/tex-gyre-cursor</a> 

In either case, you now have twelve files matching the pattern `texgyre*.otf`. Those files now **have to be *installed*** by you. Usually, right-clicking on a `*.otf` file should bring up a context menu that contains an appropriate command, whether on Windows, Linux or Mac.

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/fonts-installation-02.png">

After that font installation procedure, **you are now ready** to use the **svg [-dcrop]** file format. 

------

### Appendix

This footnote gives some background information about that font problem. You won't miss anything important if you stop reading here. 

;-)



[\*<sup>1)</sup>](#footnote1source)
<a id="footnote1">For the above picture,</a> a simple <code>{c1^"What does this look like?"}</code> has been first rendered as <code>.png</code> image, second as <code>.svg</code>.

Now what has happened here?

In most cases, LilyPond is used to create <code>.pdf</code> files. Any font that is used will be <em>embedded</em> in the <code>.pdf</code> document. That means, it is displayed correctly, no matter if the font is installed on the target system or not.
This is <em>not</em> the case when creating <code>.svg</code> files: Having them displayed as intended requires to have the fonts <em>installed</em> on the system.

The thing is, even on <em>your</em> computer, LilyPond can use its own fonts without them being installed, so probably they are not. 

Which font files is LilyPond looking for? That depends on your LilyPond version.

<strong>Version 2.18.2 and earlier</strong>

According to the <a href="http://lilypond.org/doc/v2.18/Documentation/notation/fonts.html">2.18 Notation Reference</a>, the <em>roman</em> (serif) font defaults to "New Century Schoolbook".
Well, to be exact, it's the four files <code>CenturySchL-Bold.otf</code>, <code>CenturySchL-BoldItal.otf</code>, <code>CenturySchL-Ital.otf</code> and <code>CenturySchL-Roma.otf</code> which will show up as "Century Schoolbook L" font family.

Installing those four font files on your system might do the trick. On <strong>Linux</strong> (Ubuntu Studio 16.04) it worked well for me, but on <strong>Windows</strong> 7 only the bold and italic version were available to the system. So there must be a better solution. 

In addition, the <a href="http://lilypond.org/doc/v2.18/Documentation/notation/fonts.html">2.18 Notation Reference</a> tells that there are no default fonts for <em>sans</em> and <em>typewriter</em>, so different computers will produce different output. 

<strong>Version 2.19</strong>

In the <a href="http://lilypond.org/doc/v2.19/Documentation/notation/fonts.html">2.19 Notation Reference</a> you can see that LilyPond now provides fonts for all three font families: <em>roman</em>, <em>sans</em> and <em>typewriter</em> now default to "TeXGyreSchola", "TeXGyreHeros" and "TeXGyreCursor".

These are the fonts you are requested to install, see above. They work with old and new LilyPond versions.
[<sup>(back)</sup>](#footnote1source)
