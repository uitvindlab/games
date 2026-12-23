# Les 34: Jouw twist en een echte test

## Welkom! @showdialog

Hoi! Dit is les 34, niveau ★★★ **uitdagend**. Je bouwt verder aan het **skelet** uit **les 33**. 🦴

Vandaag doe je twee dingen die echte spelmakers ook doen:
1. Je geeft je spel een **twist**: iets wat het **anders** en **spannender** maakt.
2. Je laat iemand je spel **testen**, en je maakt het **beter**.

Pak je **papier** van les 33 erbij. ✏️

## Je skelet staat klaar

Het skelet uit les 33 staat al in het werkveld. Speel het even.

Heb je in les 33 je **eigen** held, doel en gevaar getekend? Teken ze dan hier opnieuw: klik op de plaatjes in ``||loops:bij opstarten||``.

## 💡 Wat is een twist? @showdialog

Een **twist** is een **draai** aan je spel. Een slim extraatje dat het spannender maakt. 🌀

Een paar ideeën:
- 📈 Het gevaar wordt **steeds sneller**.
- ⭐ Soms verschijnt er een **bonus**, maar maar heel even.
- 👻 Er komen **meer** gevaren bij.
- ⏱️ Je moet winnen **voordat de tijd op is**.
- 🏃 Het doel **loopt weg** van je.

In deze les bouw je de eerste **twee** samen. Daarna mag je er zelf een kiezen.

## 🧩 Twist 1: steeds sneller @showdialog

**Wat:** Elke **5 seconden** wordt het gevaar een beetje **sneller**.

**Waarom:** Aan het begin is het makkelijk. Hoe langer je speelt, hoe spannender het wordt. 📈

## Een variabele voor de snelheid

Klik op ``||variables:Variabelen||`` en maak een variabele: **snelheid**. Sleep ``||variables:stel snelheid in op 0||`` in ``||loops:bij opstarten||``, **boven** het blok ``||sprites:zet gevaar volg held met snelheid 30||``. Typ **30**.

```blocks
let snelheid: number = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, 30)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
```

**Waarom erboven?** De computer doet de blokken van **boven naar beneden**. Het doosje moet al **30** zijn voordat het gevaar gaat volgen.

## Volg met die snelheid

Sleep het ronde blokje ``||variables:snelheid||`` op de **30** in het blok ``||sprites:zet gevaar volg held met snelheid 30||``.

```blocks
let snelheid: number = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
```

**Waarom?** Nu staat de snelheid in een **doosje**. Als het doosje verandert, kun je het gevaar sneller maken.

## Elke 5 seconden

Sleep ``||game:bij spel update elke 500 ms||`` uit ``||game:Spel||`` naar een **lege plek**. Typ **5000**.

```blocks
let snelheid: number = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
})
```

## Een beetje sneller

Sleep ``||variables:verander snelheid met 1||`` **in** het nieuwe blok. Typ **5**.

```blocks
let snelheid: number = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
})
```

## Nu echt sneller

Sleep ``||sprites:zet myEnemy volg mySprite||`` eronder. Kies **gevaar** en **held**. Klik op het **plusje** en sleep ``||variables:snelheid||`` op de snelheid.

```blocks
let snelheid: number = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
```

**Waarom nog een keer?** Het volg-blok onthoudt de snelheid van **toen**. Je moet het opnieuw zeggen, met de **nieuwe** snelheid.

## Probeer het

Speel een tijdje. Wordt het gevaar **steeds sneller**? 😰

## 🧩 Twist 2: een bonus-ster @showdialog

**Wat:** Elke **8 seconden** verschijnt er een **ster**. Maar hij is er maar **3 seconden**! Pak je hem op tijd, dan krijg je een **extra leven**. ⭐

**Waarom:** Nu moet je kiezen: snel naar de ster, of veilig blijven?

## Elke 8 seconden

Sleep nog een ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **8000**.

```blocks
let snelheid: number = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
})
```

## Een ster

Sleep ``||variables:stel mySprite in op maak soort sprite||`` **in** het nieuwe blok. Maak een **nieuwe variabele**: **ster**.

