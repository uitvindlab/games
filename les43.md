# Les 43: Torenverdediging

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Torenverdediging**. 🏰

Over een **zandweg** kruipen steeds **slijmpjes** van links naar rechts. Komen ze aan het eind van de weg? Dan ben je een **leven** kwijt!

Bouw **torens** naast de weg. De torens **schieten** vanzelf op de slijmpjes. Elk slijmpje dat je raakt, levert een **munt** op. Met munten bouw je nieuwe torens!

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: het speelveld @showdialog

**Wat:** Je zet een **tegelkaart** neer: een grasveld met een **zandweg** dwars erdoor.

**Waarom:** Over die weg kruipen straks de slijmpjes.

Een **tegelkaart** is een speelveld van **vierkante tegels**, net als een vloer met tegels. 🟩

## Een grasveld met een weg

Klik op ``||scene:Scène||``. Sleep ``||scene:zet tegelkaart op||`` **in** ``||loops:bij opstarten||``. Klik op het **grijze vakje**, klik bovenaan op **Mijn materialen** en kies **veld**. Klik op **Klaar**.

```blocks
tiles.setCurrentTilemap(tilemap`veld`)
```

Zie je het gras en de weg op de spelcomputer? 🛤️

## 🧩 Nu: een bouwvakje @showdialog

**Wat:** Je maakt een **vizier**: een vakje dat je met de pijltjes over het veld schuift.

**Waarom:** Waar het vizier staat, bouw je straks een toren.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onder** het tegelkaart-blok.

```blocks
tiles.setCurrentTilemap(tilemap`veld`)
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

## Teken een vizier

Klik op het **grijze vakje** in het blok. Teken een **vierkant randje** met een stip in het midden, en klik op **Klaar**. 🎯

```blocks
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
```

**Tip:** laat het midden **leeg**. Dan zie je goed waar je gaat bouwen.

## Bewegen met de pijltjes

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
```

**Probeer het:** schuift je vizier over het veld als je op de pijltjes drukt?

## 🧩 Nu: een toren bouwen @showdialog

**Wat:** Druk je op **A**, dan komt er een **toren** op de plek van je vizier.

**Waarom:** Torens houden de slijmpjes tegen!

## Als je op A drukt

Sleep ``||controller:op A knop ingedrukt||`` uit ``||controller:Controller||`` naar een **lege plek** in het werkveld.

```blocks
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## Een toren

Sleep ``||variables:stel mySprite in op maak soort sprite||`` uit ``||sprites:Sprites||`` **in** het A-blok. Klik op het pijltje bij **mySprite** en kies **Nieuwe variabele...** Typ **toren** en klik op **Ok**.

```blocks
let toren: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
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

**Let op:** kies echt een nieuwe naam! Anders wordt je **vizier** een toren. 😉

## Teken een toren

Klik op het **grijze vakje** in het toren-blok. Teken een **stenen toren** van boven gezien, en klik op **Klaar**. 🏰

```blocks
let toren: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Player)
})
```

## 💡 Een nieuwe soort @showdialog

Elke sprite heeft een **soort**. Zo weet de computer wat iets is. 🏷️

Er zijn al soorten: **Player** (speler), **Projectile** (projectiel), **Food** (eten) en **Enemy** (vijand). Maar een **toren**? Die soort bestaat nog niet. Die maak je zelf!

## Soort: Toren

Klik in het toren-blok op **Player**. Kies **Voeg een nieuwe kind toe...** Typ **Toren** en klik op **Ok**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
})
```

**kind** is Engels voor **soort**. Nu kent je spel een nieuwe soort: **Toren**!

## Op de plek van het vizier

Sleep ``||sprites:verplaats mySprite naar x y||`` **onder** het toren-blok, in het A-blok. Kies **toren**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(0, 0)
})
```

## Waar is het vizier?

Sleep ``||sprites:mySprite x||`` uit ``||sprites:Sprites||`` op de **x**. Sleep er nog een op de **y**, en klik daar op **x** om **y** te kiezen.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
```

Nu komt de toren precies waar je **vizier** staat.

**Probeer het:** schuif je vizier naast de weg. Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Staat er een toren?

## 🧩 Nu: slijmpjes @showdialog

**Wat:** Elke 2 seconden kruipt er een **slijmpje** van links over de weg.

**Waarom:** Die moeten je torens tegenhouden!

## 💡 Wat is een projectiel? @showdialog

Een **projectiel** is een sprite die **vanzelf beweegt**. Is hij van het scherm af? Dan ruimt de computer hem **vanzelf** op.

Een slijmpje dat over de weg kruipt is dus een projectiel. De kogels van je torens straks ook!

## Elke 2 seconden

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **2000**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
})
```

## Een slijmpje

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het blok ``||game:bij spel update||``.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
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

## Teken een slijmpje

Klik op het **grijze vakje**. Teken een **paars slijmpje** met oogjes, en klik op **Klaar**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 50, 50)
})
```

## Kruip naar rechts

Typ bij **vx** **30** en bij **vy** een **0**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
})
```

**vx 30**: rustig naar **rechts**. Zonder min, dus het slijmpje start **links**.

