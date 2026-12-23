# Les 39: Dino-renner

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Dino-renner**. 🦖

Je dino rent door de **woestijn**. Van rechts komen steeds **cactussen** aan. Druk op **A** en **spring** eroverheen!

Elke cactus die je overspringt is een **punt**. Maar let op: het spel gaat steeds **sneller**. 🌵

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een dino in de woestijn @showdialog

**Wat:** Je maakt een zandkleurige woestijn met een dino erin.

**Waarom:** Zonder dino valt er niks te springen!

## Een woestijn

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Klik op het **kleurenrondje** en kies **lichtbruin**, de kleur van zand.

```blocks
scene.setBackgroundColor(13)
```

Nu is je hele scherm zo geel-bruin als zand. 🏜️

## 💡 Wat is een sprite? @showdialog

In een spel heet een plaatje dat kan bewegen een **sprite** (zeg: sprajt). 👾

Je dino is een sprite. Elke cactus straks ook.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onder** het achtergrond-blok.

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

**Wat doet dit blokje?** Het maakt een sprite en stopt hem in een doosje met de naam **mySprite**. Dat is Engels voor "mijn sprite".

## Teken een dino

Klik op het **grijze vakje** in het blok. Teken een dino die naar **rechts** kijkt, en klik op **Klaar**. 🦖

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
```

**Tip:** geef je dino een kleur die je goed ziet op het zand, bijvoorbeeld oranje of paars.

## Naar links

Sleep ``||sprites:verplaats mySprite naar x y||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Typ **30** bij x en **100** bij y.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
```

**x 30** is bijna helemaal **links**. Zo zie je de cactussen straks op tijd aankomen.

## 💡 Wat is zwaartekracht? @showdialog

Spring je omhoog, dan kom je altijd weer **naar beneden**. Dat komt door **zwaartekracht**. 🍎

Een computer kent geen zwaartekracht. Die zet jij erin! Je geeft je dino een **versnelling naar beneden**. Dat heet **ay**: de versnelling in de **y**-richting.

## Zwaartekracht

Sleep ``||sprites:stel mySprite x in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **x** en kies **ay (versnelling y)**. Typ **500**.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
```

**Let op:** kies echt **ay**, met een **a**. Niet **y** en niet **vy**.

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
```

De onderkant van het scherm is nu de **grond**. Daar landt je dino op.

## Probeer het

Kijk naar de spelcomputer. Valt je dino naar **beneden**? En blijft hij onderaan staan? 🦖

## 🧩 Nu: springen @showdialog

**Wat:** Druk je op **A**, dan springt je dino omhoog.

**Waarom:** Zo kom je straks over de cactussen heen!

## Als je op A drukt

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een **lege plek** in het werkveld.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

**Let op:** dit blok zet je **niet** in bij opstarten. Het staat los, en wacht tot jij op A drukt.

## Spring omhoog

Sleep ``||sprites:stel mySprite x in op 0||`` **in** het blok ``||controller:op A knop ingedrukt||``. Klik op **x** en kies **vy (snelheid y)**. Typ **-200**.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    mySprite.vy = -200
})
```

**vy** is de snelheid omhoog en omlaag. **Een min** betekent: **omhoog**! De zwaartekracht trekt je dino daarna weer naar beneden.

## Probeer het

Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Springt je dino? 🦘

Druk nu een paar keer **snel achter elkaar** op A. Oei: je dino vliegt weg! Dat lossen we op.

## 💡 Alleen springen van de grond @showdialog

Een echte dino kan niet springen **in de lucht**. Hij moet eerst met zijn poten op de **grond** staan. 🦶

Daarom zeg je: **als** de dino op de grond staat, **dan** mag hij springen.

Hoe weet de computer dat? De dino staat op de grond als zijn **y** groot is. Weet je nog? Hoe groter **y**, hoe verder naar **beneden**.

## Als ... dan

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan||`` in het A-blok. Sleep het blok ``||sprites:stel mySprite vy (snelheid y) in op -200||`` **in** ``||logic:als dan||``.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (true) {
        mySprite.vy = -200
    }
})
```

Wat in ``||logic:als dan||`` staat, gebeurt **alleen** als het klopt wat er bovenaan staat.

## Een vergelijking

Sleep ``||logic:0 < 0||`` uit ``||logic:Logisch||`` op het woord **waar**.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (0 < 0) {
        mySprite.vy = -200
    }
})
```

Met dit blok kun je twee getallen **vergelijken**: welke is groter?

## Staat de dino op de grond?

Sleep ``||sprites:mySprite x||`` uit ``||sprites:Sprites||`` op de **eerste 0**. Klik op **x** en kies **y**. Klik op het **<** en kies **>**. Typ rechts **100**.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
```

