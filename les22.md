# Les 22: Slang

## Welkom! @showdialog

Hoi! Vandaag maak je het beroemde spel **Slang**. 🐍

Je slang kruipt **vanzelf** over het scherm. Jij stuurt met de **pijltjes**. Eet je een **appel**, dan wordt de slang **langer**.

Maar pas op: bots je tegen de **rand**, of tegen je **eigen staart**? Dan is het game over!

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: de kop van de slang @showdialog

**Wat:** Je maakt de **kop** van je slang.

**Waarom:** De kop is het deel dat jij bestuurt. De staart komt er later achteraan.

## Een achtergrond

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Kies een **lichte kleur**, bijvoorbeeld **beige**.

```blocks
scene.setBackgroundColor(13)
```

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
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
```

## Een doosje voor de kop

Klik op het pijltje bij **mySprite** en kies **Nieuwe variabele...** Typ **kop** en klik op **Ok**.

```blocks
scene.setBackgroundColor(13)
let kop = sprites.create(img`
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
```

## Teken de kop

Klik op het **grijze vakje**. Maak het plaatje **klein**: typ linksonder **8** bij de breedte en **8** bij de hoogte. Teken een groene kop met oogjes. Klik op **Klaar**.

```blocks
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
```

**Waarom 8?** De slang loopt straks in stapjes van **8**. Is de kop ook 8 breed, dan sluiten alle stukjes mooi op elkaar aan.

## Begin links

Sleep ``||sprites:verplaats mySprite naar x 0 y 0||`` **onderaan** in ``||loops:bij opstarten||``. Kies **kop**. Typ x **20** en y **60**.

```blocks
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
```

## 💡 Stapjes @showdialog

Een slang glijdt niet, hij gaat in **stapjes**. Elke stap gaat de kop **8** puntjes verder. 🐾

Welke kant op? Dat onthoud je in twee variabelen:
• **stapX**: hoeveel opzij. **8** is naar rechts, **-8** naar links.
• **stapY**: hoeveel omhoog of omlaag. **-8** is omhoog, **8** omlaag.

Bij de start gaat de slang naar **rechts**: stapX is **8** en stapY is **0**.

## Twee variabelen

Klik op ``||variables:Variabelen||``. Maak een variabele **stapX** en een variabele **stapY**. Sleep ``||variables:stel stapX in op 0||`` **onderaan** in ``||loops:bij opstarten||`` en typ **8**. Sleep er ``||variables:stel stapY in op 0||`` onder.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
```

## Elke stap

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een lege plek. Typ **200**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
game.onUpdateInterval(200, function () {
})
```

Elke **200 ms** zet de slang een stap. Dat is **5 stappen per seconde**.

## Een stap opzij

Sleep ``||sprites:wijzig mySprite x met 0||`` uit ``||sprites:Sprites||`` **in** het nieuwe blok. Kies **kop**. Sleep ``||variables:stapX||`` op de **0**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
game.onUpdateInterval(200, function () {
    kop.x += stapX
})
```

## Een stap omhoog of omlaag

Dupliceer het wijzig-blok en zet de kopie eronder. Klik op **x** en kies **y**. Sleep ``||variables:stapY||`` op ``||variables:stapX||``.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
```

## Probeer het

Kruipt de kop naar **rechts**, stapje voor stapje? Hij verdwijnt aan de rand van het scherm. Dat lossen we straks op.

## 🧩 Nu: sturen @showdialog

**Wat:** Druk je op een pijltje, dan verander je **stapX** en **stapY**.

**Waarom:** Dan gaat de slang de andere kant op. En hij **blijft** die kant op gaan, ook als je het pijltje loslaat.

## Naar rechts

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een lege plek. Klik op **A** en kies **rechts**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## Stapjes naar rechts

Zet ``||variables:stel stapX in op 0||`` en ``||variables:stel stapY in op 0||`` **in** het rechts-blok. Typ bij stapX **8**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
```

## Naar links

Dupliceer het **hele** rechts-blok. Klik in de kopie op **rechts** en kies **links**. Typ bij stapX **-8**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
```

**Let op:** de kopie is eerst **grijs**. Zodra je **links** kiest, doet hij het wel.

## Omhoog

Dupliceer het blok nog een keer en kies **omhoog**. Typ bij stapX **0** en bij stapY **-8**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
```

## Omlaag

Dupliceer het blok nog een keer en kies **omlaag**. Typ bij stapX **0** en bij stapY **8**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
```

## Probeer het

Stuur je slang met de **pijltjes** over het scherm. Blijft hij in een rechte lijn doorgaan als je loslaat? 🐍

## 🧩 Nu: de rand @showdialog

**Wat:** Gaat de kop van het scherm af, dan is het **game over**.

**Waarom:** In Slang mag je niet tegen de rand botsen.

Een sprite kan zichzelf **automatisch vernietigen** als hij helemaal van het scherm af is. Daar maak je gebruik van!

## Weg als je van het scherm gaat

Sleep ``||sprites:stel mySprite in op automatisch vernietigen UIT||`` **onderaan** in ``||loops:bij opstarten||``. Kies **kop** en klik op **UIT**, zodat er **AAN** staat.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
```

## Als de kop vernietigd wordt

Sleep ``||sprites:op vernietigen van sprite van type Player||`` uit ``||sprites:Sprites||`` naar een lege plek.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
})
```

## Game over

Sleep ``||game:game over VERLIES||`` uit ``||game:Spel||`` **in** het nieuwe blok.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Probeer het

Stuur de kop van het scherm af. Zie je **Helaas!**?

## 🧩 Nu: een appel @showdialog

**Wat:** Er ligt een **appel**. Eet je hem op, dan krijg je een **punt** en springt de appel naar een nieuwe plek.

**Waarom:** Straks wordt je slang **langer** als je een appel eet. Je score is dan precies **hoe lang je staart is**!

## Maak een appel

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Maak een nieuwe variabele **appel**. Klik op **Player** en kies **Food**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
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
    `, SpriteKind.Food)
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
```

## Teken een appel

Maak het plaatje weer **8 bij 8** en teken een rode appel. 🍎

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
```

## Als je de appel eet

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een lege plek. Kies bij het tweede type **Food**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
})
```

## Een punt

Sleep ``||info:verander score met 1||`` uit ``||info:Info||`` **in** het nieuwe blok.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
})
```

## Een nieuwe appel

Sleep ``||sprites:verplaats mySprite naar x 0 y 0||`` onder het score-blok. Kies **appel**. Zet bij x ``||math:kies willekeurig 0 tot 10||`` met **10** tot **150**, en bij y een ``||math:kies willekeurig 0 tot 10||`` met **10** tot **110**.

```blocks
let stapY = 0
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    appel.setPosition(randint(10, 150), randint(10, 110))
})
```

## Probeer het

Stuur naar de appel. Krijg je een **punt**, en springt de appel weg? 🍎

## 💡 Een lijst @showdialog

De staart van je slang bestaat uit **stukjes**. Bij elke stap komt er een stukje bij, precies waar de kop **net was**.

Al die stukjes bewaar je in een **lijst**. Een lijst is een rij doosjes achter elkaar, net als de wagons van een trein. 🚂 In het Arcade-blok heet een lijst een **matrix**.

• Een nieuw stukje komt **achteraan** de lijst.
• Is de staart **te lang**? Dan haal je het **oudste** stukje weg: het **eerste** van de lijst.

## Een lege lijst

Maak een variabele **staart**. Sleep ``||variables:stel staart in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **Geavanceerd** en dan op ``||arrays:Matrices||``. Sleep ``||arrays:matrix van||`` op de **0**. Klik op het **minnetje** tot er **lege lijst** staat.

```blocks
let stapY = 0
let staart: Sprite[] = []
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
staart = []
game.onUpdateInterval(200, function () {
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    appel.setPosition(randint(10, 150), randint(10, 110))
})
```

Bij de start heeft je slang nog **geen** staart. De lijst is dus leeg.

## Een stukje erbij

Sleep ``||arrays:list voeg waarde toe aan einde||`` **bovenaan** in het blok ``||game:bij spel update elke 200 ms||``. Kies **staart**. Sleep ``||sprites:projectiel van mySprite met vx 50 vy 50||`` uit ``||sprites:Sprites||`` op de waarde. Kies **kop** en typ bij vx en vy **0**.

```blocks
let stapY = 0
let staart: Sprite[] = []
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
staart = []
game.onUpdateInterval(200, function () {
    staart.push(sprites.createProjectileFromSprite(img`
        . . . . . . . .
        . . . . . . . .
        . . . . . . . .
        . . . . . . . .
        . . . . . . . .
        . . . . . . . .
        . . . . . . . .
        . . . . . . . .
        `, kop, 0, 0))
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    appel.setPosition(randint(10, 150), randint(10, 110))
})
```

**Waarom bovenaan?** Het stukje komt op de plek van de kop, **voordat** de kop een stap zet.

## Teken een stukje staart

Klik op het vakje in het projectiel-blok. Maak het plaatje **8 bij 8** en teken een groen blokje.

```blocks
let stapY = 0
let staart: Sprite[] = []
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
staart = []
game.onUpdateInterval(200, function () {
    staart.push(sprites.createProjectileFromSprite(img`
        . 6 6 6 6 6 6 .
        6 6 7 7 7 7 6 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 6 7 7 7 7 6 6
        . 6 6 6 6 6 6 .
        `, kop, 0, 0))
    kop.x += stapX
    kop.y += stapY
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    appel.setPosition(randint(10, 150), randint(10, 110))
})
```

## Probeer het

Kruip rond. Hé, je slang laat een **eindeloze streep** achter! Dat moet korter.

## Te lang?

Sleep ``||logic:als waar dan||`` **onderaan** in het blok ``||game:bij spel update elke 200 ms||``. Zet er ``||logic:0 = 0||`` op, en kies **>**. Sleep ``||arrays:lengte van matrix list||`` in het **linkergat** en kies **staart**.

```blocks
let stapY = 0
let staart: Sprite[] = []
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
staart = []
game.onUpdateInterval(200, function () {
    staart.push(sprites.createProjectileFromSprite(img`
        . 6 6 6 6 6 6 .
        6 6 7 7 7 7 6 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 6 7 7 7 7 6 6
        . 6 6 6 6 6 6 .
        `, kop, 0, 0))
    kop.x += stapX
    kop.y += stapY
    if (staart.length > 0) {
    }
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    appel.setPosition(randint(10, 150), randint(10, 110))
})
```

**lengte van matrix** zegt hoeveel stukjes er in de lijst zitten.

## Zo lang als je score

Sleep ``||info:score||`` uit ``||info:Info||`` in het **rechtergat**.

```blocks
let stapY = 0
let staart: Sprite[] = []
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
staart = []
game.onUpdateInterval(200, function () {
    staart.push(sprites.createProjectileFromSprite(img`
        . 6 6 6 6 6 6 .
        6 6 7 7 7 7 6 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 6 7 7 7 7 6 6
        . 6 6 6 6 6 6 .
        `, kop, 0, 0))
    kop.x += stapX
    kop.y += stapY
    if (staart.length > info.score()) {
    }
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    appel.setPosition(randint(10, 150), randint(10, 110))
})
```

**Wat staat er nu?** _Als de staart meer stukjes heeft dan je score._ Je score is dus de **lengte** van je slang!

## Weg met het oudste stukje

Sleep ``||sprites:vernietig mySprite||`` **in** het als-blok. Sleep ``||arrays:haal eerste waarde op uit list en verwijder deze||`` uit ``||arrays:Matrices||`` op **mySprite**. Kies **staart**.

```blocks
let stapY = 0
let staart: Sprite[] = []
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
staart = []
game.onUpdateInterval(200, function () {
    staart.push(sprites.createProjectileFromSprite(img`
        . 6 6 6 6 6 6 .
        6 6 7 7 7 7 6 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 6 7 7 7 7 6 6
        . 6 6 6 6 6 6 .
        `, kop, 0, 0))
    kop.x += stapX
    kop.y += stapY
    if (staart.length > info.score()) {
        sprites.destroy(staart.shift())
    }
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    appel.setPosition(randint(10, 150), randint(10, 110))
})
```

Het **eerste** stukje is het **oudste**: het puntje van de staart.

## Probeer het

Eet een appel. Komt er een **stukje staart** bij? Eet er nog een paar. Groeit je slang? 🐍🐍

## 🧩 Nu: niet in je eigen staart bijten @showdialog

**Wat:** Raakt de kop een stukje **staart**, dan is het **game over**.

**Waarom:** Dat is de echte uitdaging van Slang. Hoe langer je slang, hoe moeilijker!

De stukjes staart zijn **projectielen**. Je kijkt dus of de kop een projectiel raakt.

## Als je je staart raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een lege plek. Kies bij het tweede type **Projectile**.

```blocks
let stapY = 0
let staart: Sprite[] = []
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
staart = []
game.onUpdateInterval(200, function () {
    staart.push(sprites.createProjectileFromSprite(img`
        . 6 6 6 6 6 6 .
        6 6 7 7 7 7 6 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 6 7 7 7 7 6 6
        . 6 6 6 6 6 6 .
        `, kop, 0, 0))
    kop.x += stapX
    kop.y += stapY
    if (staart.length > info.score()) {
        sprites.destroy(staart.shift())
    }
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    appel.setPosition(randint(10, 150), randint(10, 110))
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

## Au!

Dupliceer ``||game:game over VERLIES||`` en zet de kopie **in** het nieuwe blok.

```blocks
let stapY = 0
let staart: Sprite[] = []
scene.setBackgroundColor(13)
let kop = sprites.create(img`
    . 7 7 7 7 7 7 .
    7 7 7 7 7 7 7 7
    7 f 7 7 7 7 f 7
    7 1 7 7 7 7 1 7
    7 7 7 7 7 7 7 7
    7 7 7 2 2 7 7 7
    7 7 7 7 7 7 7 7
    . 7 7 7 7 7 7 .
    `, SpriteKind.Player)
kop.setPosition(20, 60)
let stapX = 8
stapY = 0
kop.setFlag(SpriteFlag.AutoDestroy, true)
game.setGameOverMessage(false, "Helaas!")
let appel = sprites.create(img`
    . . . . e 7 . .
    . . . e 7 7 . .
    . 2 2 e 2 2 2 .
    2 2 2 2 2 2 2 f
    2 1 2 2 2 2 2 f
    2 2 2 2 2 2 2 f
    . 2 2 2 2 2 f .
    . . f f f . . .
    `, SpriteKind.Food)
staart = []
game.onUpdateInterval(200, function () {
    staart.push(sprites.createProjectileFromSprite(img`
        . 6 6 6 6 6 6 .
        6 6 7 7 7 7 6 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 7 7 7 7 7 7 6
        6 6 7 7 7 7 6 6
        . 6 6 6 6 6 6 .
        `, kop, 0, 0))
    kop.x += stapX
    kop.y += stapY
    if (staart.length > info.score()) {
        sprites.destroy(staart.shift())
    }
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 8
    stapY = 0
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = -8
    stapY = 0
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = -8
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    stapX = 0
    stapY = 8
})
sprites.onDestroyed(SpriteKind.Player, function (sprite) {
    game.gameOver(false)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    info.changeScoreBy(1)
    appel.setPosition(randint(10, 150), randint(10, 110))
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
```

## Speel!

Klik op het **rondje met het pijltje** en speel Slang. Hoe lang wordt jouw slang? 🐍🍎

**Tip:** keer niet **zomaar om**. Dan bots je meteen tegen je eigen staart!

## Klaar! @showdialog

Je hebt **Slang** gemaakt! Je slang loopt in **stapjes**, je stuurt met **variabelen** en de staart zit in een **lijst**. 🌟

🔑 **Geheime code: RATELSLANG**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak je slang **sneller**: verander **200** in **150**.
2. Laat je slang **Mjam!** zeggen als hij een appel eet. Zoek ``||sprites:mySprite zeg :)||``.
3. Zorg dat je **niet zomaar kunt omkeren**: zet bij het links-blok een **als**: alleen als stapX niet **8** is.