## Over de weg

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het projectiel-blok. Kies **projectile**. Klik op **x** en kies **y**. Typ **56**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
})
```

**y 56** is precies de hoogte van de **weg**.

## Een vijand

Sleep ``||sprites:stel mySprite in op soort Player||`` **onderaan** in het blok. Kies **projectile** en kies **Enemy**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
```

**Enemy** betekent **vijand**. Zo weten je torens straks waarop ze moeten schieten.

## 🧩 Nu: schieten! @showdialog

**Wat:** Elke seconde schiet **elke toren** twee kogels: één naar **boven** en één naar **beneden**.

**Waarom:** Zo raakt een toren naast de weg de slijmpjes die voorbij kruipen.

## 💡 Voor elke toren @showdialog

Je weet niet hoeveel torens er zijn. Misschien 1, misschien 10!

Het blok ``||loops:voor element waarde van lijst||`` doet iets **voor elke** sprite in een lijst. 📋 Eerst voor de eerste toren, dan voor de tweede, enzovoort. Het doosje **waarde** is steeds de toren die aan de beurt is.

## Elke seconde

Sleep nog een ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **1000**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
})
```

## Voor elke toren

Klik op ``||loops:Lussen||``. Sleep ``||loops:voor element waarde van lijst||`` **in** het nieuwe blok. Sleep ``||sprites:lijst van sprites van type Player||`` uit ``||sprites:Sprites||`` op **lijst**, en kies **Toren**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        
    }
})
```

## Een kogel

Sleep ``||variables:stel projectile in op projectiel van mySprite met vx vy||`` **in** de lus. Sleep het blokje **waarde** uit de lus op **mySprite**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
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
        `, waarde, 50, 50)
    }
})
```

**van waarde** betekent: de kogel start bij de toren die aan de beurt is.

## Teken een kogel

Klik op het **grijze vakje** en teken een klein **geel bolletje**. Klik op **Klaar**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 50, 50)
    }
})
```

## Naar boven

Typ bij **vx** een **0** en bij **vy** **-100**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
    }
})
```

**Een min bij vy** betekent: naar **boven**.

## En naar beneden

Dupliceer het kogel-blok en zet de kopie eronder, in de lus. Typ bij **vy** **100**, zonder min.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
```

**Probeer het:** bouw een paar torens naast de weg. Schieten ze? Raken ze de slijmpjes? Er gebeurt nog niks...

## Raak!

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **eerste** pijltje **Projectile** en bij het **tweede** **Enemy**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

**Wat staat er nu?** _Als een kogel een vijand raakt._

## Allebei weg

Sleep twee keer ``||sprites:vernietig mySprite||`` in het overlap-blok. Sleep **sprite** op de eerste (de **kogel**) en **otherSprite** op de tweede (het **slijmpje**).

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
})
```

**Probeer het:** verdwijnen de slijmpjes als je torens ze raken? 💥

## 🧩 Nu: munten @showdialog

**Wat:** Je score wordt je **geld**. Een toren kost **1 munt**. Elk slijmpje dat je raakt, levert **1 munt** op. 🪙

**Waarom:** Nu kun je overal torens neerzetten. Te makkelijk! Met geld moet je slim kiezen waar je bouwt.

## Begin met 3 munten

Sleep ``||info:zet score op 0||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``. Typ **3**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
    toren.setPosition(mySprite.x, mySprite.y)
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
})
```

Je score staat rechtsboven. Je begint met **3** munten.

## Heb je genoeg geld?

Sleep ``||logic:als waar dan||`` uit ``||logic:Logisch||`` in het A-blok. Zet het toren-blok en het verplaats-blok **in** ``||logic:als dan||``.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (true) {
        toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
        toren.setPosition(mySprite.x, mySprite.y)
    }
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
})
```

## Meer dan 0 munten

Zet op **waar** een ``||logic:0 < 0||``. Sleep ``||info:score||`` uit ``||info:Info||`` op de eerste 0. Klik op **<** en kies **>**. Laat rechts de **0** staan.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (info.score() > 0) {
        toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
        toren.setPosition(mySprite.x, mySprite.y)
    }
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
})
```

**Wat staat er nu?** _Als je score groter is dan 0._ Dus: als je nog geld hebt.

## Betalen

Sleep ``||info:verander score met 1||`` **onderaan** in ``||logic:als dan||``. Typ **-1**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (info.score() > 0) {
        toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
        toren.setPosition(mySprite.x, mySprite.y)
        info.changeScoreBy(-1)
    }
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
})
```

Elke toren kost **1 munt**.

## Verdienen

