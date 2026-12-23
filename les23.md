# Les 23: Ruimteschieter

## Welkom! @showdialog

Hoi! Vandaag maak je een **ruimteschieter**. 🚀

Jouw ruimteschip vliegt onderaan het scherm. Van boven komen **aliens** aan, in hele rijen tegelijk: dat heet een **golf**. Schiet ze neer met je **laser**, voordat ze je raken!

Deze les is een **uitdaging**. Je gebruikt een paar nieuwe blokken, zoals een blok dat iets **vijf keer** doet.

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: de ruimte en je schip @showdialog

**Wat:** Je maakt een ruimte met sterren, en een ruimteschip dat onderaan heen en weer vliegt.

**Waarom:** Met het schip ga je straks schieten.

## Sterren

Klik op ``||scene:Scène||``. Sleep ``||scene:start scherm confetti effect||`` **in** ``||loops:bij opstarten||``. Klik op **confetti** en kies **sterren**.

```blocks
effects.starField.startScreenEffect()
```

Kijk naar de spelcomputer. Zie je de **sterren** voorbij vliegen? ✨

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
effects.starField.startScreenEffect()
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

Een **sprite** (zeg: sprajt) is een plaatje dat kan bewegen. Hij zit in een doosje met de naam **mySprite**: Engels voor "mijn sprite".

## Teken je ruimteschip

Klik op het **grijze vakje** in het blok. Teken een ruimteschip dat naar **boven** wijst, en klik op **Klaar**. 🚀

```blocks
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
```

## Opzij vliegen

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Klik op het **plusje**. Laat **vx** op **100** staan, en typ bij **vy** een **0**.

```blocks
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
```

**vx** is de snelheid **opzij**, **vy** is **omhoog en omlaag**. Met **vy 0** vliegt je schip alleen **links en rechts**. ↔️

## Naar beneden

Sleep ``||sprites:verplaats mySprite naar x y||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Typ **80** bij x en **108** bij y.

```blocks
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
```

**x 80** is het midden. **y 108** is bijna **onderaan**: het scherm is 120 hoog.

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
```

## Probeer het

Druk op de pijltjes naar **links** en **rechts**. Vliegt je schip heen en weer, onderaan het scherm? 🚀

## 🧩 Nu: schieten @showdialog

**Wat:** Zolang je knop **A** **ingedrukt houdt**, schiet je schip de ene laser na de andere.

**Waarom:** Er komen straks veel aliens. Dan wil je niet voor elk schot opnieuw drukken!

## 💡 De hele tijd kijken @showdialog

Het blok ``||loops:de hele tijd||`` herhaalt wat erin staat **steeds opnieuw**, zo snel als het kan. 🔁

Daarin zet je een **vraag**: _wordt knop A nu ingedrukt?_ Is het antwoord **ja**, dan schiet je.

Zo kijkt de computer **de hele tijd** of jij op A drukt.

## De hele tijd

Klik op ``||loops:Lussen||``. Sleep ``||loops:de hele tijd||`` naar een **lege plek** in het werkveld.

```blocks
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
})
```

## Een vraag

Klik op ``||logic:Logisch||``. Sleep ``||logic:als waar dan||`` **in** ``||loops:de hele tijd||``.

```blocks
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (true) {
    }
})
```

Wat in het **als**-blok staat, gebeurt alleen als het antwoord op de vraag **waar** is. Nu is het altijd waar. Dat veranderen we nu.

## Is A ingedrukt?

Klik op ``||controller:Controller||``. Sleep ``||controller:als A knop ingedrukt||`` op het woord **waar**.

```blocks
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
    }
})
```

Nu staat er: _als A knop ingedrukt, dan..._ Dat is de vraag: **wordt knop A nu ingedrukt?**

## Een laser

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van mySprite met vx vy||`` **in** het **als**-blok.

```blocks
let projectile: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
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
            `, mySprite, 50, 50)
    }
})
```

