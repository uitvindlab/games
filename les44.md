# Les 44: Cadeautjes vangen

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Cadeautjes vangen**. 🎁

Het is een koude winternacht en het **sneeuwt**. Uit de lucht vallen **cadeautjes**. Schuif je **schoorsteen** eronder, zodat ze erin vallen!

Een blauw cadeautje is **1 punt**. Een **gouden** cadeautje is **3 punten**. Hoeveel vang jij in 30 seconden? ❄️

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een winternacht @showdialog

**Wat:** Je maakt een donkere lucht waar het **sneeuwt**.

**Waarom:** Dan voelt je spel echt als winter!

## Een donkere lucht

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Klik op het **kleurenrondje** en kies **donkerpaars**.

```blocks
scene.setBackgroundColor(12)
```

## Sneeuw

Sleep ``||scene:start scherm confetti effect||`` uit ``||scene:Scène||`` **onder** het achtergrond-blok. Klik op **confetti** en kies **sneeuwstorm**.

```blocks
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
```

Kijk naar de spelcomputer. Zie je de **sneeuw** vallen? ❄️

## 💡 Wat is een sprite? @showdialog

In een spel heet een plaatje dat kan bewegen een **sprite** (zeg: sprajt). 👾

Je schoorsteen is een sprite. Elk cadeautje straks ook.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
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

## Teken een schoorsteen

Klik op het **grijze vakje** in het blok. Teken de **bovenkant van een schoorsteen** van rode stenen, en klik op **Klaar**. 🧱

```blocks
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
```

**Tip:** maak hem **breed**. Dan vang je makkelijker.

## Onderaan

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Typ **80** bij x en **112** bij y.

```blocks
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
```

**x 80** is het midden, **y 112** is bijna helemaal **onderaan**. Daar staat je schoorsteen op het dak.

## Alleen opzij

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Klik op het **plusje** en typ bij **vy** een **0**.

```blocks
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
```

**vy 0** betekent: niet omhoog en omlaag. Je schoorsteen schuift alleen **links en rechts**. ↔️

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
```

**Probeer het:** schuift je schoorsteen heen en weer met de pijltjes?

## 🧩 Nu: cadeautjes @showdialog

**Wat:** Elke seconde valt er een **cadeautje** uit de lucht.

**Waarom:** Zonder cadeautjes valt er niks te vangen! 🎁

## 💡 Steeds opnieuw @showdialog

Een klok tikt **steeds opnieuw**: tik, tik, tik. ⏰

Het blok ``||game:bij spel update elke 500 ms||`` werkt net zo. Wat erin staat, gebeurt steeds opnieuw. **1000 ms** is precies **1 seconde**.

## Elke seconde

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **1000**.

```blocks
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
})
```

## 💡 Wat is een projectiel? @showdialog

Een **projectiel** is een sprite die **vanzelf beweegt**. 🎁

Je laat een cadeautje één keer los, en het valt vanzelf naar beneden. Is het van het scherm af? Dan ruimt de computer het **vanzelf** op.

## Een cadeautje

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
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

## Teken een cadeautje

Klik op het **grijze vakje**. Teken een **blauw cadeautje** met een rood lint en een strik, en klik op **Klaar**. 🎁

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 50, 50)
})
```

## Naar beneden

Typ bij **vx** een **0** en bij **vy** **40**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
})
```

**vx 0**: niet opzij. **vy 40**: rustig naar **beneden**.

## Uit de hele lucht

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het projectiel-blok en kies **projectile**. Zet op de **0** een ``||math:kies willekeurig 0 tot 10||`` uit ``||math:Rekenen||``. Typ **10** en **150**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
```

Elk cadeautje valt nu op een **andere plek**. 🎲

## 🧩 Nu: vangen @showdialog

**Wat:** Valt een cadeautje in je schoorsteen? Dan verdwijnt het, je krijgt een **punt** en je hoort een **belletje**. 🔔

Als twee sprites elkaar raken, heet dat **overlappen**. Je schoorsteen is soort **Player**. Een cadeautje is soort **Projectile**.

## Als een cadeautje erin valt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Projectile**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

## In de schoorsteen

Sleep ``||sprites:vernietig mySprite||`` **in** het overlap-blok. Sleep het blokje **otherSprite** uit de bovenkant van het overlap-blok op **mySprite**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

**otherSprite** is de **andere** sprite: het cadeautje dat je vangt.

## Een punt erbij

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` **onder** het vernietig-blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
})
```

## Een belletje

Klik op ``||music:Muziek||``. Sleep ``||music:play sound ba ding tot het klaar is||`` **onder** het score-blok. Klik op **tot het klaar is** en kies **in background**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
```

De blokken van ``||music:Muziek||`` zijn half in het **Engels**. **play sound** betekent: speel geluid. **in background** betekent: op de achtergrond, dus het spel gaat gewoon door terwijl het belletje klinkt. 🔔

## Probeer het

Schuif je schoorsteen onder een cadeautje. Verdwijnt het? Krijg je een **punt** en hoor je een **belletje**? 🎁

## 🧩 Nu: gouden cadeautjes @showdialog

**Wat:** Om de 4 seconden valt er een **gouden** cadeautje. Dat valt **sneller**, maar het is **3 punten** waard! ✨

## Een kopie

Klik met de **rechter muisknop** op het blok ``||game:bij spel update elke 1000 ms||`` en kies **Dupliceren**. Zet de kopie op een **lege plek**, en typ **4000**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
```

