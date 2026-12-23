# Les 13: Vallende dingen vangen

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Vallende dingen vangen**. 🍎

Uit de lucht vallen **appels**. Vang ze met je **mand**! Elke appel is een punt.

Maar pas op: soms valt er een **bom**. Vang je die, dan ben je een **leven** kwijt. 💣

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een mand @showdialog

**Wat:** Je maakt een mand die onderaan het scherm heen en weer schuift.

**Waarom:** Met de mand vang je straks de appels.

## Een blauwe lucht

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Klik op het **kleurenrondje** en kies **lichtblauw**.

```blocks
scene.setBackgroundColor(9)
```

## 💡 Wat is een sprite? @showdialog

In een spel heet een plaatje dat kan bewegen een **sprite** (zeg: sprajt). 👾

Je mand is een sprite. Elke appel en elke bom straks ook.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onder** het achtergrond-blok.

```blocks
scene.setBackgroundColor(9)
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

## Teken een mand

Klik op het **grijze vakje** in het blok. Teken een brede mand, en klik op **Klaar**. 🧺

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
```

**Tip:** maak de mand **breed** en niet zo hoog. Dan vang je makkelijker.

## Lopen met de pijltjes

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
```

Nu luistert je mand naar de **pijltjes**. Ook naar omhoog en omlaag... Dat willen we niet.

## Alleen opzij

Klik op het **plusje** in het blok ``||controller:verplaats mySprite met knoppen||``. Laat **vx** op **100** staan, en typ bij **vy** een **0**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
```

**vx** is de snelheid **opzij**. **vy** is de snelheid **omhoog en omlaag**. Met **vy 0** kan je mand alleen nog **links en rechts**. ↔️

## Naar de grond

Sleep ``||sprites:verplaats mySprite naar x y||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Typ **80** bij x en **110** bij y.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
```

**Waarom?** **x 80** is het midden. **y 110** is bijna helemaal **onderaan**. Het scherm is 120 hoog.

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
```

## Probeer het

Druk op de **pijltjes** naar links en rechts. Schuift je mand heen en weer? En kan hij **niet** meer omhoog? 🧺

## 🧩 Nu: appels @showdialog

**Wat:** Elke seconde valt er een **appel** uit de lucht.

**Waarom:** Zonder appels valt er niks te vangen!

## 💡 Steeds opnieuw @showdialog

Een klok tikt **steeds opnieuw**: tik, tik, tik. ⏰

Het blok ``||game:bij spel update elke 500 ms||`` werkt net zo. Wat erin staat, gebeurt steeds opnieuw.

**ms** betekent milliseconde. **1000 ms** is precies **1 seconde**.

## Elke seconde

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Klik op **500** en kies **1 seconde**, of typ **1000**.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
})
```

## 💡 Wat is een projectiel? @showdialog

Een **projectiel** is een sprite die **vanzelf vliegt**. 🛩️

Net als een papieren vliegtuigje: je gooit het één keer, en het vliegt zelf verder. Is het van het scherm af? Dan ruimt de computer het **vanzelf** op.

Een vallende appel is dus een projectiel!

## Een appel

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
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

**projectile** is het Engelse woord voor projectiel. Dat doosje heeft steeds de **nieuwste** appel.

## Teken een appel

Klik op het **grijze vakje** in het projectiel-blok. Teken een rode appel, en klik op **Klaar**. 🍎

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 50, 50)
})
```

## Naar beneden

Typ bij **vx** een **0** en bij **vy** **50**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
})
```

**vx 0** betekent: niet opzij. **vy 50** betekent: **naar beneden**. De appel start bovenaan en valt omlaag.

## Uit de hele lucht

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het projectiel-blok en kies **projectile**. Zet op de **0** een ``||math:kies willekeurig 0 tot 10||`` uit ``||math:Rekenen||``. Typ **10** en **150**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
```

**x** is hoe ver naar **rechts**. De computer kiest elke keer een **andere plek**, als een dobbelsteen. 🎲

## Probeer het

Vallen er appels uit de lucht, elke keer ergens anders? Schuif met je mand eronder. Er gebeurt nog niks...

## 🧩 Nu: vangen @showdialog

**Wat:** Raakt een appel je mand, dan is hij weg en krijg je een punt.

**Waarom:** Daar draait het spel om!

Als twee sprites elkaar raken, heet dat **overlappen**. Je mand is soort **Player** (speler). Een appel is soort **Projectile** (projectiel).

## Als je een appel vangt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Projectile**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

**Wat staat er nu?** _Als een speler een projectiel raakt._ Dus: als je mand een appel vangt!

## De appel is gevangen

Sleep ``||sprites:vernietig mySprite||`` **in** het overlap-blok. Sleep dan het blokje **otherSprite** uit de bovenkant van het overlap-blok op **mySprite**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

**otherSprite** is de **andere** sprite: de appel die je vangt. Die moet weg, anders blijft hij punten geven.

## Een punt erbij

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` **onder** het vernietig-blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
```

## Probeer het

Vang een paar appels. Verdwijnen ze in je mand? Krijg je **punten**? 🍎🍎

## 🧩 Nu: bommen! @showdialog

**Wat:** Om de 2 seconden valt er een **bom**. Die moet je **ontwijken**.

**Waarom:** Alleen appels vangen is makkelijk. Met bommen moet je opletten!

## Een kopie

Klik met de **rechter muisknop** op het blok ``||game:bij spel update elke 1000 ms||``. Kies **Dupliceren**. Zet de kopie op een **lege plek**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
```

Nu heb je twee blokken die elke seconde een appel laten vallen. De kopie maken we nu een **bom**.

## Om de 2 seconden

Typ in de **kopie** bij **ms** het getal **2000**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
```

