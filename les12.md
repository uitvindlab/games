# Les 12: Ballonnen knallen

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Ballonnen knallen**. 🎈

Je bent een **cactus** met scherpe prikkels. Van onder het scherm zweven steeds nieuwe **ballonnen** omhoog. Raak je er een? **Knal!** Dan krijg je een punt.

Hoeveel ballonnen knal jij in **30 seconden**?

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een lucht en een cactus @showdialog

**Wat:** Je maakt een blauwe lucht en een cactus die je met de pijltjes bestuurt.

**Waarom:** De cactus is jouw held. Met zijn prikkels knalt hij de ballonnen!

## Een blauwe lucht

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Klik op het **kleurenrondje** en kies **lichtblauw**.

```blocks
scene.setBackgroundColor(9)
```

Nu is je scherm een blauwe lucht. ☁️

## 💡 Wat is een sprite? @showdialog

In een spel heet een plaatje dat kan bewegen een **sprite** (zeg: sprajt). 👾

Je cactus is een sprite. Elke ballon straks ook.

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

## Teken een cactus

Klik op het **grijze vakje** in het blok. Teken een groene cactus met prikkels, en klik op **Klaar**. 🌵

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
```

**Tip:** wil je liever een egel of een vis met stekels? Dat mag ook!

## Lopen met de pijltjes

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
```

**Wat doet dit blokje?** Nu luistert je cactus naar de **pijltjes**.

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
```

Nu kan je cactus niet meer van het scherm af lopen. 🧱

## Probeer het

Druk op de **pijltjes** van je toetsenbord, of klik op het **kruis** van de spelcomputer. Loopt je cactus rond?

## 🧩 Nu: ballonnen @showdialog

**Wat:** Er komt steeds een **nieuwe ballon** onder uit het scherm.

**Waarom:** Zonder ballonnen valt er niks te knallen!

## 💡 Steeds opnieuw @showdialog

Een klok tikt **steeds opnieuw**: tik, tik, tik. ⏰

Het blok ``||game:bij spel update elke 500 ms||`` werkt net zo. Wat erin staat, gebeurt steeds opnieuw.

**ms** betekent milliseconde. **500 ms** is een **halve seconde**. Dus: twee keer per seconde!

## Twee keer per seconde

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek** in het werkveld.

```blocks
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
})
```

**Let op:** dit blok zet je **niet** in bij opstarten. Het staat los.

## 💡 Wat is een projectiel? @showdialog

Een **projectiel** is een sprite die **vanzelf vliegt**. 🛩️

Net als een papieren vliegtuigje: je gooit het één keer, en dan vliegt het zelf verder. Vliegt het van het scherm af? Dan ruimt de computer het **vanzelf** op.

Een ballon die omhoog zweeft, is dus een projectiel!

## Een nieuwe ballon

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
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

**projectile** is het Engelse woord voor projectiel. Dat doosje heeft steeds de **nieuwste** ballon.

## Teken een ballon

Klik op het **grijze vakje** in het projectiel-blok. Teken een ballon met een touwtje, en klik op **Klaar**. 🎈

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 50, 50)
})
```

**Tip:** maak de ballon niet te groot. Dan past hij makkelijk op het scherm.

## 💡 Hoe vliegt hij? @showdialog

**vx** is de snelheid **opzij**. **vy** is de snelheid **omhoog of omlaag**.

Een getal **met een min** ervoor bij **vy**, zoals **-40**, betekent: **omhoog**. Precies wat een ballon doet! 🎈

Bij **vx** zet je **0**. Dan gaat de ballon recht omhoog, niet opzij.

## Recht omhoog

Typ in het projectiel-blok bij **vx** een **0** en bij **vy** **-40**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
})
```

De ballon start nu **onderaan** het scherm en zweeft rustig omhoog.

## Probeer het

Kijk naar de spelcomputer. Zweven de ballonnen omhoog? 🎈🎈

Ze komen wel allemaal uit **het midden**. Dat maken we nu leuker.

## Waar komt de ballon?

Sleep ``||sprites:stel mySprite x in op 0||`` uit ``||sprites:Sprites||`` **onder** het projectiel-blok. Klik op het pijltje bij **mySprite** en kies **projectile**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = 0
})
```

**x** is hoe ver naar **rechts** iets staat. Links is **0**, rechts is **160**.

## Een verrassingsplek

