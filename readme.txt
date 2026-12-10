--- HTML ---

1. Kaj pomeni kratica HTML?
    HyperText Markup Language

2. Kateri je osnovni namen jezika HTML pri razvoju spletnih strani?
    Opisuje strukturo in pomen vsebine spletnih strani.

3. Katera deklaracija mora biti zapisana v prvi vrstici vsakega veljavnega HTML5 dokumenta?
    <!DOCTYPE html>

4. Cemu sluzi deklaracija "<!DOCTYPE html>"?
    Brskalniku sporoca, da je dokument napisan v HTML5, zato ga prikaze v standardnem nacinu namesto v "quirks" nacinu, ki posnema stare brskalnike.

5. Kateri krovni korenski element zaobjema celotno kodo spletne strani?
    <html>

6. Kaksna je bistvena razlika med vlogo elementa "<head>" in elementa "<body>"?
    <head> vsebuje metapodatke, ki se ne prikazejo na strani, medtem ko <body> vsebuje zgolj vidno vsebino.

7. Kateri element znotraj glave dokumenta doloca naslov, ki se izpise na zavihku brskalnika?
    <title>

8. S katerim elementom oznacimo najpomembnejsi (glavni) naslov na strani?
    <h1>

9. Koliko hierarhicnih nivojev naslovov ponuja HTML in kateri nivo predstavlja najmanj pomemben naslov?
    6 nivojev (<h1> do <h6>), najmanj pomemben je <h6>.

10. Kateri element uporabljamo za oznacevanje navadnih odstavkov besedila?
    <p>

11. Katero prazno (samozapiralno) znacko uporabimo za enojni prelom vrstice znotraj odstavka?
    <br>

12. Kateri element vrine vodoravno crto oziroma tematski prelom v vsebini?
    <hr>

13. Kateri element uporabljamo za ustvarjanje "hipertekstovnih" povezav?
    <a>

14. Kateri atribut elementa "<a>" doloca ciljni spletni naslov (URL) povezave?
    href

15. Kako v kodi HTML pravilno zapisemo komentar?
    <!-- to je komentar -->

16. Katera dva atributa sta obvezna pri elementu "<img>" za pravilen in veljaven prikaz slike?
    "src" in "alt"

17. Kaj je primarna vloga atributa "alt" pri sliki?
    Je nadomestno besedilo, ce slike ni mogoce prikazati.

18. Kateri element uporabimo za izdelavo neurejenega seznama (z alinejami)?
    <ul>

19. Kateri element uporabimo za izdelavo urejenega (ostevilcenega) seznama?
    <ol>

20. Kateri element predstavlja posamezno postavko znotraj poljubnega seznama?
    <li>

21. Kaj je znacilnost blokovnih "block-level" elementov glede preloma in sirine?
    Zacnejo se v novi vrstici in privzeto zavzamejo celotno razpolozljivo sirino nadrejenega elementa. Sirino in visino jim lahko nastavimo.

22. Kaj je znacilnost vrsticnih "inline" elementov glede preloma in sirine?
    Ne zacnejo nove vrstice, tecejo znotraj besedila in zavzamejo le toliko sirine, kot jo potrebuje vsebina. Sirine in visine jim ne moremo nastavljati.

23. Kateri genericni blokovni element najpogosteje uporabljamo za zdruzevanje drugih elementov?
    <div>

24. Kateri genericni vsticni element uporabljamo za oblikovanje ali manipulacijo dela besedila znotraj odstavka?
    <span>

25. Kje v kodi vedno zapisemo atribute elementa?
    V odpiralni znacki elementa, za njegovim imenom, npr.: <a href="...">.

26. Kako zapisemo posebno HTML entiteto za nelomljivi presledek?
    &nbsp;

27. Kateri element predstavlja krovni okvir za tabelo?
    <table>

28. Kateri element definira posamezno vrstico v tabeli?
    <tr>

29. Kateri element definira navadno podatkovno celico v tabeli?
    <td>

30. Kateri element definira naslovno celico v tabeli (privzeto krepka in sredinsko poravnana pisava)?
    <th>