Een **projectiel** is een sprite die **vanzelf vliegt**. Hij start bij **mySprite**: je schip.

## Teken de laser

Klik op het **grijze vakje** in het projectiel-blok. Teken een **smalle** gele laserstraal, en klik op **Klaar**. ⚡

```blocks
let projectile: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 50, 50)
    }
})
```

**Tip:** een laser van **2 pixels breed** is genoeg.

## Recht omhoog

Typ bij **vx** een **0** en bij **vy** **-150**.

```blocks
let projectile: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
    }
})
```

**vy -150** betekent: snel naar **boven**. Met een **min** ervoor gaat het omhoog, zonder min naar beneden.

## Probeer het

Hou de **spatiebalk** ingedrukt. Dat is knop **A**. Je kunt ook de knop **A** van de spelcomputer ingedrukt houden.

Wow, een hele **straal** van lasers! De computer schiet zo snel als hij kan. Dat is te veel...

## Even wachten

Klik op ``||loops:Lussen||``. Sleep ``||loops:pauzeer 100 ms||`` **onder** het projectiel-blok, nog **in** het **als**-blok. Typ **200**.

```blocks
let projectile: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
```

Na elk schot wacht je schip **200 ms**. Dat is een **vijfde seconde**. Zo schiet het **vijf** lasers per seconde. 🔫

## Probeer het

Hou de **spatiebalk** ingedrukt. Dat is knop **A**. Je kunt ook de knop **A** van de spelcomputer ingedrukt houden. Komen de lasers nu **netjes na elkaar**?

## 🧩 Nu: golven aliens @showdialog

**Wat:** Elke **3 seconden** komt er een **golf**: een rij van **vijf** aliens naast elkaar.

**Waarom:** Een rij is lastig! Je kunt er niet tussendoor. Je moet er **eentje neerschieten** om erlangs te komen.

## Elke 3 seconden

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **3000**.

```blocks
let projectile: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
})
```

**3000 ms** is **3 seconden**.

## 💡 Vijf keer, en tellen @showdialog

Het blok ``||loops:voor index van 0 tot 4||`` doet wat erin staat **vijf keer**. 🖐️

Het **telt** ook mee, in het doosje **index**. De eerste keer is index **0**, dan **1**, **2**, **3** en als laatste **4**.

Daarmee zet je straks elke alien op een **andere plek** in de rij.

## Vijf keer

Klik op ``||loops:Lussen||``. Sleep ``||loops:voor index van 0 tot 4||`` **in** het blok ``||game:bij spel update elke 3000 ms||``.

```blocks
let projectile: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
    }
})
```

## Een alien

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het blok ``||loops:voor index van 0 tot 4||``.

```blocks
let projectile: Sprite = null
let projectile2: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        projectile2 = sprites.createProjectileFromSide(img`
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
    }
})
```

**Let op:** er staat nu **projectile2** in het blok. Dat doosje geven we zo een betere naam.

## Het doosje vijand

Klik op het pijltje bij **projectile2** en kies **Nieuwe variabele...** Typ **vijand** en klik op **Ok**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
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
    }
})
```

Nu zit elke nieuwe alien in het doosje **vijand**. Dan haal je hem niet door elkaar met je lasers.

## Teken een alien

Klik op het **grijze vakje** in het blok. Teken een groene alien, en klik op **Klaar**. 👾

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 50, 50)
    }
})
```

## Langzaam naar beneden

Typ bij **vx** een **0** en bij **vy** **30**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
    }
})
```

**vy 30** is **naar beneden**, en niet te snel. Projectielen van de zijkant beginnen **net boven** het scherm, dus de aliens komen van boven. 🛸

## Probeer het

Komen er aliens van boven? Ze vallen nog allemaal **op dezelfde plek**, boven op elkaar. Je ziet er maar één!

## 💡 Rekenen met index @showdialog