**Wat staat er nu?** _Als de y van de dino groter is dan 100._ Dat betekent: als hij helemaal **onderaan** staat. Pas dan mag hij springen!

## Probeer het

Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Druk ook een paar keer snel achter elkaar. Springt je dino nu alleen nog **vanaf de grond**? 👍

## 🧩 Nu: cactussen @showdialog

**Wat:** Elke anderhalve seconde rolt er een **cactus** van rechts naar je toe.

**Waarom:** Daar moet je dino overheen springen!

## 💡 Steeds opnieuw @showdialog

Een klok tikt **steeds opnieuw**: tik, tik, tik. ⏰

Het blok ``||game:bij spel update elke 500 ms||`` werkt net zo. Wat erin staat, gebeurt steeds opnieuw.

**ms** betekent milliseconde. **1500 ms** is **anderhalve seconde**.

## Elke anderhalve seconde

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **1500**.

```blocks
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
})
```

## 💡 Wat is een projectiel? @showdialog

Een **projectiel** is een sprite die **vanzelf beweegt**. 🎳

Net als een bowlingbal: je geeft één duw, en hij rolt zelf verder. Is hij van het scherm af? Dan ruimt de computer hem **vanzelf** op.

Een cactus die naar je toe komt is dus een projectiel!

## Een cactus

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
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
        `, 50, 50)
})
```

**projectile** is het Engelse woord voor projectiel. Dat doosje heeft steeds de **nieuwste** cactus.

## Teken een cactus

Klik op het **grijze vakje** in het projectiel-blok. Teken een groene cactus, en klik op **Klaar**. 🌵

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, 50, 50)
})
```

**Tip:** maak de cactus niet hoger dan je dino. Anders kom je er niet overheen.

## Naar links

Typ bij **vx** **-80** en bij **vy** een **0**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, -80, 0)
})
```

**Een min bij vx** betekent: naar **links**. De cactus start **rechts** en komt naar je dino toe.

## Op de grond

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het projectiel-blok. Kies bij het eerste pijltje **projectile**. Klik op **x** en kies **y**. Typ **112**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, -80, 0)
    projectile.y = 112
})
```

**Waarom 112?** Het scherm is **120** hoog. Met **112** staat de cactus precies op de **grond**, net als je dino.

## Probeer het

Komen er cactussen aan? Spring er maar overheen! Loop je ertegenaan, dan gebeurt er nog niks...

## 🧩 Nu: au, een cactus! @showdialog

**Wat:** Raakt je dino een cactus, dan is het spel **afgelopen**.

**Waarom:** Anders is springen niet spannend!

Als twee sprites elkaar raken, heet dat **overlappen**. Je dino is soort **Player** (speler). Een cactus is soort **Projectile** (projectiel).

## Als je een cactus raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Projectile**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, -80, 0)
    projectile.y = 112
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

**Wat staat er nu?** _Als de speler een projectiel raakt._ Dus: als je dino tegen een cactus loopt!

## Game over

Klik op ``||game:Spel||``. Sleep ``||game:game over WIN||`` **in** het overlap-blok. Klik op **WIN** en kies **VERLIES**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, -80, 0)
    projectile.y = 112
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
```