31. Kaksna je razlika med elementoma "<b>" in "<strong>"
    <b> je zgolj vizualno krepko (brez dodatnega pomena). <strong> pomeni, da je vsebina semanticno pomembna, zato jo bralniki zaslona lahko poudarijo. Brskalnik obe prikaze krepko.

32. Kaksna je razlika med elementoma "<i>" in "<em>"
    <i> je posevno besedilo brez poudarka (tuje besede, strokovni izrazi, misli). <em> pomeni poudarek v pomenu (emphasis), ki spremeni naglas stavka in ga prepoznajo bralniki zaslona.

33. Pojasni delovanje in namen elementov "<sub>" in "<sup>" ter navedi primer za vsakega.
    <sub> prikaze besedilo kot podpisano (spodaj), <sup> pa kot nadpisano (zgoraj): H2O in x^2

34. Kako z elementom "<a>" odpremo povezavo v novem zavihku in kateri zascitni atribut moramo ob tem dodati?
    Z atributom target="_blank" (nov zavihek), ob tem pa dodamo rel="noopener noreferrer" (zascitni atribut).
        <a href="https://www.vegova.si" target="_blank" rel="noopener noreferrer">Vegova</a>

35. Kaj je sidrna povezava (zaznamek / *bookmark*) in kako jo vzpostavimo v kodi?
    Povezava na dolocen del iste ali druge strani. Cilju dodamo id povezavi pa href="#id".
        <a href="#kontakt">Pojdi na kontakt</a>
        ...
        <h2 id="kontakt">Kontakt</h2>

36. Napisi kodo za povezavo, ki ob kliku odpre privzeti e-postni program z naslovom 'tajnistvo@vegova.si'.
    <a href="mailto:tajnistvo@vegova.si">Pisite nam</a>

37. Napisi kodo za povezavo, ki na mobilni napravi omogoca neposreden klic na neko telefonsko stevilko, npr. "+38612345678".
    <a href="tel:+38612345678">Poklicite nas</a>

38. Opisi strukturo in namen opisnega seznama "<dl>". Iz katerih pod gradnikov je sestavljen?
    Uporablja se za pare izraz-opis (slovar). Sestavljen je iz:
    * <dt> - izraz (definition term)
    * <dd> - opis (definition description)
        <dl>
            <dt>HTML</dt>
            <dd>Program za izdelavo spletnih strani</dd>
        </dl>

39. Zakaj je priporocljivo pri elementu "<img>" vedno eksplicitno navesti atributa "width" in "height"?
    Brskalnik tako vnaprej rezervira prostor za sliko, zato se vsebina med nalaganjem ne premika.

40. Kaj stori atribut /loading="lazy"/ pri sliki in zakaj izboljsa delovanje spletisca?
    Brskalnik nalozi sliko sele, ko se pribliza vidnemu obmocju. Tako zmanjsa zacetno kolicino prenesenih podatkov in pospesi nalaganje strani.

41. Kako v tabeli vertikalno zdruzimo tri sosednje celice v isti vrstici? Navedi primer znacke.
    Z atributom colspan:
        <td colspan="3">Zdruzena celica</td>

42. Kako v tabeli vertikalno zdruzimo celico skozi dve vrstici? Navedi primer znacke.
    Z atributom rowspan:
        <td rowspan="3">Zdruzena celica</td>

43. Katere tri strukturne sklope tabele poznamo in kaksen je njihov pomen za dostopnost?
    * <thead> - naslovi stolpcev
    * <tbody> - podatki
    * <tfoot> - povzetki

44. Cemu sluzi atribut "scope" pri celici "<th>" in kateri dve vrednosti najpogosteje zavzame?
    Doloca, ali <th> celica sluzi kot glava za stolpec, vrstico oz. skupino stolpcev, vrstic. Najpogostejsi vrednosti sta col in row

45. Kako element "<label>" pravilno povezemo z vnosnim poljem "<input>"? Napisi primer.
    Z atributoma for in id.
        <label for="ime">Ime:</label>
        <input type="text" id="ime" name="ime">

46. Zakaj atribut "placeholder" v obrazcih ne more nadomestiti elementa "<label>"?
    Ker izgine, ko uporabnik zacne tipkati, ima slab kontrast, ni zanesljivo prebran z bralniki zaslona in ne povecuje klikalnega obmocja polja.