Elke alien moet een **eigen plek** in de rij krijgen. Dat doe je met **rekenen**! 🧮

De plek is: **index × 30 + 20**.

- index 0: 0 × 30 + 20 = **20**
- index 1: 1 × 30 + 20 = **50**
- index 2: **80**, index 3: **110**, index 4: **140**

Zo staan de aliens steeds **30 pixels** uit elkaar.

## Een plek opzij

Sleep ``||sprites:stel mySprite x in op 0||`` uit ``||sprites:Sprites||`` **onder** het projectiel-blok, nog **in** het blok ``||loops:voor index||``. Kies **vijand**. Zet op de **0** een ``||math:0 + 0||`` uit ``||math:Rekenen||``. Typ **20** in het **tweede** vakje.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = 0 + 20
    }
})
```

Nu staan alle aliens op **x 20**. Bijna goed!

## Index keer 30

Sleep ``||math:0 × 0||`` uit ``||math:Rekenen||`` op het **eerste** vakje van het plus-blok. Sleep het rode blokje **index** uit ``||loops:voor index||`` op de **eerste 0**. Typ **30** in de tweede.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
    }
})
```

**Tip:** het blokje **index** pak je bovenaan in het blok ``||loops:voor index van 0 tot 4||``. Er komt dan een kopie mee.

## De alien is een vijand

Sleep ``||sprites:stel mySprite in op soort Player||`` **onderaan** in het blok ``||loops:voor index||``. Kies **vijand** en kies **Enemy**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
```

Een alien is nu soort **Enemy**: vijand. Zo weet de computer dat hij **geen** laser is.

## Probeer het

Komt er elke 3 seconden een **rij van vijf** aliens? 👾👾👾👾👾 Je lasers gaan er nog dwars doorheen...

## 🧩 Nu: raak! @showdialog

**Wat:** Raakt een laser een alien, dan **valt de alien uit elkaar** en krijg je een punt.

**Waarom:** Daar draait het spel om!

## Als een laser een alien raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` uit ``||sprites:Sprites||`` naar een **lege plek**. Kies bij het **eerste** pijltje **Projectile** en bij het **tweede** **Enemy**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

**sprite** is hier de **laser**. **otherSprite** is de **alien** die hij raakt.

## Weg met de alien

Sleep ``||sprites:vernietig mySprite||`` **in** het nieuwe overlap-blok. Sleep **otherSprite** uit de bovenkant van het overlap-blok op **mySprite**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Uit elkaar vallen

Klik op het **plusje** in het blok ``||sprites:vernietig otherSprite||``. Kies bij het effect **uiteenvallen**. Laat **500** ms staan.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
})
```

Nu valt de alien in **stukjes** uit elkaar. 💥

## Weg met de laser

Sleep nog een ``||sprites:vernietig mySprite||`` **onder** het vorige blok. Sleep **sprite** op **mySprite**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
})
```

**Waarom?** Anders vliegt de laser door en raakt hij ook de alien **erachter**. Eén laser, één alien!

## Een punt erbij

Klik op ``||info:Info||``. Sleep ``||info:verander score met 1||`` **onderaan** in het overlap-blok.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
```

## Probeer het

Hou de **spatiebalk** ingedrukt. Dat is knop **A**. Je kunt ook de knop **A** van de spelcomputer ingedrukt houden. Vallen de aliens uit elkaar als je ze raakt? Krijg je **punten**? 💥

## 🧩 Nu: pas op! @showdialog

**Wat:** Raakt een alien je **schip**, dan ben je een **leven** kwijt. Je hebt er **drie**.

**Waarom:** Zonder gevaar is het geen spel!

## Als een alien je raakt

Sleep nog een ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Enemy**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
})
```

## Weg met die alien

Sleep ``||sprites:vernietig mySprite||`` in het nieuwe overlap-blok. Sleep **otherSprite** op **mySprite**.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

## Au, een leven eraf

