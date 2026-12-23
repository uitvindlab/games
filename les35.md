# Les 35: Van blokken naar JavaScript

## Welkom! @showdialog

Hoi! Dit is een les van niveau ★★★ **uitdagend**. 💪

Tot nu toe sleepte je **blokken**. Maar echte programmeurs **typen** hun code. Vandaag ga je dat ook doen, in **JavaScript**. 💻

Het goede nieuws: je kent het al! **Elk blok** is in JavaScript gewoon **een regel tekst**. Er staat al een spel klaar. Jij gaat het **lezen** en **veranderen**.

## Zo werkt deze les @showdialog

Links zie je nu geen blokken, maar **tekst**: dat is de **code** van het spel.

Bovenaan staat steeds **één opdracht**. Je klikt in de code, en typt of verandert iets.

Klik op het **lampje** 💡 onder de opdracht. Dan zie je hoe de code eruit moet zien.

Iets fout gedaan? Druk op **Ctrl** en **Z** tegelijk. Dan gaat je laatste verandering weg. ↩️

## Het spel staat klaar

Klik op de grote **startknop** ▶ van de spelcomputer. Een **eend** vangt vallende **appels**. Je bestuurt hem met de **pijltjes**. Speel het even!

```typescript
scene.setBackgroundColor(9)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 100, 0)
eend.setStayInScreen(true)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallApple, 0, 50)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

## 💡 Zo lees je JavaScript @showdialog

Elke **regel** is een **blok**. Kijk maar:

- `scene.setBackgroundColor(9)` is het blok **zet achtergrondkleur op**. De **9** is de kleur: lichtblauw.
- `let eend = sprites.create(...)` is **stel eend in op maak sprite**. **let** betekent: _maak een variabele_.
- `eend.setPosition(80, 100)` is **verplaats eend naar x 80 y 100**. De **punt** betekent: _doe dit met de eend_.

Tussen de **haakjes** `( )` staan de getallen en woorden die je in een blok typt. Wat tussen `{` en `}` staat, zit **in** een blok, zoals in ``||game:bij spel update||``.

## 💡 Blokken of tekst? @showdialog

Blokken en JavaScript zijn **hetzelfde** programma. De computer kan het allebei lezen. 🧩 = 💻

In deze les zie je alleen **JavaScript**. Ben je klaar met de les? Dan staat je spel bij je **projecten**. Daar zie je bovenaan twee knoppen: **Blokken** en **JavaScript**. Klik erop, en zie je eigen code veranderen in blokken!

## Een andere kleur

Zoek de regel `scene.setBackgroundColor(9)`. Klik achter de **9**, haal hem weg en typ **7**.

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 100, 0)
eend.setStayInScreen(true)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallApple, 0, 50)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**7** is **groen**. Wordt de achtergrond een grasveld? 🌱 Start de spelcomputer niet vanzelf opnieuw? Klik dan op ▶.

## Een snelle eend

Zoek de regel met `controller.moveSprite`. Verander **100** in **150**.

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallApple, 0, 50)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**100** is de snelheid **opzij** (vx). De **0** erachter is de snelheid omhoog (vy): de eend kan alleen opzij.

## Minder tijd

Zoek `info.startCountdown(30)` en maak er **20** van.

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallApple, 0, 50)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**startCountdown** is Engels voor **start aftellen**. Veel woorden in JavaScript zijn Engels. Na een tijdje herken je ze vanzelf!

## Je eigen tekst

Zoek `"Gewonnen!"`. Verander de tekst **tussen de aanhalingstekens** in **Wat een vangst!**

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallApple, 0, 50)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

Tekst staat in JavaScript **altijd** tussen aanhalingstekens `" "`. Zo weet de computer: dit is geen code, dit is tekst.

## Sneller vallen

Zoek in `game.onUpdateInterval` de regel met `createProjectileFromSide`. Verander de **50** aan het eind in **80**.

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallApple, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

De **0** is vx (niet opzij), en **80** is vy: **sneller** naar beneden. ⬇️

## Taart!

Klik in dezelfde regel op `smallApple` en haal het weg. Typ `small`. Er verschijnt een **lijstje**! Kies **smallCake** en druk op **Enter**.

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

Dat lijstje heet **aanvullen**. De editor raadt wat je wilt typen. Zo hoef je niet alles te onthouden! 🎂

## 💡 Een foutje @showdialog

Een computer is heel **precies**. Mist er één haakje, dan snapt hij het niet meer.

Dan zie je een **rood kronkellijntje** onder de code, en een **foutmelding**. Dat is niet erg. Echte programmeurs zien dat **elke dag**! 🐛

## Maak een foutje

Haal in `scene.setBackgroundColor(7)` het laatste **haakje** `)` weg. Zie je het **rode lijntje**? Wijs het aan met je muis en lees de melding.

Zet het haakje daarna weer terug. Is het rode lijntje weg?

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**Tip:** met **Ctrl + Z** maak je een foutje ook ongedaan.

## Een nieuwe regel

Klik aan het **eind** van de regel `info.changeScoreBy(1)` en druk op **Enter**. Typ `eend.` (met de punt!). Kies **sayText** in het lijstje. Typ dan tussen de haakjes: `"Hap!", 500`

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    eend.sayText("Hap!", 500)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

Zie je dat de nieuwe regel **inspringt**, net als de regel erboven? Zo zie je dat hij **in** het overlap-blok zit. De eend zegt nu **Hap!**, een halve seconde lang. 🦆

## 🧩 Nu: stenen @showdialog

**Wat:** Je maakt **vallende stenen**. Vang je een steen, dan ben je een **leven** kwijt.

**Hoe:** Je **kopieert** het stuk code dat de taartjes laat vallen, en verandert de kopie. Net als **Dupliceren** bij blokken!

## Kopiëren

Selecteer met je muis de **vijf regels** van `game.onUpdateInterval(1000, function () {` tot en met de `})` eronder. Druk op **Ctrl + C** (kopiëren). Klik aan het **begin** van de regel `sprites.onOverlap` en druk op **Ctrl + V** (plakken).

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    eend.sayText("Hap!", 500)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

Nu staat het blok er **twee keer**. Er vallen dus twee keer zoveel taartjes. Dat maken we nu stenen.

## Steen in plaats van appel

Verander in de **kopie** alle drie de keren het woord `appel` in `steen`.

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
game.onUpdateInterval(1000, function () {
    let steen = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    eend.sayText("Hap!", 500)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

Een **variabele** mag heten zoals jij wilt. Een goede naam maakt je code makkelijk te lezen.

## Een steen tekenen

Haal in de kopie `sprites.food.smallCake` weg. Typ `sprites.space.` en kies **spaceSmallAsteroid0** in het lijstje.

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
game.onUpdateInterval(1000, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 80)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    eend.sayText("Hap!", 500)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

## Een vijand

Verander in de kopie `SpriteKind.Food` in `SpriteKind.Enemy`.

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
game.onUpdateInterval(1000, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 80)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    eend.sayText("Hap!", 500)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**Enemy** is Engels voor **vijand**. Nu geeft een steen geen punt.

## Als je een steen vangt

Kopieer het hele blok `sprites.onOverlap(...)`, alle vier de regels. Plak het **onderaan**, onder de laatste `})`. Verander in de kopie `SpriteKind.Food` in `SpriteKind.Enemy`. Verander `info.changeScoreBy(1)` in `info.changeLifeBy(-1)`, en haal de regel met `sayText` weg.

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
game.onUpdateInterval(1000, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 80)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    eend.sayText("Hap!", 500)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

**changeLifeBy** is **verander leven met**. **-1** is één leven eraf.

## Drie levens

Klik aan het eind van de regel `game.setGameOverMessage(true, "Wat een vangst!")` en druk op **Enter**. Typ `info.setLife(3)`

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
info.setLife(3)
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
game.onUpdateInterval(1000, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 80)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    eend.sayText("Hap!", 500)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

## Een eigen einde

Druk nog een keer op **Enter** en typ `game.setGameOverMessage(false, "Au, een steen!")`

```typescript
scene.setBackgroundColor(7)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 150, 0)
eend.setStayInScreen(true)
info.startCountdown(20)
game.setGameOverMessage(true, "Wat een vangst!")
info.setLife(3)
game.setGameOverMessage(false, "Au, een steen!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallCake, 0, 80)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
game.onUpdateInterval(1000, function () {
    let steen = sprites.createProjectileFromSide(sprites.space.spaceSmallAsteroid0, 0, 80)
    steen.x = randint(10, 150)
    steen.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    eend.sayText("Hap!", 500)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

**false** betekent **niet waar**: dit bericht zie je als je **verliest**. Bij **true** (waar) zie je het als je wint.

## Speel!

Vang zoveel mogelijk **taartjes**, en ontwijk de **stenen**! 🎂🪨

Na de les: open je spel bij je **projecten** en klik bovenaan op **Blokken**. Zie je jouw getypte code als blokken?

## Klaar! @showdialog

Knap! Je hebt **JavaScript** gelezen, veranderd en zelfs code **getypt**. Je weet nu: elk blok is een regel, en tekst staat tussen `" "`. In **les 36** schrijf je zelf een spel, helemaal in JavaScript! 🌟

🔑 **Geheime code: TOETSENBORD**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat de eend bij een steen **Au!** zeggen, met `eend.sayText`.
2. Kies een ander plaatje voor de eend: typ `sprites.duck.` en kijk in het lijstje.
3. Maak een **derde** soort vallend ding, met zijn eigen punten.

```template
scene.setBackgroundColor(9)
let eend = sprites.create(sprites.duck.duck1, SpriteKind.Player)
eend.setPosition(80, 100)
controller.moveSprite(eend, 100, 0)
eend.setStayInScreen(true)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(1000, function () {
    let appel = sprites.createProjectileFromSide(sprites.food.smallApple, 0, 50)
    appel.x = randint(10, 150)
    appel.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```
