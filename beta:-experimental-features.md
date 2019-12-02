# Insert as separate images
If the snippet contains multiple lines, OLy can insert each of them as a separate image. 

However, there are some requirements:

* The snippet must include `lilypond-book-preamble.ly`. The preamble not only removes white borders but also produces separate image files. Instead of one file `OOoLilyPond.*` you get multiple files `OOoLilyPond-1.*`, `OOoLilyPond-2.*` etc. OLy inserts them and starts new paragraphs between them.
* For this to work, the "Anchor" setting must be "as character".
* File format must be "pdf to svg" (recommended) or "eps". (`lilypond-book-preamble.ly` only produces separate `eps` and `pdf` files.)