Klik op ``||math:Rekenen||``. Sleep ``||math:kies willekeurig 0 tot 10||`` op de **0**. Typ **10** en **150**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
```

**Wat doet dit blokje?** De computer kiest **zelf** een getal, net als een dobbelsteen. Zo komt elke ballon op een andere plek. 🎲

## Probeer het

Komen de ballonnen nu **overal** vandaan? Loop er eens tegenaan met je cactus. Er gebeurt nog niks...

## 🧩 Nu: knal! @showdialog

**Wat:** Raakt je cactus een ballon, dan knalt hij en krijg je een punt.

**Waarom:** Daar draait het spel om!

## 💡 Wat is overlappen? @showdialog

Als twee sprites **over elkaar heen** schuiven, heet dat **overlappen**. 💥

Net als bij tikkertje: als je iemand **raakt**, gebeurt er iets.

Elke sprite heeft ook een **soort**. Jouw cactus is soort **Player** (speler). Een ballon is soort **Projectile** (projectiel).

## Als ze elkaar raken

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` uit ``||sprites:Sprites||`` naar een **lege plek**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Player, function (sprite, otherSprite) {
})
```

Dit blok wacht tot er twee sprites **botsen**.

## Cactus raakt ballon

Klik in dat blok op het **tweede** pijltje bij **Player** en kies **Projectile**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

**Wat staat er nu?** _Als een speler een projectiel raakt._ Dus: als je cactus een ballon raakt!

## Weg met die ballon

Sleep ``||sprites:vernietig mySprite||`` uit ``||sprites:Sprites||`` **in** het overlap-blok. Sleep dan het blokje **otherSprite** uit de bovenkant van het overlap-blok op **mySprite**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

**Waarom otherSprite?** In het overlap-blok is **sprite** je cactus, en **otherSprite** de **andere**: de ballon die je raakt.

## Knal!

Klik op het **plusje** in het vernietig-blok. Kies het effect **uiteenvallen** en zet de tijd op **200**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 200)
})
```

Nu valt de ballon in stukjes uit elkaar. 💥

## Een punt erbij

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` **onder** het vernietig-blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
```

Bij elke knal komt er **1 punt** bij. Je ziet je score rechtsboven. 🏆

## Probeer het

Loop met je cactus naar een ballon. Knalt hij? Krijg je een **punt**? 🎈💥

## 🧩 Nu: 30 seconden @showdialog

**Wat:** Het spel duurt **30 seconden**. Daarna zie je je score.

**Waarom:** Zo wordt het spannend. Hoeveel knal je er voordat de tijd op is?

## Start de klok

Sleep ``||info:start aftellen 10 (s)||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``. Typ **30**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
info.startCountdown(30)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
```

Bovenaan komt een **klok** die terugtelt van **30** naar **0**. ⏱️

## Als de tijd op is

Sleep ``||info:op einde van het aftellen||`` uit ``||info:Info||`` naar een **lege plek**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
info.startCountdown(30)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
})
```

## Game over

Klik op ``||game:Spel||``. Sleep ``||game:game over WIN||`` **in** het blok ``||info:op einde van het aftellen||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
info.startCountdown(30)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

Als de tijd op is, zie je je score. 🏅

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Gewonnen!**

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let mySprite = sprites.create(img`
    . . . . . . 6 6 6 6 . . . . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . 6 6 6 . 6 f 7 7 f 6 . 6 6 6 .
    6 7 7 6 . 6 7 7 7 7 6 . 6 7 7 6
    6 7 7 6 . 6 7 2 2 7 6 . 6 7 7 6
    6 7 7 6 6 7 7 7 7 7 7 6 6 7 7 6
    . 6 7 7 7 7 7 7 7 7 7 7 7 7 6 .
    . . 6 6 6 6 7 7 7 7 6 6 6 6 . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 1 . 6 7 7 7 7 6 . 1 . . .
    . . . . . 6 7 7 7 7 6 . . . . .
    . . . 4 4 4 4 4 4 4 4 4 4 . . .
    . . . . 4 4 4 4 4 4 4 4 . . . .
    . . . . 4 e e e e e e 4 . . . .
    . . . . . 4 4 4 4 4 4 . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
mySprite.setStayInScreen(true)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . 2 2 2 2 . . .
        . . 2 2 2 2 2 2 . .
        . 2 2 1 2 2 2 2 2 .
        . 2 1 2 2 2 2 2 2 .
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        2 2 2 2 2 2 2 2 2 2
        . 2 2 2 2 2 2 2 2 .
        . 2 2 2 2 2 2 2 2 .
        . . 2 2 2 2 2 2 . .
        . . . 2 2 2 2 . . .
        . . . . 2 2 . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        . . . . . f . . . .
        . . . . f . . . . .
        `, 0, -40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 200)
    info.changeScoreBy(1)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Ren met de pijltjes naar de ballonnen en knal er zoveel als je kunt! 🌵🎈

Speel nog een keer: verbreek je je **eigen record**?

## Klaar! @showdialog

Knal! Je weet nu wat een **projectiel** is, en hoe je iets **steeds opnieuw** laat gebeuren. 🌟

🔑 **Geheime code: KNALBALLON**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat de ballonnen **sneller** zweven: maak van **-40** een **-70**.
2. Maak het **drukker**: zet de **500** op **300**. Hoeveel ballonnen zie je nu?
3. Teken nog een **gouden ballon** in een tweede ``||game:bij spel update||``-blok, die maar af en toe komt.
