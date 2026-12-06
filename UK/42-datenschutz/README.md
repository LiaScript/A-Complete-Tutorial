<!--
language: uk
narrator: Ukrainian Female
author: André Dietrich
comment: Бабусин яблучний пиріг – курс, який будуємо разом.
mode: Presentation
import: https://raw.githubusercontent.com/LiaTemplates/Pyodide/0.5.0/README.md
import: https://raw.githubusercontent.com/LiaTemplates/Lia-ChemLab/0.4.0/README.md
@oven: 175 °C у режимі конвекції
@correct: Смачно – саме так! 🍎
@almost: Майже! Загляньте ще раз у рецепт.
import: https://raw.githubusercontent.com/LiaScript/A-Complete-Tutorial/main/UK/33-ein-eigenes-template-bauen/README.md
import: https://raw.githubusercontent.com/LiaTemplates/CollaborativeDrawing/0.1.0/README.md
-->

# Бабусин яблучний пиріг

--{{0}}--
Ласкаво просимо! Сьогодні ми печемо бабусин яблучний пиріг. Смачної випічки!

Яблучний пиріг із масляного тіста, у яке занурюються яблука. За рецептом із **[lecker.de](https://www.lecker.de/versunkener-apfelkuchen-nach-omas-rezept-30093.html)**.

![Круглий яблучний пиріг у формі для випікання, зверху викладені часточки яблук](bilder/Apple_cake.jpg "_Рисунок:_ Бабусин яблучний пиріг – фото: [Quasipodo](https://commons.wikimedia.org/wiki/File:Apple_cake.JPG), ліцензія [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)")

?[Apfelkuchen – послухайте німецькою](https://upload.wikimedia.org/wikipedia/commons/6/63/De-Apfelkuchen.ogg "Як це вимовляють німецькою – диктор: joni, CC BY-SA 3.0")

## Інгредієнти

- 175 г вершкового масла
- 175 г цукру
- 4 яйця
- 300 г борошна
- 3 ч. л. розпушувача
- 750 г яблук
  - найкраще кислуваті, наприклад Боскоп

### Кількості з першого погляду

| Інгредієнт | Грами |
|---|---:|
| Масло | 175 |
| Цукор | 175 |
| Борошно | 300 |
| Яблука | 750 |

    {{|>}}
Пиріг має 12 шматків. У кожному шматку – $\frac{1}{12}$<!-- aria-label="одна дванадцята" --> яблук.

    {{|>}}
$$
\frac{750\,\text{g}}{12} \approx 62\,\text{g}
$$<!-- aria-label="750 грамів поділити на 12 – це приблизно 62 грами" -->

У кафе: шматок коштує 3 \$, увесь пиріг – 30 \$.

### Для кількох пирогів

Для двох пирогів вам потрібно @times(175,2) масла.

Для половини пирога: @times(175,0.5) масла.

Для трьох пирогів: <script>let cakes = 3
175 * cakes</script> г масла.

Скільки пирогів? <script input="range" min="1" max="5" value="2" output="cakes" input-always-active aria-label="Скільки пирогів?">@input</script>

Масло: <script format="number" localestyle="unit" unit="gram" unitdisplay="long">175 * @input(`cakes`)</script>

Яблука: <script format="number" localestyle="unit" unit="kilogram" unitdisplay="long">750 * @input(`cakes`) / 1000</script>

Змініть число після `cakes` і натисніть «запустити».

``` js
let cakes = 2
console.log("Масло:", 175 * cakes, "г")
console.log("Цукор:", 175 * cakes, "г")
console.log("Борошно:", 300 * cakes, "г")
750 * cakes + " г яблук"
```
<script>@input</script>

А тепер у Python – для стількох пирогів, скільки захочете.

``` python
count = int(input("Скільки пирогів ви хочете спекти? "))
for cakes in range(1, count + 1):
    print("Пирогів:", cakes, "–", 750 * cakes, "г яблук")
```
@Pyodide.eval

А тепер як діаграма.

``` python
import matplotlib.pyplot as plt

ingredients = ["Масло", "Цукор", "Борошно", "Яблука"]
grams = [175, 175, 300, 750]

plt.bar(ingredients, grams)
plt.title("З чого складається пиріг?")
plt.ylabel("Грами")
plt.show()
```
@Pyodide.eval

## Як приготувати

    --{{0}}--
Ось як спекти бабусин яблучний пиріг – крок за кроком.

    --{{1 UK English Male}}--
First you mix the batter. And don't forget the oven!

    {{1-3}}
Порада: уже зараз розігрійте духовку до @oven!

    {{1}}
1. Збийте масло з цукром до пишності, потім по одному вмішайте яйця.

    --{{2}}--
Потім додайте борошно й розпушувач.

    {{2}}
2. Змішайте борошно з розпушувачем, вмішайте в масу й розподіліть тісто у формі.

    --{{3}}--
Наостанок – яблука, і в духовку.

    {{3}}
3. Розріжте яблука на четвертинки, викладіть зверху й випікайте при @oven приблизно 45 хвилин.

## Бабусині поради

Кілька маленьких ~секретів~ порад, щоб пиріг вдався.

1984\. Того року бабуся вперше спекла цей пиріг.

@tip(Подавайте теплим із ложкою вершків.)

@tip(Дрібка кориці добре пасує до яблук.)

@tip(Наступного дня він теж смачний.)

### Тісто

@tip(Завчасно вийміть масло та яйця з холодильника.)

    {{|>}}
@tip(`Усі інгредієнти мають бути **кімнатної температури**, інакше тісто розшарується.`)

### Чому пиріг піднімається?

Розпушувач містить харчову соду. Під час нагрівання з неї утворюється вуглекислий газ – він робить тісто пухким. Ліворуч для порівняння: кипляча вода.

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

### Яблука

@tip(Добре підходять кислуваті сорти на кшталт _Боскоп_.)

Завдяки їхній кислинці пиріг **~~не~~** буде приторно солодким.

<!-- data-show-partial-solution -->
![Яблуко](https://commons.wikimedia.org/wiki/Special:FilePath/Belle_de_Boskoop_apple.jpg?width=500 "Сорт: [[ Гренні Сміт | (Боскоп) | Ельстар ]]")
![Два яблука в кошику](https://commons.wikimedia.org/wiki/Special:FilePath/Apfel_032_Elstar_%28fcm%29.jpg?width=500 "Сорт: [[ Гренні Сміт | Боскоп | (Ельстар) ]]")
![Яблуко](https://commons.wikimedia.org/wiki/Special:FilePath/One_Green_Apple.jpg?width=500 "Сорт: [[ (Гренні Сміт) | Боскоп | Ельстар ]]")
[[?]] Гренні Сміт – яскраво-зелений.
[[?]] Ельстар переважно червоний, трохи з жовтим.
[[?]] Боскоп зеленуватий із червонуватим відтінком.

_Фото:_ [Sandstein](https://commons.wikimedia.org/wiki/File:Belle_de_Boskoop_apple.jpg), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0) · [Frank C. Müller](https://commons.wikimedia.org/wiki/File:Apfel_032_Elstar_%28fcm%29.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) · [Donguk Kang](https://commons.wikimedia.org/wiki/File:One_Green_Apple.jpg), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)

### Яблуко іншими мовами

| Мова | Яблуко |
|---|---|
| Англійська | {|> UK English Female}{apple}<!-- class="notranslate" translate="no" --> |
| Французька | {|> French Female}{pomme}<!-- class="notranslate" translate="no" --> |
| Німецька | {|> Deutsch Female}{Apfel}<!-- class="notranslate" translate="no" --> |

### Для перегляду

!?[Збір яблук у Південному Тіролі](https://commons.wikimedia.org/wiki/Special:FilePath/Apple_harvest_in_South_Tyrol_2015_video.webm "Збір яблук у Південному Тіролі – Marsupium, CC0")

!?[Суп з літерами – рецепт як курс LiaScript (німецькою)](https://www.youtube.com/watch?v=EfCugmwbGe8)

### Спробуйте самі

??[Яблучний пиріг у 3D](https://sketchfab.com/3d-models/apple-cake-1-scaniverse-e102487e36644ef2af467fac40ba2033 "3D-скан: JFN, CC BY 4.0")

??[Дроби: вступ](https://phet.colorado.edu/sims/html/fractions-intro/latest/fractions-intro_all.html?locale=uk "PhET Interactive Simulations, University of Colorado Boulder, CC BY-NC 4.0")

## Перевірте свої знання

Скільки яєць іде в тісто?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
[[4]]

Що входить до бабусиного яблучного пирога?

- [[ ]] груші
- [[X]] яблука
- [[ ]] вишні
- [[X]] масло
- [[X]] яйця

Скільки хвилин печеться пиріг?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
[[45]]

### Ще більше запитань

Які яблука найкраще підходять для бабусиного пирога?

<!-- data-text-solved="@correct" data-text-failed="@almost" -->
- [( )] солодкі
- [(X)] кислуваті
- [( )] якомога м’якші
[[?]] Подивіться на сторінці «Яблука».
***
Кислуваті яблука, як-от _Боскоп_: завдяки їхній кислинці пиріг не буде приторно солодким.
***

За якої температури печеться пиріг?

[[ 150 °C | ( 175 °C ) | 200 °C ]]

Масло з цукром збивають до [[пишності]], яблука [[ розрізають навпіл | (ріжуть на четвертинки) | натирають ]].

Який газ утворюється з харчової соди в розпушувачі?

[( )] кисень
[(X)] вуглекислий газ
[( )] азот


## Ваша думка

Ви вже пекли бабусин яблучний пиріг?

- [(yes)] Так, уже спечено
- [(soon)] Скоро спечу
- [(no)] Мабуть, ні

Які яблука ви любите найбільше?

[[___]]

Скільки шматків ви подужаєте?

[(1)] один шматок
[(2)] два шматки
[(3)] три або більше

## Де ви розріжете?

Намалюйте розріз через пиріг.

@[Collaborative.lines(640,360)](https://raw.githubusercontent.com/LiaScript/A-Complete-Tutorial/de/bilder/Apple_cake.jpg)
