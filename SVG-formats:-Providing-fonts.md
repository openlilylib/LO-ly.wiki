# SVG formats: Providing fonts

When using the `svg` or `svg [-dcrop]` format instead of the `png` format, it could happen to you that LilyPond's default text fonts appear to be replaced by different fonts: 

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

<img src="https://raw.githubusercontent.com/KlausBlum/OLy-resources/master/images/fonts-installation-01.png">

After that font installation procedure, **you are now ready** to use the **svg [-dcrop]** file format. 