```blocks
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `, SpriteKind.Player)
})
```

## Teken de ster

Klik op het **grijze vakje** in het ster-blok. Teken een gele **ster**. Klik op **Klaar**. ⭐

```blocks
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . f f . . . .
        . . . f 5 5 f . . .
        f f f f 5 5 f f f f
        f 5 5 5 5 5 5 5 5 f
        . f 5 5 5 5 5 5 f .
        . . f 5 5 5 5 f . .
        . f 5 5 f f 5 5 f .
        f 5 5 f . . f 5 5 f
        f f . . . . . . f f
        `, SpriteKind.Player)
})
```

## Soort Bonus

Klik op **Player** in het ster-blok, kies **Voeg een nieuwe kind toe...** (kind betekent **soort**) en typ **Bonus**.

```blocks
namespace SpriteKind {
    export const Bonus = SpriteKind.create()
}
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . f f . . . .
        . . . f 5 5 f . . .
        f f f f 5 5 f f f f
        f 5 5 5 5 5 5 5 5 f
        . f 5 5 5 5 5 5 f .
        . . f 5 5 5 5 f . .
        . f 5 5 f f 5 5 f .
        f 5 5 f . . f 5 5 f
        f f . . . . . . f f
        `, SpriteKind.Bonus)
})
```

Een bonus is geen doel en geen gevaar. Daarom krijgt hij een **eigen soort**.

## Ergens op het scherm

Sleep ``||sprites:verplaats mySprite naar x y||`` eronder. Kies **ster**. Zet er twee keer ``||math:kies willekeurig||`` in: **10 tot 150** en **10 tot 110**.

```blocks
namespace SpriteKind {
    export const Bonus = SpriteKind.create()
}
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . f f . . . .
        . . . f 5 5 f . . .
        f f f f 5 5 f f f f
        f 5 5 5 5 5 5 5 5 f
        . f 5 5 5 5 5 5 f .
        . . f 5 5 5 5 f . .
        . f 5 5 f f 5 5 f .
        f 5 5 f . . f 5 5 f
        f f . . . . . . f f
        `, SpriteKind.Bonus)
    ster.setPosition(randint(10, 150), randint(10, 110))
})
```

## Maar 3 seconden

Sleep ``||sprites:stel mySprite x in op 0||`` eronder. Kies **ster**. Klik op **x** en kies **levensduur**. Typ **3000**.

```blocks
namespace SpriteKind {
    export const Bonus = SpriteKind.create()
}
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . f f . . . .
        . . . f 5 5 f . . .
        f f f f 5 5 f f f f
        f 5 5 5 5 5 5 5 5 f
        . f 5 5 5 5 5 5 f .
        . . f 5 5 5 5 f . .
        . f 5 5 f f 5 5 f .
        f 5 5 f . . f 5 5 f
        f f . . . . . . f f
        `, SpriteKind.Bonus)
    ster.setPosition(randint(10, 150), randint(10, 110))
    ster.lifespan = 3000
})
```

**Levensduur** is hoe lang een sprite **leeft**. Na **3000 ms** (3 seconden) verdwijnt de ster vanzelf. ⏳

## Ster gepakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Bonus**.

```blocks
namespace SpriteKind {
    export const Bonus = SpriteKind.create()
}
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . f f . . . .
        . . . f 5 5 f . . .
        f f f f 5 5 f f f f
        f 5 5 5 5 5 5 5 5 f
        . f 5 5 5 5 5 5 f .
        . . f 5 5 5 5 f . .
        . f 5 5 f f 5 5 f .
        f 5 5 f . . f 5 5 f
        f f . . . . . . f f
        `, SpriteKind.Bonus)
    ster.setPosition(randint(10, 150), randint(10, 110))
    ster.lifespan = 3000
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bonus, function (sprite, otherSprite) {
})
```

## Weg met de ster

Sleep ``||sprites:vernietig mySprite||`` erin. Sleep **otherSprite** op **mySprite**.

```blocks
namespace SpriteKind {
    export const Bonus = SpriteKind.create()
}
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . f f . . . .
        . . . f 5 5 f . . .
        f f f f 5 5 f f f f
        f 5 5 5 5 5 5 5 5 f
        . f 5 5 5 5 5 5 f .
        . . f 5 5 5 5 f . .
        . f 5 5 f f 5 5 f .
        f 5 5 f . . f 5 5 f
        f f . . . . . . f f
        `, SpriteKind.Bonus)
    ster.setPosition(randint(10, 150), randint(10, 110))
    ster.lifespan = 3000
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bonus, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Extra leven