**4000 ms** is **4 seconden**. Gouden cadeautjes zijn zeldzaam.

## Teken een gouden cadeautje

Klik in de **kopie** op het plaatje. Maak het cadeautje **geel**, als goud, en klik op **Klaar**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 40)
    projectile.x = randint(10, 150)
})
```

## Sneller

Typ in de kopie bij **vy** het getal **60**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 60)
    projectile.x = randint(10, 150)
})
```

## Een gouden soort

Sleep ``||sprites:stel mySprite in op soort Player||`` **onderaan** in de kopie. Kies **projectile** en kies **Food**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 60)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Food)
})
```

Zo weet de computer: dit is een **ander** cadeautje. Het telt anders mee.

## Als je goud vangt

Sleep nog een ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Food**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 60)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
})
```

## Weg met het goud

Sleep ``||sprites:vernietig mySprite||`` in het nieuwe overlap-blok. Sleep **otherSprite** op **mySprite**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 60)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Drie punten

Sleep ``||info:verander score met 1||`` **onder** het vernietig-blok. Typ **3**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 60)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(3)
})
```

Een gouden cadeautje is **3 punten** waard! 🏆

## 🧩 Nu: 30 seconden @showdialog

**Wat:** Je hebt **30 seconden**. Daarna zie je hoeveel punten je hebt.

**Waarom:** Zo wordt het spannend!

## Start de klok

Sleep ``||info:start aftellen 10 (s)||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``. Typ **30**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
info.startCountdown(30)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 60)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(3)
})
```

## Als de tijd op is

Sleep ``||info:op einde van het aftellen||`` naar een **lege plek**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
info.startCountdown(30)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 60)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(3)
})
info.onCountdownEnd(function () {
})
```

## Tijd is op

Klik op ``||game:Spel||``. Sleep ``||game:game over WIN||`` **in** het blok ``||info:op einde van het aftellen||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
info.startCountdown(30)
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 60)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(3)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Gewonnen!**

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(12)
effects.blizzard.startScreenEffect()
let mySprite = sprites.create(img`
    e e e e e e e e e e e e e e e e
    e 2 2 e 2 2 e 2 2 e 2 2 e 2 2 e
    e e e e e e e e e e e e e e e e
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    . e 2 2 e 2 2 e 2 2 e 2 2 e e .
    . e e e e e e e e e e e e e e .
    . e 2 e 2 2 e 2 2 e 2 2 e 2 e .
    . e e e e e e e e e e e e e e .
    `, SpriteKind.Player)
mySprite.setPosition(80, 112)
controller.moveSprite(mySprite, 100, 0)
mySprite.setStayInScreen(true)
info.startCountdown(30)
game.setGameOverMessage(true, "Gewonnen!")
game.onUpdateInterval(1000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        2 2 2 2 2 2 2 2 2 2 2 2
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        8 8 8 8 8 2 8 8 8 8 8 8
        `, 0, 40)
    projectile.x = randint(10, 150)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(1)
    music.play(music.melodyPlayable(music.baDing), music.PlaybackMode.InBackground)
})
game.onUpdateInterval(4000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . 2 . . . . . 2 . . .
        . . . 2 . . . 2 . . . .
        . . . . 2 2 2 . . . . .
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 1 5 5 2 5 5 5 5 5 5
        5 1 5 5 5 2 5 5 5 5 5 5
        2 2 2 2 2 2 2 2 2 2 2 2
        5 5 5 5 5 2 5 5 5 5 5 5
        5 5 5 5 5 2 5 5 5 5 1 5
        5 5 5 5 5 2 5 5 5 1 5 5
        5 5 5 5 5 2 5 5 5 5 5 5
        `, 0, 60)
    projectile.x = randint(10, 150)
    projectile.setKind(SpriteKind.Food)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeScoreBy(3)
})
info.onCountdownEnd(function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Schuif je schoorsteen met de pijltjes onder de cadeautjes! 🎁❄️

Hoeveel punten vang jij? Speel nog een keer: verbreek je je **eigen record**?

## Klaar! @showdialog

Alles in de schoorsteen! Je hebt **sneeuw**, **geluid** en cadeautjes met een **verschillende waarde** gemaakt. 🌟

🔑 **Geheime code: SCHOORSTEEN**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Laat er ook **sneeuwballen** vallen. Vang je er een, dan gaat er een **punt af**. Gebruik de soort **Enemy**.
2. Kies een ander geluid voor het **gouden** cadeautje.
3. Maak je schoorsteen **sneller**: zet **vx** op **150**.