47. Kako zagotovimo, da lahko uporabnik v skupini izbirnih gumbov /type="radio"/ izbere natanko eno moznost.
    Vsi gumbi v skupini morajo imeti enak atribut name, vsak pa drugacen value.

48. Kaksna je vloga elementov "<fieldset>" in "<legend>" v spletnih obrazcih?
    <fieldset> zdruzuje sorodna polja obrazca v skupino, <legend> pa ji doda naslov (opis). Izboljsa preglednost in dostopnost, saj bralnik zaslona ob vsakem polju pove tudi naslov skupine.

49. Napisi kodo za spustni meni "<select>", ki vsebuje dve moznosti: "Vegova" in "Druga sola".
    <select name="sola">
        <option value="vegova">Vegova</option>
        <option value="druga">Druga sola</option>
    </select>

50. Kaj omogoca element "<datalist>" v kombinaciji z elementom "<input>"?
    Ponudi seznam predlogov za <input> (samodejno dopolnjevanje), uporabnik pa lahko vpise tudi poljubno vrednost. Povezava poteka prek list in id.

51. Pojasni razliko med atributoma "readonly" in "disabled" pri vnosnem polju obrazca.
    * readonly: polja ni mogoce urejati, a je fokusirano in se poslje z obrazcem.
    * disabled: polje je neaktivno, ni fokusirano in se ne poslje z obrazcem.

52. Kaj stori atribut "required" pri vnosnem polju obrazca?
    Polje mora biti izpolnjeno, sicer brskalnik prepreci oddajo obrazca in prikaze opozorilo.

53. Kako deluje atribut "pattern" pri vnosnem polju "<input>"?
    Vrednost polja mora ustrezati podanemu regularnemu izrazu, sicer validacija ne uspe.
        <input type="text" pattern="[0-9]{4}" title="4 stevke">

54. Katere spremembe moramo narediti na obrazcu, ce zelimo omogociti varno nalaganje.
    Obrazec mora uporabljati method="post" in enctype="multipart/form-data", polje pa type="file". Streznik mora datoteke dodatno preveriti, spletisce pa naj uporablja HTTPS.
        <for method="post" enctype="multipart/form-data">
            <input type="file" name="datoteka"
        </form>

55. Razlozi pomen meta oznake <meta name="viewport" content="width=device-width, initial-scale=1.0">
    Sirino strani nastavi na sirino naprave (width=device-width) in zacetni zoom na 100% (initial-scale=1.0). Brez oznake viewport mobilni brskalniki spletno stran prikazejo kot pomanjsano namizno razlicico.

56. Zakaj v "<head>" vedno vkljucimo "<meta charset="UTF-8">"?
    Doloca kodiranje znakov, da se pravilno prikazejo sumniki (c,s,z) in drugi posebni znaki. Postaviti ga je treba cim visje v <head>.

57. Napisi primer kode za vkljucitev zunanjega CSS sloga in ikone spletisca "favicon" v glavi.
        <head>
            <link rel="stylesheet" href="style.css">
            <link rel="icon" href="favicon.ico" type="image/x-icon">
        </head>

58. Kaksna je razlika med atributoma "async" in "defer" pri vkljucevanju zunanje JavaScript skripte?
    * async: skripta se nalozi vzporedno in se izvede takoj, ko je prenesena (vrstni red ni zagotovljen, lahko prekine razclenjevanje).
    * defer: skripta se nalozi vzporedno, izvede pa sele po razclenitvi dokumenta in to po vrstnem redu v kodi.

59. Cemu sluzi element "<noscript>"?
    Vsebina se prikaze samo, ce je JavaScript izklopljen ali ni podprt (npr. opozorilo uporabniku).

60. Kako s semanticnimi znackami pravilno povezemo sliko z njenim opisnim podnapisom? Napisi kodo.
        <figure>
            <img src="slika.jpg" alt="Opis slike">
            <figcaption>Slika 1: Sola Vegova</figcaption>
        </figure>