Sleep ``||info:verander leven met -1||`` eronder. Typ **1**.

```blocks
namespace SpriteKind {
    export const Bonus = SpriteKind.create()
}
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . f f . . . .
        . . . f 5 5 f . . .
        f f f f 5 5 f f f f
        f 5 5 5 5 5 5 5 5 f
        . f 5 5 5 5 5 5 f .
        . . f 5 5 5 5 f . .
        . f 5 5 f f 5 5 f .
        f 5 5 f . . f 5 5 f
        f f . . . . . . f f
        `, SpriteKind.Bonus)
    ster.setPosition(randint(10, 150), randint(10, 110))
    ster.lifespan = 3000
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bonus, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(1)
})
```

**+1** leven. Een cadeautje! ❤️

## Probeer het

Verschijnt er af en toe een **ster**? Verdwijnt hij weer na 3 seconden? Krijg je een **hartje** erbij als je hem pakt?

## 🧪 Nu: testen met iemand @showdialog

Jij kent je spel **heel goed**. Daardoor zie je niet meer wat er **lastig** is. Daarom laten spelmakers **anderen** testen.

Vraag iemand om je spel te spelen: een **vriend**, je **broer of zus**, of je **juf, meester, papa of mama**.

**De regels voor jou:**
1. 🤐 **Niks uitleggen!** Zeg alleen: _"Wil je mijn spel spelen?"_
2. 🙌 **Handen thuis.** Laat je tester zelf ontdekken hoe het werkt.
3. 👀 **Kijk goed**, en schrijf op wat je ziet.

## 📝 Je testkaartje @showdialog

Neem dit kaartje over op je papier. Vul het in **terwijl** je tester speelt:

| Wat zag je? | Aantekening |
|---|---|
| 😀 Waar **lachte** of **juichte** je tester? | ... |
| 🤔 Waar wist je tester **niet wat te doen**? | ... |
| 😤 Wat vond je tester **te moeilijk** of **te makkelijk**? | ... |
| 💬 Wat **zei** je tester tijdens het spelen? | ... |

**Na het spelen** vraag je:
- Wat vond je het **leukst**?
- Wat was **lastig** of **onduidelijk**?
- Wat zou **jij** veranderen?

**Niet boos worden** om wat je tester zegt. Elk antwoord helpt je spel beter te maken! 💪

## De test

Laat je tester nu **twee keer** spelen. Vul je **testkaartje** in.

Klaar? Ga dan naar de volgende stap.

## 💡 Eén ding verbeteren @showdialog

Kijk naar je testkaartje. Kies **één** ding om te verbeteren. Niet alles tegelijk!

Heel vaak weet een tester **niet wat het doel is**. Dat los je nu eerst op, met een **uitleg** aan het begin.

## Uitleg aan het begin

Klik op ``||game:Spel||``. Sleep ``||game:splash||`` **onderaan** in ``||loops:bij opstarten||``. Typ **Pak 10 keer het doel!** Klik op het **plusje** en typ op de tweede regel **Pas op voor het gevaar**.

```blocks
namespace SpriteKind {
    export const Bonus = SpriteKind.create()
}
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.splash("Pak 10 keer het doel!", "Pas op voor het gevaar")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 5
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . f f . . . .
        . . . f 5 5 f . . .
        f f f f 5 5 f f f f
        f 5 5 5 5 5 5 5 5 f
        . f 5 5 5 5 5 5 f .
        . . f 5 5 5 5 f . .
        . f 5 5 f f 5 5 f .
        f 5 5 f . . f 5 5 f
        f f . . . . . . f f
        `, SpriteKind.Bonus)
    ster.setPosition(randint(10, 150), randint(10, 110))
    ster.lifespan = 3000
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bonus, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(1)
})
```

**splash** is Engels voor een **startscherm**. Het spel begint pas als je op **A** drukt. Schrijf op wat er in **jouw** spel moet gebeuren!

## Niet te moeilijk

Vond je tester het gevaar **te snel**? Typ in ``||variables:verander snelheid met 5||`` dan een **3**.

