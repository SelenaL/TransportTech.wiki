# Enne optimeerimist
## Google PageSpeed
![googleenne](http://i57.tinypic.com/4q4cxf.jpg)
## Pingdom
![Pingdom](http://i59.tinypic.com/dfkktd.jpg)
![Pigdom2](http://i58.tinypic.com/687eas.jpg)

# Soovitatud lahendused
### 1.Optimize images

_Optimize the following images to reduce their size by 1.2MiB (30% reduction)._
_Losslessly compressing http://transporttech.cs.ut.ee/reka5.png could save 1.2MiB (30% reduction)._
_Losslessly compressing http://jackrugile.com/images/misc/noise-diagonal.png could save 18.4KiB (61% reduction)._

Võtsime soovitatud lahenduse kasutusele, kuna väiksemate piltide korral laeb leht kiiremini ning antud optimeerimine ei mõjutanud piltide visuaalset väljanägemist ka suurte resolutioonide korral. 

### 2.Eliminate render-blocking JavaScript and CSS in above-the-fold content 

Eemaldasime üleliigsed Javascripti failid, mida me ei kasutanud, kuid soovitatud lahendust me siiski kasutusele ei võtnud, kuna selleks oleks tulnud lisada inline CSS, millest meil soovitati hoiduda. 

### 3.Leverage browser caching

Antud probleemi soovitati lahendada .htaccsess faili abil ja seda me ka tegime. Lisasime oma projekti .htaccsess faili ning sinna faili read

> <IfModule mod_expires.c> 

> ExpiresActive On

> ExpiresByType image/jpg "access 1 year"

> ExpiresByType image/jpeg "access 1 year"

> ExpiresByType image/gif "access 1 year"

> ExpiresByType image/png "access 1 year"

> ExpiresByType text/css "access 1 month"

> ExpiresByType text/html "access 1 month"

> ExpiresByType application/pdf "access 1 month"

> ExpiresByType text/x-javascript "access 1 month"

> ExpiresByType application/x-shockwave-flash "access 1 month"

> ExpiresByType image/x-icon "access 1 year"

> ExpiresDefault "access 1 month"

> </IfModule>

Selle abil antakse veebilehitsejatele ette aeg, kaua resursse vahemälus hoida, tänu millele ei pea brauser neid pidevalt uuesti küsima.

# Pärast optimeerimist


Show how to fix
Eliminate render-blocking JavaScript and CSS in above-the-fold content

None of the above-the-fold content on your page could be rendered without waiting for the following resources to load. Try to defer or asynchronously load blocking resources, or inline the critical portions of those resources directly in the HTML.
Remove render-blocking JavaScript:
http://transporttech.cs.ut.ee/pilt.js
http://transporttech.cs.ut.ee/cufon-yui.js
http://transporttech.cs.ut.ee/ChunkFive_400.font.js
https://ajax.googleapis.com/ajax/libs/jquery/1.4.2/jquery.min.js
http://transporttech.cs.ut.ee/22r.js
Optimize CSS Delivery of the following:
http://fonts.googleapis.com/…css?family=Open+Sans:400,300,600,700,800
http://transporttech.cs.ut.ee/kujundus.css
Show how to fix
Consider Fixing:
Leverage browser caching
Show how to fix
Enable compression
Show how to fix
Minify JavaScript
Show how to fix
Minify HTML
Show how to fix
Minify CSS
Show how to fix