<!--
language: en
narrator: UK English Female
author: André Dietrich
comment: Grandma's sunken apple cake – a course to build along with.
mode: Presentation
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.5.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/0.4.0/README.md
@oven: 175 °C fan oven
@correct: Yummy – exactly right! 🍎
@almost: Almost! Take another look at the recipe.
import: https://raw.githubusercontent.com/LiaScript/A-Complete-Tutorial/main/EN/33-ein-eigenes-template-bauen/README.md
import: https://raw.githubusercontent.com/LiaTemplates/CollaborativeDrawing/0.1.0/README.md
-->

# Grandma's Apple Cake

--{{0}}--
Welcome! Today we're baking Grandma's apple cake. Have fun baking along!

A sunken apple cake made from sponge batter. Based on a recipe from **[lecker.de](https://www.lecker.de/versunkener-apfelkuchen-nach-omas-rezept-30093.html)**.

![A round apple cake in the baking tin, topped with apple slices](bilder/Apple_cake.jpg "_Figure:_ Grandma's apple cake – photo: [Quasipodo](https://commons.wikimedia.org/wiki/File:Apple_cake.JPG), licence [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)")

?[Apfelkuchen – hear it in German](https://upload.wikimedia.org/wikipedia/commons/6/63/De-Apfelkuchen.ogg "How to say it in German – speaker: joni, CC BY-SA 3.0")

## Ingredients

- 175 g butter
- 175 g sugar
- 4 eggs
- 300 g flour
- 3 tsp baking powder
- 750 g apples
  - tart ones are best, for example Boskoop

### Amounts at a glance

| Ingredient | Grams |
|---|---:|
| Butter | 175 |
| Sugar | 175 |
| Flour | 300 |
| Apples | 750 |

    {{|>}}
A cake has 12 slices. Each slice holds $\frac{1}{12}$<!-- aria-label="one twelfth" --> of the apples.

    {{|>}}
$$
\frac{750\,\text{g}}{12} \approx 62\,\text{g}
$$<!-- aria-label="750 grams divided by 12, that's about 62 grams" -->

At the café: a slice costs 3 \$, the whole cake 30 \$.

### For several cakes

For two cakes you need @times(175,2) of butter.

For half a cake: @times(175,0.5) of butter.

For three cakes: <script>let cakes = 3
175 * cakes</script> g of butter.

How many cakes? <script input="range" min="1" max="5" value="2" output="cakes" input-always-active aria-label="How many cakes?">@input</script>

Butter: <script format="number" localestyle="unit" unit="gram" unitdisplay="long">175 * @input(`cakes`)</script>

Apples: <script format="number" localestyle="unit" unit="kilogram" unitdisplay="long">750 * @input(`cakes`) / 1000</script>

Change the number after `cakes` and click Run.

``` js
let cakes = 2
console.log("Butter:", 175 * cakes, "g")
console.log("Sugar:", 175 * cakes, "g")
console.log("Flour:", 300 * cakes, "g")
750 * cakes + " g apples"
```
<script>@input</script>

And in Python – for as many cakes as you like.

``` python
count = int(input("How many cakes do you want to bake? "))
for cakes in range(1, count + 1):
    print(cakes, "cakes:", 750 * cakes, "g apples")
```
@Pyodide.eval

And as a chart.

``` python
import matplotlib.pyplot as plt

ingredients = ["Butter", "Sugar", "Flour", "Apples"]
grams = [175, 175, 300, 750]

plt.bar(ingredients, grams)
plt.title("What is the cake made of?")
plt.ylabel("Grams")
plt.show()
```
@Pyodide.eval

## How to make it

    --{{0}}--
This is how you bake Grandma's apple cake – step by step.

    --{{1 UK English Male}}--
First you mix the batter. And don't forget the oven!

    {{1-3}}
Tip: preheat the oven to @oven now.

    {{1}}
1. Beat the butter and sugar until fluffy, then stir in the eggs one at a time.

    --{{2}}--
Then the flour and baking powder go in.

    {{2}}
2. Mix the flour and baking powder, stir them in and spread the batter in the tin.

    --{{3}}--
Finally the apples – and into the oven it goes.

    {{3}}
3. Quarter the apples, place them on top and bake at @oven for about 45 minutes.

## Grandma's Tips

A few little ~secrets~ tips for a perfect cake.

1984\. That year Grandma baked this cake for the very first time.

@tip(Serve lukewarm with a dollop of cream.)

@tip(A little cinnamon goes well with apples.)

@tip(It still tastes good the next day.)

### The batter

@tip(Take the butter and eggs out of the fridge in good time.)

    {{|>}}
@tip(`All ingredients should be at **room temperature**, otherwise the batter curdles.`)

### Why does the cake rise?

Baking powder contains baking soda. When heated, it gives off carbon dioxide – the gas makes the batter light and airy. On the left for comparison: boiling water.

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

### The apples

@tip(Tart varieties like _Boskoop_ work well.)

Their tartness makes sure the cake is **~~not~~** sickly sweet.

<!-- data-show-partial-solution -->
![An apple](https://commons.wikimedia.org/wiki/Special:FilePath/Belle_de_Boskoop_apple.jpg?width=500 "Variety: [[ Granny Smith | (Boskoop) | Elstar ]]")
![Two apples in a basket](https://commons.wikimedia.org/wiki/Special:FilePath/Apfel_032_Elstar_%28fcm%29.jpg?width=500 "Variety: [[ Granny Smith | Boskoop | (Elstar) ]]")
![An apple](https://commons.wikimedia.org/wiki/Special:FilePath/One_Green_Apple.jpg?width=500 "Variety: [[ (Granny Smith) | Boskoop | Elstar ]]")
[[?]] Granny Smith is bright green.
[[?]] Elstar is mostly red, with a little yellow.
[[?]] Boskoop is greenish with a reddish tinge.

_Photos:_ [Sandstein](https://commons.wikimedia.org/wiki/File:Belle_de_Boskoop_apple.jpg), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0) · [Frank C. Müller](https://commons.wikimedia.org/wiki/File:Apfel_032_Elstar_%28fcm%29.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) · [Donguk Kang](https://commons.wikimedia.org/wiki/File:One_Green_Apple.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)

### Apple in other languages

| Language | Apple |
|---|---|
| German | {|> Deutsch Female}{Apfel}<!-- class="notranslate" translate="no" --> |
| French | {|> French Female}{pomme}<!-- class="notranslate" translate="no" --> |
| Russian | {|> Russian Female}{яблоко}<!-- class="notranslate" translate="no" --> |

### To watch

!?[Apple harvest in South Tyrol](https://commons.wikimedia.org/wiki/Special:FilePath/Apple_harvest_in_South_Tyrol_2015_video.webm "Apple harvest in South Tyrol – Marsupium, CC0")

!?[Alphabet soup – a recipe as a LiaScript course (in German)](https://www.youtube.com/watch?v=EfCugmwbGe8)

### To try out

??[An apple cake in 3D](https://sketchfab.com/3d-models/apple-cake-1-scaniverse-e102487e36644ef2af467fac40ba2033 "3D scan: JFN, CC BY 4.0")

??[Fractions: Intro](https://phet.colorado.edu/sims/html/fractions-intro/latest/fractions-intro_all.html?locale=en "PhET Interactive Simulations, University of Colorado Boulder, CC BY-NC 4.0")

## Test your knowledge

How many eggs go into the batter?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
[[4]]

What goes into Grandma's apple cake?

- [[ ]] pears
- [[X]] apples
- [[ ]] cherries
- [[X]] butter
- [[X]] eggs

How many minutes does the cake bake?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
[[45]]

### More questions

Which apples work best in Grandma's cake?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
- [( )] sweet ones
- [(X)] tart ones
- [( )] the softest you can find
[[?]] Have a look at the page “The apples”.
***
Tart apples like _Boskoop_: their tartness makes sure the cake is not sickly sweet.
***

At how many degrees does the cake bake?

[[ 150 °C | ( 175 °C ) | 200 °C ]]

The butter and sugar are beaten until [[fluffy]], the apples are [[ halved | (quartered) | grated ]].

Which gas does the baking soda in baking powder give off?

[( )] oxygen
[(X)] carbon dioxide
[( )] nitrogen


## Your opinion

Have you baked Grandma's apple cake yet?

- [(yes)] Yes, already baked it
- [(soon)] I will soon
- [(no)] Probably not

Which apples do you like best?

[[___]]

How many slices can you manage?

[(1)] one slice
[(2)] two slices
[(3)] three or more

## Where do you cut?

Draw a cut through the cake.

@[Collaborative.lines(640,360)](https://raw.githubusercontent.com/LiaScript/A-Complete-Tutorial/de/bilder/Apple_cake.jpg)