61. Cemu sluzi element "<time>" in zakaj vsebuje atribut "datetime"?
    Oznacuje datum ali cas. Atribut datetime vsebuje strojno berljiv zapis (ISO format), medtem ko je vsebina lahko cloveku prijazna oblika
        <time datetime="2026-11-04">4. november 2026</time>

62. Kateri podatki sodijo v element "<address>" in kaj vanj ne sodi?
    Vsebuje kontaktne podatke avtorja ali lastnika dokumenta/clanka (e-posta, telefon, naslov, povezave). Ne sodi vanj poljuben naslov ali drugo nepovezano besedilo, ki ni kontaktni podatek za avtorja/lastnika

63. Kako deluje par elementov "<details>" in "<summary>" brez uporabe programske kode JavaScript?
    <summary> je vidni naslov, <details> pa skrije preostalo vsebino, ki se ob kliku razpre/zapre. Brskalnik to izvede sam, brez JavaScripta.
        <details>
            <summary>Vec</summary>
            <p>Skrita vsebina.</p>
        </details>

64. Katero kombinacijo elementov uporabimo za prikaz vecvrsticne programske kode z ohranitvijo vseh zamikov in presledkov?
    Kombinacije <pre> in <code>
        <pre><code>
            function a() {
                return 1;
            }
        </code></pre>

65. Kaksna je razlika v namenu med elementoma "<meter>" in "<progress>"?
    * <meter>: prikaz vrednosti na znani lestvici (poraba diska, ocena, raven baterije)
    * <progress>: napredek opravila (nalaganje, izpolnjenost obrazca)

66. Napisi kodo za vdelavo videa "predavanje.mp4" s kontrolniki za predvajanje in rezervnim sporocilom
        <video controls>
            <source src="predavanje.mp4" type="video/mp4">
            Vas brskalnik ne podpira videa.
        </video>

67. Katera kombinacija atributov je nujna pro znacki "<video>", da vecina sodobnih brskalnikov dovoli samodejno predvajanje "autoplay"?
    autoplay skupaj z muted (pogosto tudi playsinline). Brskalniki dovolijo samodejno predvajanje le utisanih videov.
        <video autoplay muted playsintime src="predavanje.mp4"></video>

68. Kaj je element"<iframe>" in kateri varnostni atribut se priporoca za omejitev pravic vdelane vsebine?
    Vdela drugo spletno stran ali vsebino (zemljevid, video) v trenutno stran. Za omejitev pravic vdelane vsebine se priporoca atribut sandbox.
        <iframe src="https://example.com" sandbox></iframe>

69. Zapisi ustrezne HTML entitete za znake "<", ">", "&" in osnovni ".
    * "<": &lt;
    * ">": &gt;
    * "&": &amp;
    * ": &quot;

70. Katero brezplacno spletno orodje konzorcija W3C uporabljamo za preverjanje sintakticne in semanticne veljavnosti HTML kode?
    W3C Markup Validation Service (validator.w3.org), znan tudi kot Nu Html Checker.



--- CSS ---

1. Kaj pomeni kratica CSS in kaksna je njegova osnovna vloga pri izdelavi spletnih strani?
    CSS (Cascading Style Sheets) je jezik za oblikovanje videza spletnih strani (barve, pisave, razporeditev, razmaki). Loci vsebino (HTML) od oblikovanja (CSS).

2. Kateri trije osnovni nacini integracije kode CSS v spletno stran obstajajo?
    * vrsticni (inline): atribut style
    * notranji (internal): element <style> v dokumentu
    * zunanji (external): locena .css datoteka, vkljucena v <link>.
    
3. S katerim globalnim HTML atributom dolocino vrsticni (inline) stil neposredno na posameznem elementu?
    Globalni atribut style.

4. Kateri HTML element uporabimo za zapis notranjih (internal) CSS stilov in kje v strukturi?
    Element <style>, ki ga postavimo v glavo dokumenta (<head>).

5. Kateri locilni znak v deklaraciji CSS locuje lastnost (property) od njene vrednosti (value)?
    Dvopicje ":"

6. Kateri znak mora biti obvezno zapisan na koncu vsake posamezne deklaracije v CSS bloku?
    Podpicje ";"