Sleep nog een ``||info:verander score met 1||`` **onderaan** in het overlap-blok van de kogels en de slijmpjes.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (info.score() > 0) {
        toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
        toren.setPosition(mySprite.x, mySprite.y)
        info.changeScoreBy(-1)
    }
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
```

Elk geraakt slijmpje is **1 munt** waard. 🪙

## 🧩 Nu: levens @showdialog

**Wat:** Je hebt **3 levens**. Haalt een slijmpje het eind van de weg? Dan gaat er een leven af.

**Waarom:** Zo moet je de slijmpjes echt **tegenhouden**!

Hoe weet de computer dat? Een slijmpje dat rechts van het scherm kruipt, wordt **vernietigd** (opgeruimd). Is het rechts verdwenen, dan heeft het het eind gehaald.

## Drie levens

Sleep ``||info:zet leven op 3||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (info.score() > 0) {
        toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
        toren.setPosition(mySprite.x, mySprite.y)
        info.changeScoreBy(-1)
    }
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
```

## Als een slijmpje verdwijnt

Sleep ``||sprites:op vernietigen van sprite van type Player||`` uit ``||sprites:Sprites||`` naar een **lege plek**. Kies **Enemy**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (info.score() > 0) {
        toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
        toren.setPosition(mySprite.x, mySprite.y)
        info.changeScoreBy(-1)
    }
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
sprites.onDestroyed(SpriteKind.Enemy, function (sprite) {
})
```

## Aan het eind?

Sleep ``||logic:als waar dan||`` **in** het nieuwe blok. Zet op **waar** een ``||logic:0 < 0||`` en kies **>**. Sleep ``||sprites:mySprite x||`` op de eerste 0 en kies **sprite**. Typ rechts **150**.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (info.score() > 0) {
        toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
        toren.setPosition(mySprite.x, mySprite.y)
        info.changeScoreBy(-1)
    }
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
sprites.onDestroyed(SpriteKind.Enemy, function (sprite) {
    if (sprite.x > 150) {
        
    }
})
```

**x 150** is helemaal **rechts**. Een geraakt slijmpje verdwijnt eerder, op de weg.

## Een leven eraf

Sleep ``||info:verander leven met -1||`` **in** het blok ``||logic:als dan||``.

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (info.score() > 0) {
        toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
        toren.setPosition(mySprite.x, mySprite.y)
        info.changeScoreBy(-1)
    }
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
sprites.onDestroyed(SpriteKind.Enemy, function (sprite) {
    if (sprite.x > 150) {
        info.changeLifeBy(-1)
    }
})
```

Zijn je levens op? Dan is het spel afgelopen. 💔

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
let toren: Sprite = null
namespace SpriteKind {
    export const Toren = SpriteKind.create()
}
let projectile: Sprite = null
tiles.setCurrentTilemap(tilemap`veld`)
let mySprite = sprites.create(img`
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . 2 2 . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 . . . . . . . . . . . . . . 2
    2 2 2 2 2 . . . . . . 2 2 2 2 2
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
info.setScore(3)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (info.score() > 0) {
        toren = sprites.create(img`
        . b b . . b b . . b b .
        . b b . . b b . . b b .
        . b b b b b b b b b b .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . . b b b f f b b b . .
        . . b b b f f b b b . .
        . . b b b b b b b b . .
        . . b c b b b b c b . .
        . . b b b b b b b b . .
        . c c c c c c c c c c .
        `, SpriteKind.Toren)
        toren.setPosition(mySprite.x, mySprite.y)
        info.changeScoreBy(-1)
    }
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . . a a a a . . . .
        . . a a a a a a a a . .
        . a a a a a a a a a a .
        . a a 1 f a a 1 f a a .
        a a a 1 f a a 1 f a a a
        a a a a a a a a a a a a
        a a a a a 2 2 a a a a a
        a a a a a a a a a a a a
        . a a a a a a a a a a .
        . a . a a . . a a . a .
        `, 30, 0)
    projectile.y = 56
    projectile.setKind(SpriteKind.Enemy)
})
game.onUpdateInterval(1000, function () {
    for (let waarde of sprites.allOfKind(SpriteKind.Toren)) {
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, -100)
        projectile = sprites.createProjectileFromSprite(img`
        . 5 5 .
        5 4 4 5
        5 4 4 5
        . 5 5 .
        `, waarde, 0, 100)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(sprite)
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
sprites.onDestroyed(SpriteKind.Enemy, function (sprite) {
    if (sprite.x > 150) {
        info.changeLifeBy(-1)
    }
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Schuif je vizier **naast** de weg. Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. 🏰

Hoeveel slijmpjes hou jij tegen? Waar zet je je torens het best?

## Klaar! @showdialog

Verdedigd! Je hebt een **eigen soort** gemaakt, een lus **voor elke toren**, en geld om mee te bouwen. 🌟

🔑 **Geheime code: WACHTTOREN**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat de slijmpjes steeds **sneller** komen. Gebruik een variabele, net als bij de snelheid in andere spellen.
2. Laat je torens ook naar **links** en **rechts** schieten.
3. Maak een **dure supertoren** die 3 munten kost, met knop **B**.

```jres
{
    "transparency16": {
        "data": "hwQQABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
        "mimeType": "image/x-mkcd-f4",
        "tilemapTile": true
    },
    "veld": {
        "id": "veld",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAwYTAwMDgwMDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAyMDIwMjAyMDIwMjAyMDIwMjAyMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMA==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.castle.tileGrass1",
            "sprites.castle.tilePath5"
        ],
        "displayName": "veld"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
