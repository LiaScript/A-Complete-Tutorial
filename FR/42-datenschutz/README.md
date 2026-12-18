<!--
language: fr
narrator: French Female
author: André Dietrich
comment: Le gâteau aux pommes de Mamie – un cours à construire pas à pas.
mode: Presentation
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.5.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/0.4.0/README.md
@oven: 175 °C (chaleur tournante)
@correct: Miam – exactement ! 🍎
@almost: Presque ! Regardez encore une fois la recette.
import: https://raw.githubusercontent.com/LiaScript/A-Complete-Tutorial/main/FR/33-ein-eigenes-template-bauen/README.md
import: https://raw.githubusercontent.com/LiaTemplates/CollaborativeDrawing/0.1.0/README.md
-->

# Gâteau aux pommes de Mamie

--{{0}}--
Bienvenue ! Aujourd'hui, nous préparons le gâteau aux pommes de Mamie. Bonne pâtisserie !

Un gâteau moelleux où s'enfoncent les pommes. D'après une recette de **[lecker.de](https://www.lecker.de/versunkener-apfelkuchen-nach-omas-rezept-30093.html)**.

![Un gâteau aux pommes rond dans son moule, couvert de quartiers de pomme](bilder/Apple_cake.jpg "_Illustration :_ Le gâteau aux pommes de Mamie – photo : [Quasipodo](https://commons.wikimedia.org/wiki/File:Apple_cake.JPG), licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)")

?[Apfelkuchen – à écouter en allemand](https://upload.wikimedia.org/wikipedia/commons/6/63/De-Apfelkuchen.ogg "La prononciation en allemand – voix : joni, CC BY-SA 3.0")

## Ingrédients

- 175 g de beurre
- 175 g de sucre
- 4 œufs
- 300 g de farine
- 3 c. à café de levure chimique
- 750 g de pommes
  - de préférence acidulées, par exemple la Boskoop

### Les quantités en un coup d'œil

| Ingrédient | Grammes |
|---|---:|
| Beurre | 175 |
| Sucre | 175 |
| Farine | 300 |
| Pommes | 750 |

    {{|>}}
Un gâteau fait 12 parts. Chaque part contient $\frac{1}{12}$<!-- aria-label="un douzième" --> des pommes.

    {{|>}}
$$
\frac{750\,\text{g}}{12} \approx 62\,\text{g}
$$<!-- aria-label="750 grammes divisés par 12, cela fait environ 62 grammes" -->

Au café : une part 3 \$, le gâteau entier 30 \$.

### Pour plusieurs gâteaux

Pour deux gâteaux, il faut @times(175,2) de beurre.

Pour un demi-gâteau : @times(175,0.5) de beurre.

Pour trois gâteaux : <script>let cakes = 3
175 * cakes</script> g de beurre.

Combien de gâteaux ? <script input="range" min="1" max="5" value="2" output="cakes" input-always-active aria-label="Combien de gâteaux ?">@input</script>

Beurre : <script format="number" localestyle="unit" unit="gram" unitdisplay="long">175 * @input(`cakes`)</script>

Pommes : <script format="number" localestyle="unit" unit="kilogram" unitdisplay="long">750 * @input(`cakes`) / 1000</script>

Changez le nombre après `cakes` et cliquez sur Exécuter.

``` js
let cakes = 2
console.log("Beurre :", 175 * cakes, "g")
console.log("Sucre :", 175 * cakes, "g")
console.log("Farine :", 300 * cakes, "g")
750 * cakes + " g de pommes"
```
<script>@input</script>

Et en Python – pour autant de gâteaux que vous voulez.

``` python
count = int(input("Combien de gâteaux voulez-vous faire ? "))
for cakes in range(1, count + 1):
    print(cakes, "gâteau(x) :", 750 * cakes, "g de pommes")
```
@Pyodide.eval

Et sous forme de diagramme.

``` python
import matplotlib.pyplot as plt

ingredients = ["Beurre", "Sucre", "Farine", "Pommes"]
grams = [175, 175, 300, 750]

plt.bar(ingredients, grams)
plt.title("De quoi se compose le gâteau ?")
plt.ylabel("Grammes")
plt.show()
```
@Pyodide.eval

## Préparation

    --{{0}}--
Voici comment faire le gâteau aux pommes de Mamie – étape par étape.

    --{{1 French Male}}--
D'abord, vous préparez la pâte. Et pensez au four !

    {{1-3}}
Conseil : préchauffer le four à @oven dès maintenant.

    {{1}}
1. Battre le beurre et le sucre jusqu'à ce que le mélange mousse, puis ajouter les œufs un à un.

    --{{2}}--
Ensuite, on ajoute la farine et la levure.

    {{2}}
2. Mélanger la farine et la levure, les incorporer et verser la pâte dans le moule.

    --{{3}}--
Pour finir, les pommes – et hop, au four.

    {{3}}
3. Couper les pommes en quatre, les poser dessus et cuire à @oven environ 45 minutes.

## Les conseils de Mamie

De petits ~secrets~ conseils pour réussir le gâteau.

1984\. Cette année-là, Mamie a fait ce gâteau pour la toute première fois.

@tip(Servir tiède avec une cuillerée de crème.)

@tip(Un peu de cannelle va bien avec les pommes.)

@tip(Il est encore bon le lendemain.)

### La pâte

@tip(Sortir le beurre et les œufs du réfrigérateur à temps.)

    {{|>}}
@tip(`Tous les ingrédients doivent être à **température ambiante**, sinon la pâte tranche.`)

### Pourquoi le gâteau gonfle-t-il ?

La levure chimique contient du bicarbonate de soude. À la chaleur, il dégage du dioxyde de carbone – ce gaz rend la pâte légère. À gauche, pour comparer : de l'eau bouillante.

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

### Les pommes

@tip(Les variétés acidulées comme la _Boskoop_ conviennent bien.)

Grâce à leur acidité, le gâteau n'est **~~pas~~** trop sucré.

<!-- data-show-partial-solution -->
![Une pomme](https://commons.wikimedia.org/wiki/Special:FilePath/Belle_de_Boskoop_apple.jpg?width=500 "Variété : [[ Granny Smith | (Boskoop) | Elstar ]]")
![Deux pommes dans un panier](https://commons.wikimedia.org/wiki/Special:FilePath/Apfel_032_Elstar_%28fcm%29.jpg?width=500 "Variété : [[ Granny Smith | Boskoop | (Elstar) ]]")
![Une pomme](https://commons.wikimedia.org/wiki/Special:FilePath/One_Green_Apple.jpg?width=500 "Variété : [[ (Granny Smith) | Boskoop | Elstar ]]")
[[?]] La Granny Smith est d'un vert vif.
[[?]] L'Elstar est surtout rouge, avec un peu de jaune.
[[?]] La Boskoop est verdâtre avec une touche de rouge.

_Photos :_ [Sandstein](https://commons.wikimedia.org/wiki/File:Belle_de_Boskoop_apple.jpg), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0) · [Frank C. Müller](https://commons.wikimedia.org/wiki/File:Apfel_032_Elstar_%28fcm%29.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) · [Donguk Kang](https://commons.wikimedia.org/wiki/File:One_Green_Apple.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)

### La pomme dans d'autres langues

| Langue | Pomme |
|---|---|
| Anglais | {|> UK English Female}{apple}<!-- class="notranslate" translate="no" --> |
| Allemand | {|> Deutsch Female}{Apfel}<!-- class="notranslate" translate="no" --> |
| Russe | {|> Russian Female}{яблоко}<!-- class="notranslate" translate="no" --> |

### À regarder

!?[Récolte des pommes au Tyrol du Sud](https://commons.wikimedia.org/wiki/Special:FilePath/Apple_harvest_in_South_Tyrol_2015_video.webm "Récolte des pommes au Tyrol du Sud – Marsupium, CC0")

!?[Soupe à l'alphabet – une recette sous forme de cours LiaScript (en allemand)](https://www.youtube.com/watch?v=EfCugmwbGe8)

### À essayer

??[Un gâteau aux pommes en 3D](https://sketchfab.com/3d-models/apple-cake-1-scaniverse-e102487e36644ef2af467fac40ba2033 "Scan 3D : JFN, CC BY 4.0")

??[Fractions : introduction](https://phet.colorado.edu/sims/html/fractions-intro/latest/fractions-intro_all.html?locale=fr "PhET Interactive Simulations, University of Colorado Boulder, CC BY-NC 4.0")

## Testez vos connaissances

Combien d'œufs faut-il pour la pâte ?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
[[4]]

Que faut-il pour le gâteau aux pommes de Mamie ?

- [[ ]] des poires
- [[X]] des pommes
- [[ ]] des cerises
- [[X]] du beurre
- [[X]] des œufs

Combien de minutes le gâteau cuit-il ?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
[[45]]

### Encore des questions

Quelles pommes conviennent le mieux au gâteau de Mamie ?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
- [( )] les sucrées
- [(X)] les acidulées
- [( )] les plus molles possible
[[?]] Regardez sur la page « Les pommes ».
***
Les pommes acidulées comme la _Boskoop_ : grâce à leur acidité, le gâteau n'est pas trop sucré.
***

À combien de degrés le gâteau cuit-il ?

[[ 150 °C | ( 175 °C ) | 200 °C ]]

On bat le beurre et le sucre jusqu'à ce que le mélange soit [[mousseux]], les pommes sont [[ coupées en deux | (coupées en quatre) | râpées ]].

Quel gaz le bicarbonate de la levure chimique dégage-t-il ?

[( )] l'oxygène
[(X)] le dioxyde de carbone
[( )] l'azote


## Votre avis

Avez-vous déjà fait le gâteau aux pommes de Mamie ?

- [(yes)] Oui, déjà fait
- [(soon)] Je le ferai bientôt
- [(no)] Plutôt pas

Quelles pommes préférez-vous ?

[[___]]

Combien de parts pouvez-vous manger ?

[(1)] une part
[(2)] deux parts
[(3)] trois ou plus

## Où coupez-vous ?

Dessinez une coupe à travers le gâteau.

@[Collaborative.lines(640,360)](https://raw.githubusercontent.com/LiaScript/A-Complete-Tutorial/de/bilder/Apple_cake.jpg)