7. Kateru oklepaji zaobjemajo deklaracijski blok v jeziku CSS?
    Zaviti oklepaji "{}"

8. Napisi veljavno HTML kodo za odstavek <p>, ki ima z vvrsticnim (inline) stilom nastavljeno rdeco barvo besedila.
        <p style="color: red;">Rdece besedilo</p>

9. Katera CSS lastnost doloca barvo besedila in katera doloca barvo ozadja elementa?
    "color" je barva besedila, "background-color" je barva ozadja.

10. Katera CSS lastnost doloca velikost pisave besedila?
    "font-size"

11. Ce ima isti element doloceno razlicno barvo v vvrsticnem stilu (style="...") in v notranjem stilu (<style>), kateri stil bo brskalnik privzeto uposteval?
    Uposteva se vvrsticni (inline) stil, saj ima visjo specificnost kot pravila v "<style>"

12. Kako zapisemo komentar znotraj elementa <style> v CSS kodi?
        /* To je komentar */

13. Kaj je vloga "selektorja" v pravilu CSS?
    Doloca, na katere HTML elemente se pravilo nanasa (npr. "p", ".razred", "#id").

14. Kateri HTML element v glavi dokumenta uporabimo za uvoz zunanje CSS datoteke?
        <link rel="stylesheet" href="style.css">

15. Ali je jezik CSS obcutljiv na velike in male crke pri poimenovanju standardnih lastnosti (npr. COLOR proti color)?
    Imena standardnih lastnosti niso obcutljiva (COLOR deluje kot color), vendar je dobra praksa pisati z malimi crkami. Obcutljiva so npr. imena razredov in ID-jev v selektorjih.

16. Na konkretnem zgledu pojasni sestavne dele CSS pravila: "h2 { color: #1B365D; font-size: 1.5rem; }"
    * "h2": selektor (izbere vse naslove druge stopnje)
    * "{ ... }": deklaracijski blok
    * "color: #1B365D;": deklaracija, kjer je "color" lastnost, #1B365D pa vrednost (modra barva)
    * "font-size: 1.5rem;": druga deklaracija (1.5rem = 1.5x originalna velikost)

17. Navedi in strokovno utemelji dve glavni slabosti vvrsticnega (inline) CSS oblikovanja pri vecjih projektih.
    * Vzdrzevanje: stil je razprsen po elementih in ga ni mogoce ponovno uporabiti. Za spremembo videza je treba urejati vsak element posebej, kar vodi v podvajanje kode.
    * Specificnost in preglednost: inline stil prepise vsa druga pravila, zato ga je tezko preglasiti. Poleg tega mesa vsebino in prestavitev ter poveza HTML datoteko.

18. Kdaj je uporaba vvrsticnega (inline) stila kljub opozorilom tehnicno smiselna in nujna? Navedi dva primera.
    * HTML e-posta: stevilni e-postni odjemalci ne podpirajo zunanjih ali <style> stilov zanesljivo.
    * Dinamicne vrednosti iz JavaScripta ali streznika (npr. sirina napredne vrstice, style="width: 70%") ali hitro enkratno testiranje.

19. Zakaj element "<style>" praviloma umescamo v glavo <head> in ne na dno v telo <body>?
    Brskalnik stile prebere pred izrisom telesa, zato se stran takoj prikaze pravilno oblikovana. Ce bi bil stil na dnu, bi se lahko najprej prikazala neoblikovana vsebina (FOUC, flash of unstyled content).

20. Kaj je koncept "kriticnega CSS-a" (Critical CSS) in kako pri tem uporabimo notranji stil za optimizacijo hitrosti nalaganja strani?
    Minimalni nabor stilov, potreben za prikaz vsebine v zacetnem vidnem obmocju (above the fold). Vstavimo ga v notranji <style> v <head>, da brskalnik ne caka na prenos zunanje datoteke. Preostali CSS se nalozi asinhrtono, kar izboljsa zazano hitrost (FCP, LCP).

21. Primerjaj notranji (<style>) in zunanji (<link>) CSS z vidika predpomnjenja v brskalniku (Browser Caching).
    * Zunanji ("<link>"): brskalnik datoteko predpomni in jo pri naslednjih straneh ne prenasa znova, kar je ucinkovito pri vec straneh.
    * Notranji ("<style>"): je del HTML dokumenta, zato prenasa vsakic znova in se ne deli med stranmi. Je pa hiter pri prvem obisku (brez dodatne zahteve).

