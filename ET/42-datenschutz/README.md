<!--
language: et
narrator: Estonian Male
author: André Dietrich
comment: Vanaema õunakook – kursus, mida ehitad kaasa.
mode: Presentation
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.5.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/0.4.0/README.md
@oven: 175 °C pöördõhuga
@correct: Maitsev – täpselt! 🍎
@almost: Peaaegu! Vaata veel kord retsepti.
import: https://raw.githubusercontent.com/LiaScript/A-Complete-Tutorial/main/ET/33-ein-eigenes-template-bauen/README.md
import: https://raw.githubusercontent.com/LiaTemplates/CollaborativeDrawing/0.1.0/README.md
-->

# Vanaema õunakook

--{{0}}--
Tere tulemast! Täna küpsetame vanaema õunakooki. Head küpsetamist!

Õunakook võitaignast, millesse õunad vajuvad. Retsepti järgi lehelt **[lecker.de](https://www.lecker.de/versunkener-apfelkuchen-nach-omas-rezept-30093.html)**.

![Ümmargune õunakook küpsetusvormis, peal õunalõigud](bilder/Apple_cake.jpg "_Joonis:_ Vanaema õunakook – foto: [Quasipodo](https://commons.wikimedia.org/wiki/File:Apple_cake.JPG), litsents [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)")

?[Apfelkuchen – kuula saksa keeles](https://upload.wikimedia.org/wikipedia/commons/6/63/De-Apfelkuchen.ogg "Nii hääldatakse seda saksa keeles – kõneleja: joni, CC BY-SA 3.0")

## Koostisosad

- 175 g võid
- 175 g suhkrut
- 4 muna
- 300 g jahu
- 3 tl küpsetuspulbrit
- 750 g õunu
  - kõige paremad on hapukad, näiteks Boskoop

### Kogused ühe pilguga

| Koostisosa | Grammi |
|---|---:|
| Või | 175 |
| Suhkur | 175 |
| Jahu | 300 |
| Õunad | 750 |

    {{|>}}
Koogis on 12 tükki. Igas tükis on $\frac{1}{12}$<!-- aria-label="üks kaheteistkümnendik" --> õuntest.

    {{|>}}
$$
\frac{750\,\text{g}}{12} \approx 62\,\text{g}
$$<!-- aria-label="750 grammi jagatud 12-ga, see on umbes 62 grammi" -->

Kohvikus: tükk maksab 3 \$, terve kook 30 \$.

### Mitme koogi jaoks

Kahe koogi jaoks vajad @times(175,2) võid.

Poole koogi jaoks: @times(175,0.5) võid.

Kolme koogi jaoks: <script>let cakes = 3
175 * cakes</script> g võid.

Mitu kooki? <script input="range" min="1" max="5" value="2" output="cakes" input-always-active aria-label="Mitu kooki?">@input</script>

Või: <script format="number" localestyle="unit" unit="gram" unitdisplay="long">175 * @input(`cakes`)</script>

Õunad: <script format="number" localestyle="unit" unit="kilogram" unitdisplay="long">750 * @input(`cakes`) / 1000</script>

Muuda arvu pärast `cakes` ja klõpsa „Käivita“.

``` js
let cakes = 2
console.log("Või:", 175 * cakes, "g")
console.log("Suhkur:", 175 * cakes, "g")
console.log("Jahu:", 300 * cakes, "g")
750 * cakes + " g õunu"
```
<script>@input</script>

Ja Pythonis – nii mitme koogi jaoks, kui soovid.

``` python
count = int(input("Mitu kooki sa tahad küpsetada? "))
for cakes in range(1, count + 1):
    print("Kooke:", cakes, "–", 750 * cakes, "g õunu")
```
@Pyodide.eval

Ja diagrammina.

``` python
import matplotlib.pyplot as plt

ingredients = ["Või", "Suhkur", "Jahu", "Õunad"]
grams = [175, 175, 300, 750]

plt.bar(ingredients, grams)
plt.title("Millest kook koosneb?")
plt.ylabel("Grammi")
plt.show()
```
@Pyodide.eval

## Valmistamine

    --{{0}}--
Nii küpsetad vanaema õunakooki – samm-sammult.

    --{{1 UK English Male}}--
First you mix the batter. And don't forget the oven!

    {{1-3}}
Nõuanne: kuumuta ahi juba praegu ette – @oven!

    {{1}}
1. Vahusta või ja suhkur kohevaks, seejärel sega ükshaaval juurde munad.

    --{{2}}--
Siis tulevad juurde jahu ja küpsetuspulber.

    {{2}}
2. Sega jahu ja küpsetuspulber, sega taignasse ja laota tainas vormi.

    --{{3}}--
Lõpuks õunad – ja kook läheb ahju.

    {{3}}
3. Lõika õunad neljaks, laota peale ja küpseta @oven umbes 45 minutit.

## Vanaema nõuanded

Väikesed ~saladused~ nõuanded, et kook õnnestuks.

1984\. Sel aastal küpsetas vanaema seda kooki esimest korda.

@tip(Serveeri leigelt koos lusikatäie vahukoorega.)

@tip(Natuke kaneeli sobib õuntega hästi.)

@tip(Ka järgmisel päeval maitseb see hästi.)

### Tainas

@tip(Võta või ja munad aegsasti külmkapist välja.)

    {{|>}}
@tip(`Kõik koostisosad peaksid olema **toatemperatuuril**, muidu läheb tainas tükki.`)

### Miks kook kerkib?

Küpsetuspulber sisaldab söögisoodat. Kuumuses tekib sellest süsinikdioksiid – see gaas teeb taina kohevaks. Vasakul võrdluseks: keev vesi.

```json @ChemLab.sim
{"scene":"kitchen","bench":[
  {"type":"beaker","id":"beaker1","ml":100,"contains":[{"reagent":"H2O","ml":50}]},
  {"type":"testtube","id":"testtube1","contains":[{"reagent":"NaHCO3 powder","g":2}]},
  {"type":"thermometer","id":"thermometer1","in":"beaker1"},
  {"type":"burner","id":"burner1","under":"beaker1","flame":2},
  {"type":"thermometer","id":"thermometer2","in":"testtube1"},
  {"type":"burner","id":"burner2","under":"testtube1","flame":2}
 ]}
```

### Õunad

@tip(Hapukad sordid nagu _Boskoop_ sobivad hästi.)

Nende hapusus hoolitseb selle eest, et kook **~~ei~~** jääks lääget magusaks.

<!-- data-show-partial-solution -->
![Õun](https://commons.wikimedia.org/wiki/Special:FilePath/Belle_de_Boskoop_apple.jpg?width=500 "Sort: [[ Granny Smith | (Boskoop) | Elstar ]]")
![Kaks õuna korvis](https://commons.wikimedia.org/wiki/Special:FilePath/Apfel_032_Elstar_%28fcm%29.jpg?width=500 "Sort: [[ Granny Smith | Boskoop | (Elstar) ]]")
![Õun](https://commons.wikimedia.org/wiki/Special:FilePath/One_Green_Apple.jpg?width=500 "Sort: [[ (Granny Smith) | Boskoop | Elstar ]]")
[[?]] Granny Smith on erkroheline.
[[?]] Elstar on enamasti punane, veidi kollasega.
[[?]] Boskoop on rohekas, kergelt punaka varjundiga.

_Fotod:_ [Sandstein](https://commons.wikimedia.org/wiki/File:Belle_de_Boskoop_apple.jpg), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0) · [Frank C. Müller](https://commons.wikimedia.org/wiki/File:Apfel_032_Elstar_%28fcm%29.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) · [Donguk Kang](https://commons.wikimedia.org/wiki/File:One_Green_Apple.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)

### Õun teistes keeltes

| Keel | Õun |
|---|---|
| Inglise | {|> UK English Female}{apple}<!-- class="notranslate" translate="no" --> |
| Prantsuse | {|> French Female}{pomme}<!-- class="notranslate" translate="no" --> |
| Saksa | {|> Deutsch Female}{Apfel}<!-- class="notranslate" translate="no" --> |

### Vaatamiseks

!?[Õunakorjus Lõuna-Tiroolis](https://commons.wikimedia.org/wiki/Special:FilePath/Apple_harvest_in_South_Tyrol_2015_video.webm "Õunakorjus Lõuna-Tiroolis – Marsupium, CC0")

!?[Tähesupp – retsept LiaScripti kursusena (saksa keeles)](https://www.youtube.com/watch?v=EfCugmwbGe8)

### Proovimiseks

??[Õunakook 3D-s](https://sketchfab.com/3d-models/apple-cake-1-scaniverse-e102487e36644ef2af467fac40ba2033 "3D-skaneering: JFN, CC BY 4.0")

??[Murrud: sissejuhatus (inglise keeles)](https://phet.colorado.edu/sims/html/fractions-intro/latest/fractions-intro_all.html?locale=en "PhET Interactive Simulations, University of Colorado Boulder, CC BY-NC 4.0")

## Kontrolli oma teadmisi

Mitu muna läheb taignasse?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
[[4]]

Mis kuulub vanaema õunakooki?

- [[ ]] pirnid
- [[X]] õunad
- [[ ]] kirsid
- [[X]] või
- [[X]] munad

Mitu minutit kook küpseb?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
[[45]]

### Veel küsimusi

Millised õunad sobivad vanaema kooki kõige paremini?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
- [( )] magusad
- [(X)] hapukad
- [( )] võimalikult pehmed
[[?]] Vaata lehelt „Õunad“.
***
Hapukad õunad nagu _Boskoop_: nende hapusus hoolitseb selle eest, et kook ei jääks lääget magusaks.
***

Mitme kraadi juures kook küpseb?

[[ 150 °C | ( 175 °C ) | 200 °C ]]

Või ja suhkur vahustatakse [[kohevaks]], õunad [[ poolitatakse | (lõigatakse neljaks) | riivitakse ]].

Milline gaas tekib küpsetuspulbris olevast soodast?

[( )] hapnik
[(X)] süsinikdioksiid
[( )] lämmastik


## Sinu arvamus

Kas sa oled vanaema õunakooki juba küpsetanud?

- [(yes)] Jah, juba küpsetasin
- [(soon)] Teen seda varsti
- [(no)] Pigem mitte

Milliseid õunu sa kõige meelsamini võtad?

[[___]]

Mitu tükki sa jaksad süüa?

[(1)] üks tükk
[(2)] kaks tükki
[(3)] kolm või rohkem

## Kust sa lõikad?

Joonista lõige läbi koogi.

@[Collaborative.lines(640,360)](https://raw.githubusercontent.com/LiaScript/A-Complete-Tutorial/de/bilder/Apple_cake.jpg)