Klik op ``||info:Info||``. Sleep ``||info:verander leven met -1||`` **onder** het vernietig-blok.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

## Drie levens

Sleep ``||info:zet leven op 3||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

Je begint met **3 levens**: de hartjes linksboven. ❤️❤️❤️ Zijn ze **allemaal** op? Dan stopt het spel vanzelf.

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
let projectile: Sprite = null
let vijand: Sprite = null
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . . . . . . . 2 2 . . . . . . .
    . . . . . . 2 1 1 2 . . . . . .
    . . . . . . 1 1 1 1 . . . . . .
    . . . . . 1 1 1 1 1 1 . . . . .
    . . . . . 1 1 8 8 1 1 . . . . .
    . . . . . 1 8 9 9 8 1 . . . . .
    . . . . 1 1 8 9 9 8 1 1 . . . .
    . . . 2 1 1 8 8 8 8 1 1 2 . . .
    . . 2 2 1 1 1 1 1 1 1 1 2 2 . .
    . 2 2 1 1 1 1 1 1 1 1 1 1 2 2 .
    . 2 2 1 1 b b 1 1 b b 1 1 2 2 .
    . 2 2 1 b b b b b b b b 1 2 2 .
    . . 2 . . b b . . b b . . 2 . .
    . . . . . 4 4 . . 4 4 . . . . .
    . . . . . 5 . . . . 5 . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 100, 0)
mySprite.setPosition(80, 108)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
forever(function () {
    if (controller.A.isPressed()) {
        projectile = sprites.createProjectileFromSprite(img`
            5 5
            1 1
            5 5
            5 5
            4 4
            2 2
            `, mySprite, 0, -150)
        pause(200)
    }
})
game.onUpdateInterval(3000, function () {
    for (let index = 0; index <= 4; index++) {
        vijand = sprites.createProjectileFromSide(img`
            . . . 7 . . . . . . . . 7 . . .
            . . . . 7 . . . . . . 7 . . . .
            . . . 7 7 7 7 7 7 7 7 7 7 . . .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . 7 7 7 1 f 7 7 7 7 f 1 7 7 7 .
            . 7 7 7 f f 7 7 7 7 f f 7 7 7 .
            . 7 7 7 7 7 7 7 7 7 7 7 7 7 7 .
            . 7 7 7 7 7 2 2 2 2 7 7 7 7 7 .
            . . 7 7 7 7 7 7 7 7 7 7 7 7 . .
            . . 7 . 7 . 7 . . 7 . 7 . 7 . .
            . 7 . . 7 . . 7 7 . . 7 . . 7 .
            . . . . . . . . . . . . . . . .
            `, 0, 30)
        vijand.x = index * 30 + 20
        vijand.setKind(SpriteKind.Enemy)
    }
})
sprites.onOverlap(SpriteKind.Projectile, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite, effects.disintegrate, 500)
    sprites.destroy(sprite)
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Enemy, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Vlieg met de pijltjes. Hou de **spatiebalk** ingedrukt. Dat is knop **A**. Je kunt ook de knop **A** van de spelcomputer ingedrukt houden.

Schiet een **gat** in elke rij en vlieg erdoor! Hoeveel aliens haal jij neer? 👾

## Klaar! @showdialog

Knap gedaan! Je weet nu hoe je iets **vijf keer** laat gebeuren met ``||loops:voor index||``, en hoe je met **index** rekent. 🌟

In de **volgende les** krijgt je schip **power-ups**, en gaan de aliens steeds **sneller**.

🔑 **Geheime code: LASERSTRAAL**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak de rij **langer**: laat ``||loops:voor index||`` tot **5** tellen en reken met **25** in plaats van 30.
2. Maak de lasers **rood**, of laat ze **sneller** vliegen met **vy -200**.
3. Laat het scherm **trillen** als een alien je raakt. Zoek het blok ``||scene:cameratrilling||``.