22. Razlozi pomen besede "kaskadnost" v CSS na primeru dedovanja in prioritete dolocil.
    Vec pravil se lahko nanasa na isti element, zato brskalnik doloci zmagovalca po izvoru, specificnosti in vrstnem redu. Poleg tega se nekatere lastnosti (npr. "color", "font-family") dedujejo od starsa na otroke.
        body { color: navy; } /* dedujejo vsi otroci */
        p.pomembno { color: red; } /* bolj specificno pravilo prepise dedovano */

23. Napisi HTML kodo z elementom style, ki doloca:
a) sivo barvo ozadja (#F0F0F0) za celotno stran ("<body>"),
b) Vegovo modro barvo (#1B365D) in sredinsko poravnavo za vse naslove "<h1>".
        <head>
            <style>
                body {
                    background-color: #F0F0F0;
                }
                h1 {
                    color: #1B365D;
                    text-align: center;
                }
            </style>
        <head>

24. Kako brskalnik razresi konflikt, ce sta znotraj istega elementa <style> zapisani dve enakovredni pravili za isti element, npr.:
p { color: blue; }
p { color: green; }?
    Ob enaki specificnosti zmaga zadnje zapisano pravilo, besedilo bo torej zeleno.

25. Analiziraj kodo in pojasni, katere barve bo besedilo ter zakaj:
<head><style>p { color: blue; }</style></head>
<body><p style="color: orange;">Izpit SPLE</p></body>
    Besedilo bo oranzno, ker ima vrsticni stil visjo prioriteto kot selektor "p" v "<style>".

26. Zakaj uporaba vvrsticnih stilov (style="...") povrzroca tezave pri uveljavljanju stroge varnostne politike vsebine (Content Security Policy - CSP)?
    Stroga politika CSP obicajno z direktivo "style-src" prepove 'unsafe-inline', da prepreci vrivanje zlonamernega CSS (XSS). Ker so atributi "style="..."" vrsticni, jih CSP blokira, razen ce dovolimo "unsafe-inline" (kar zmanjsa varnost) ali uporabimo nonce/hash. Zato je varneje stile hraniti v zunanjih datotekah.

27. Pojasni razliko med uporabo absolutne enote slikovnih pik (px) in relativne enote korenskega elementa (rem) pri nastavljanju lastnosti font-size. Zakaj je rem boljsi za dostopnost?
    * "px" je absolutna enota in se ne prilagaja uporabnikovim nastavitvam.
    * "rem" je relativen na velikost pisave korenskega elementa ("<html>", privzeto obicajno 16px).
    "rem" je boljsi za dostopnost, ker spostuje uporabnikovo nastavitev velikosti pisave v brskalniku (slabovidni lahko povecajo besedilo), medtem ko "px" to pogosto ignorira.

28. Zakaj oblikovanje elementov z zastarelimi atributi HTML (npr. <table bgcolor="red" border="1">) v sodobnem spletnem razvoju ni vec dovoljeno?
    So zastareli (deprecated) in v HTML5 niso vec veljavni, saj mesajo strukturo in predstavitev. Oblikovanje naj opravlja CSS, ki je bolj prilagodljiv, ponovno uporaben in vzdrzljiv.

29. Kako v notranjem slogu zapisemo pravilo, ki hkrati velja za vec razlicnih elementov (npr. za h1, h2 in h3), ne da bi podvajali kodo? Napisi kodo.
    h1, h2, h3 {
        color: red;
    }

30. Napisi primer HTML kode, kjer v glavi znotraj elementa <style> definiras notranji slog za razred .oznaceno (rumeno ozadje), nato pa ta razred uporabi na dveh razlicnih elementih v telesu dokumenta.
        <head>
            <style>
                .oznaceno {
                    background-color: yellow;
                }
            </style>
        <head>
        <body>
            <h1 class="oznaceno">Naslov</h1>
            <h2 class="oznaceno">Podnaslov</h2>
        </body