**2000 ms** is **2 seconden**. Bommen komen minder vaak dan appels.

## Teken een bom

Klik in de kopie op het plaatje van de **appel**. Maak er een zwarte **bom** van, en klik op **Klaar**. 💣

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . . . . 5 . .
        . . . . . . 4 . . .
        . . . . . e . . . .
        . . . f f f f . . .
        . . f f f f f f . .
        . f f 1 f f f f f .
        . f 1 f f f f f f .
        . f f f f f f f f .
        . . f f f f f f . .
        . . . f f f f . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
```

## Een snelle bom

Typ in de kopie bij **vy** het getal **70**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . . . . 5 . .
        . . . . . . 4 . . .
        . . . . . e . . . .
        . . . f f f f . . .
        . . f f f f f f . .
        . f f 1 f f f f f .
        . f 1 f f f f f f .
        . f f f f f f f f .
        . . f f f f f f . .
        . . . f f f f . . .
        `, 0, 70)
    projectile.x = randint(10, 150)
})
```

Een bom is zwaar, dus hij valt **sneller** dan een appel.

## 💡 Een andere soort @showdialog

Elke sprite heeft een **soort**. Zo weet de computer wat iets is. 🏷️

Een bom is nu nog soort **Projectile**, net als een appel. Dan zou je er een **punt** voor krijgen!

Daarom maak je de bom soort **Enemy**. Dat betekent **vijand**.

## De bom is een vijand

Sleep ``||sprites:stel mySprite in op soort Player||`` uit ``||sprites:Sprites||`` **onderaan** in de kopie. Kies **projectile** en kies **Enemy**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . . . . 5 . .
        . . . . . . 4 . . .
        . . . . . e . . . .
        . . . f f f f . . .
        . . f f f f f f . .
        . f f 1 f f f f f .
        . f 1 f f f f f f .
        . f f f f f f f f .
        . . f f f f f f . .
        . . . f f f f . . .
        `, 0, 70)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Enemy)
})
```

Nu weet de computer: dit is geen appel, maar een **vijand**!

## Als je een bom vangt

Sleep nog een ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . . . . 5 . .
        . . . . . . 4 . . .
        . . . . . e . . . .
        . . . f f f f . . .
        . . f f f f f f . .
        . f f 1 f f f f f .
        . f 1 f f f f f f .
        . f f f f f f f f .
        . . f f f f f f . .
        . . . f f f f . . .
        `, 0, 70)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Weg met de bom

Sleep ``||sprites:vernietig mySprite||`` in het nieuwe overlap-blok. Sleep **otherSprite** op **mySprite**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . . . . 5 . .
        . . . . . . 4 . . .
        . . . . . e . . . .
        . . . f f f f . . .
        . . f f f f f f . .
        . f f 1 f f f f f .
        . f 1 f f f f f f .
        . f f f f f f f f .
        . . f f f f f f . .
        . . . f f f f . . .
        `, 0, 70)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Au, een leven eraf

Klik op ``||info:Info||``. Sleep ``||info:verander leven met -1||`` **onder** het vernietig-blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . . . . 5 . .
        . . . . . . 4 . . .
        . . . . . e . . . .
        . . . f f f f . . .
        . . f f f f f f . .
        . f f 1 f f f f f .
        . f 1 f f f f f f .
        . f f f f f f f f .
        . . f f f f f f . .
        . . . f f f f . . .
        `, 0, 70)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

**Min 1** betekent: er gaat er **één af**. 💔

## Drie levens

Sleep ``||info:zet leven op 3||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
info.setLife(3)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . . . . 5 . .
        . . . . . . 4 . . .
        . . . . . e . . . .
        . . . f f f f . . .
        . . f f f f f f . .
        . f f 1 f f f f f .
        . f 1 f f f f f f .
        . f f f f f f f f .
        . . f f f f f f . .
        . . . f f f f . . .
        `, 0, 70)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

Je begint met **3 levens**. Je ziet ze als hartjes linksboven. ❤️❤️❤️

Zijn ze **allemaal** op? Dan stopt het spel vanzelf en zie je je score.

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . e e e e e e e e e e e e e e .
    e 4 4 e 4 4 e 4 4 e 4 4 e 4 4 e
    e e e e e e e e e e e e e e e e
    . e 4 4 e 4 4 e 4 4 e 4 4 e 4 .
    . e e e e e e e e e e e e e e .
    . . e 4 4 e 4 4 e 4 4 e 4 4 . .
    . . e e e e e e e e e e e e . .
    . . . e e e e e e e e e e . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 110)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . e 7 7 . . .
        . . . . e . . . . .
        . 2 2 2 e 2 2 2 . .
        2 2 2 2 2 2 2 2 2 .
        2 1 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 . .
        . . 2 2 . 2 2 . . .
        `, 0, 50)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . . . . 5 . .
        . . . . . . 4 . . .
        . . . . . e . . . .
        . . . f f f f . . .
        . . f f f f f f . .
        . f f 1 f f f f f .
        . f 1 f f f f f f .
        . f f f f f f f f .
        . . f f f f f f . .
        . . . f f f f . . .
        `, 0, 70)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Enemy)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Vang de appels met de pijltjes, en ontwijk de bommen! 🍎💣

Hoeveel appels vang jij voordat je levens op zijn?

## Klaar! @showdialog

Gevangen! Je weet nu hoe je dingen laat **vallen**, en hoe je een sprite een andere **soort** geeft. 🌟

🔑 **Geheime code: APPELTAART**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak de mand **sneller**: zet **vx** op **150**.
2. Laat het scherm **trillen** als je een bom vangt. Zoek het blok ``||scene:cameratrilling||``.
3. Maak een **gouden appel** die soms valt en **5 punten** geeft. Gebruik de soort **Food**.
