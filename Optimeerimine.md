# Enne optimeerimist
## Google PageSpeed tulemused
![googleenne](http://i57.tinypic.com/4q4cxf.jpg)
## Pingdom tulemused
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

    <IfModule mod_expires.c> 
    ExpiresActive On
    ExpiresByType image/jpg "access 1 year"
    ExpiresByType image/jpeg "access 1 year"
    ExpiresByType image/gif "access 1 year"
    ExpiresByType image/png "access 1 year"
    ExpiresByType text/css "access 1 month"
    ExpiresByType text/html "access 1 month"
    ExpiresByType application/pdf "access 1 month"
    ExpiresByType text/x-javascript "access 1 month"
    ExpiresByType application/x-shockwave-flash "access 1 month"
    ExpiresByType image/x-icon "access 1 year"
    ExpiresDefault "access 1 month"
    </IfModule>

Selle abil antakse veebilehitsejatele ette aeg, kaua resursse vahemälus hoida, tänu millele ei pea brauser neid pidevalt uuesti küsima.

### 4. Minify CSS and HTML
Soovitati minimeerida CSS ja HTML failie. Võtsime lahenduse kasutusele, kuna tänu sellele võtavad CSS ja HTML failid vähem ruumi. CSSi minimeerimisel aitas Google PageSpeed, mis võimaldas alla laadida minimeeritud versiooni enda CSSist, HTMList kustutasime käsitsi tühjad read ära. 

### 5.Enable compression
Soovitati täiendada, .htaccsess faili, et resursse surutaks kokku. Võtsime kasutusele, kuna nii väheneb andmemaht ja suureneb lehe jõudlus. Lisasime .htaccsess faili järgmised read

    <filesMatch ".(css|js|x?html?|php)$">
    SetOutputFilter DEFLATE
    </filesMatch>

# Pärast optimeerimist
## Google PageSpeed tulemused
![googlep2rast](http://i58.tinypic.com/2wrjh29.jpg)
## Pingdom tulemused
![pidgeonfixed](http://i61.tinypic.com/i77x21.jpg)
![pingdom2](http://i61.tinypic.com/fwlpwy.jpg)