```blocks
namespace SpriteKind {
    export const Bonus = SpriteKind.create()
}
let snelheid: number = null
let ster: Sprite = null
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
snelheid = 30
gevaar.follow(held, snelheid)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.splash("Pak 10 keer het doel!", "Pas op voor het gevaar")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
game.onUpdateInterval(5000, function () {
    snelheid += 3
    gevaar.follow(held, snelheid)
})
game.onUpdateInterval(8000, function () {
    ster = sprites.create(img`
        . . . . f f . . . .
        . . . f 5 5 f . . .
        f f f f 5 5 f f f f
        f 5 5 5 5 5 5 5 5 f
        . f 5 5 5 5 5 5 f .
        . . f 5 5 5 5 f . .
        . f 5 5 f f 5 5 f .
        f 5 5 f . . f 5 5 f
        f f . . . . . . f f
        `, SpriteKind.Bonus)
    ster.setPosition(randint(10, 150), randint(10, 110))
    ster.lifespan = 3000
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Bonus, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(1)
})
```

Vond je tester het juist **te makkelijk**? Kies dan een **groter** getal. Kleine getallen veranderen is **tunen**: zo stellen spelmakers hun spel precies goed af. 🎛️

## Nog een test

Laat je tester (of iemand anders) **nog een keer** spelen. Is het nu **beter**?

Dat heet **testen en verbeteren**. Echte spelmakers doen dat honderden keren! 🔁

## Klaar! @showdialog

Knap! Je spel heeft nu een eigen **twist**, en je hebt het laten **testen** en **verbeterd**. Daarmee ben je een echte **spelontwerper**! 🎮🏆

🔑 **Geheime code: PROEFKONIJN**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Kies een twist van de lijst die je **nog niet** hebt gebouwd, bijvoorbeeld een **tweede** gevaar of een **tijdslimiet**.
2. Laat een **derde** persoon testen. Zeggen ze hetzelfde als je eerste tester?
3. Geef je spel een **naam** en zet die in het startscherm (``||game:splash||``).

```template
scene.setBackgroundColor(7)
let held = sprites.create(img`
    . . . . . f f f f f . . . . . .
    . . . . f 4 4 4 4 4 f . . . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d f d d d f d f . . . .
    . . . f d d d d d d d f . . . .
    . . . f d d 2 2 2 d d f . . . .
    . . . . f d d d d d f . . . . .
    . . . f 8 8 8 8 8 8 8 f . . . .
    . . f 8 8 8 8 8 8 8 8 8 f . . .
    . . f d f 8 8 8 8 8 f d f . . .
    . . . f f 8 8 8 8 8 f f . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f 9 9 f 9 9 f . . . . .
    . . . . f e e f e e f . . . . .
    . . . . . f f . f f . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(held)
held.setStayInScreen(true)
let doel = sprites.create(img`
    . . f f f f . .
    . f 5 5 5 5 f .
    f 5 5 1 5 5 5 f
    f 5 1 5 5 4 5 f
    f 5 5 5 5 4 5 f
    f 5 5 5 4 4 5 f
    . f 5 4 4 5 f .
    . . f f f f . .
    `, SpriteKind.Food)
doel.setPosition(randint(10, 150), randint(10, 110))
game.setGameOverMessage(true, "Gewonnen!")
let gevaar = sprites.create(img`
    . . . . . f f f f f f . . . . .
    . . . f f 1 1 1 1 1 1 f f . . .
    . . f 1 1 1 1 1 1 1 1 1 1 f . .
    . f 1 1 1 1 1 1 1 1 1 1 1 1 f .
    . f 1 1 f f 1 1 1 1 f f 1 1 f .
    f 1 1 1 f f 1 1 1 1 f f 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 f f 1 1 1 1 1 1 f
    f 1 1 1 1 1 f 1 1 f 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 1 1 1 1 1 1 1 1 1 1 1 1 f
    f 1 1 f 1 1 1 f f 1 1 1 f 1 1 f
    f 1 f . f 1 f . . f 1 f . f 1 f
    . f . . . f . . . . f . . . f .
    `, SpriteKind.Enemy)
gevaar.setPosition(150, 110)
gevaar.follow(held, 30)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
info.onScore(10, function () {
    game.gameOver(true)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    info.changeLifeBy(-1)
    otherSprite.setPosition(randint(10, 150), randint(10, 110))
})
```