Raak je een cactus, dan is het spel nu **voorbij**.

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
game.setGameOverMessage(false, "Helaas!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, -80, 0)
    projectile.y = 112
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## 🧩 Nu: punten @showdialog

**Wat:** Voor elke cactus die je overspringt, krijg je een **punt**.

**Waarom:** Zo zie je hoe goed je bent!

Hoe weet de computer dat je over een cactus bent gesprongen? Simpel: dan rolt de cactus **van het scherm af**. Daar wordt hij **vernietigd** (opgeruimd).

## Als een cactus verdwijnt

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:op vernietigen van sprite van type Player||`` naar een **lege plek**. Klik op **Player** en kies **Projectile**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
game.setGameOverMessage(false, "Helaas!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, -80, 0)
    projectile.y = 112
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
sprites.onDestroyed(SpriteKind.Projectile, function (sprite) {
})
```

Dit blok wacht tot er een projectiel **weg** is. Dus: tot een cactus van het scherm is gerold.

## Een punt erbij

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` **in** het blok ``||sprites:op vernietigen van sprite||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
game.setGameOverMessage(false, "Helaas!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, -80, 0)
    projectile.y = 112
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
sprites.onDestroyed(SpriteKind.Projectile, function (sprite) {
    info.changeScoreBy(1)
})
```

Je score staat rechtsboven. 🏆

## Probeer het

Spring over een paar cactussen. Krijg je een **punt** als een cactus links van het scherm verdwijnt?

## 🧩 Nu: steeds sneller @showdialog

**Wat:** Elke 5 seconden rollen de cactussen een beetje **sneller**.

**Waarom:** Zo wordt het spel steeds spannender. Hoe lang hou jij het vol?

## 💡 Een doosje voor de snelheid @showdialog

Een **variabele** is een doosje met een **naam** erop. 📦 Er zit een getal in, en dat getal kan **veranderen**.

Je maakt een doosje **snelheid**. Daar zit eerst **-80** in. Elke cactus kijkt in het doosje hoe snel hij moet gaan.

## Een doosje: snelheid

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Typ **snelheid** en klik op **Ok**. Sleep ``||variables:stel snelheid in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Typ **-80**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
game.setGameOverMessage(false, "Helaas!")
let snelheid = -80
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, -80, 0)
    projectile.y = 112
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
sprites.onDestroyed(SpriteKind.Projectile, function (sprite) {
    info.changeScoreBy(1)
})
```

## De cactus kijkt in het doosje

Sleep het blokje ``||variables:snelheid||`` uit ``||variables:Variabelen||`` op de **-80** bij **vx** in het projectiel-blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
game.setGameOverMessage(false, "Helaas!")
let snelheid = -80
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, snelheid, 0)
    projectile.y = 112
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
sprites.onDestroyed(SpriteKind.Projectile, function (sprite) {
    info.changeScoreBy(1)
})
```

Nu rolt elke cactus zo snel als in het doosje staat.

## Elke 5 seconden

Sleep nog een ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **5000**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
game.setGameOverMessage(false, "Helaas!")
let snelheid = -80
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, snelheid, 0)
    projectile.y = 112
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
sprites.onDestroyed(SpriteKind.Projectile, function (sprite) {
    info.changeScoreBy(1)
})
game.onUpdateInterval(5000, function () {
})
```

**5000 ms** is **5 seconden**.

## Sneller!

Sleep ``||variables:verander snelheid met 1||`` **in** het nieuwe blok. Typ **-10**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(13)
let mySprite = sprites.create(img`
    . . . . . . . . . f f f f f f .
    . . . . . . . . f 4 4 4 4 4 4 f
    . . . . . . . . f 4 1 f 4 4 4 4
    . . . . . . . . f 4 f f 4 4 4 4
    . . . . . . . . f 4 4 4 4 4 4 4
    . . . . . . . . f 4 4 4 f f f .
    f . . . . . . . f 4 4 4 4 f . .
    4 f . . . . . f 4 4 4 4 4 f . .
    4 4 f . . . f 4 5 5 5 4 4 4 f .
    4 4 4 f f f 4 5 5 5 5 4 f 4 f .
    . 4 4 4 4 4 4 5 5 5 5 4 4 4 . .
    . . 4 4 4 4 4 5 5 5 5 f 4 . . .
    . . . f 4 4 4 4 4 4 4 f . . . .
    . . . . f 4 4 f f 4 4 f . . . .
    . . . . f 4 f . . f 4 f . . . .
    . . . . f f . . . f f . . . . .
    `, SpriteKind.Player)
mySprite.setPosition(30, 100)
mySprite.ay = 500
mySprite.setStayInScreen(true)
game.setGameOverMessage(false, "Helaas!")
let snelheid = -80
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (mySprite.y > 100) {
        mySprite.vy = -200
    }
})
game.onUpdateInterval(1500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . 6 7 7 6 . . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . 6 . 6 7 7 7 7 6 . 6 .
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 6 6 7 7 7 7 6 6 7 6
        6 7 7 7 7 7 7 7 7 7 7 6
        . 6 7 7 7 7 7 7 7 7 6 .
        . . 6 6 6 7 7 7 6 6 . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 6 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        . . . 6 7 7 7 7 6 . . .
        `, snelheid, 0)
    projectile.y = 112
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
sprites.onDestroyed(SpriteKind.Projectile, function (sprite) {
    info.changeScoreBy(1)
})
game.onUpdateInterval(5000, function () {
    snelheid += -10
})
```

Elke 5 seconden komt er **-10** bij. Dus **-80**, dan **-90**, dan **-100**... Steeds sneller naar links! 💨

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. 🦖🌵

Hoeveel cactussen spring jij over? Speel nog een keer: verbreek je je **eigen record**?

## Klaar! @showdialog

Hop! Je hebt een **renspel** gemaakt, met **zwaartekracht**, **springen** en een spel dat steeds **sneller** gaat. 🌟

🔑 **Geheime code: CACTUSSPRONG**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak een **hogere sprong**: zet **-200** op **-250**.
2. Laat een **vogel** door de lucht vliegen, waar je **onderdoor** moet. Gebruik nog een ``||game:bij spel update||`` en zet de **y** op **80**.
3. Laat de cactussen ook **vaker** komen. Kun je de **1500** kleiner maken zonder dat het te moeilijk wordt?
