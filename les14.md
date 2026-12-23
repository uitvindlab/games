# Les 14: Ontwijken

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Ontwijken**. 🚀

Je vliegt met een **raket** door de ruimte. Van rechts komen steeds **meteoren** op je af. Vlieg omhoog en omlaag en **ontwijk** ze!

Elke seconde dat je het volhoudt, krijg je een **punt**. Maar elke botsing kost een **leven**.

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: de ruimte @showdialog

**Wat:** Je maakt een zwarte ruimte met sterren die voorbij vliegen.

**Waarom:** Dan lijkt het echt alsof je raket snel vliegt!

## Een zwarte ruimte

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Klik op het **kleurenrondje** en kies **zwart**.

```blocks
scene.setBackgroundColor(15)
```

## Sterren

Sleep ``||scene:start scherm confetti effect||`` uit ``||scene:Scène||`` **onder** het achtergrond-blok. Klik op **confetti** en kies **sterren**.

```blocks
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
```

Kijk naar de spelcomputer. Zie je de **sterren** voorbij vliegen? ✨

## 💡 Wat is een sprite? @showdialog

In een spel heet een plaatje dat kan bewegen een **sprite** (zeg: sprajt). 👾

Je raket is een sprite. Elke meteoor straks ook.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(15)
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

**Wat doet dit blokje?** Het maakt een sprite en stopt hem in een doosje met de naam **mySprite**. Dat is Engels voor "mijn sprite".

## Teken een raket

Klik op het **grijze vakje** in het blok. Teken een raket die naar **rechts** wijst, en klik op **Klaar**. 🚀

```blocks
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
```

**Tip:** maak de raket niet te groot. Dan kun je beter ontwijken.

## Vliegen met de pijltjes

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
```

Nu luistert je raket naar de **pijltjes**. Ook naar links en rechts... Dat willen we niet.

## Alleen op en neer

Klik op het **plusje** in het blok ``||controller:verplaats mySprite met knoppen||``. Typ bij **vx** een **0** en laat **vy** op **100** staan.

```blocks
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
```

**vx** is de snelheid **opzij**, **vy** is **omhoog en omlaag**. Met **vx 0** vliegt je raket alleen **op en neer**. ↕️

## Naar links

Sleep ``||sprites:verplaats mySprite naar x y||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Typ **20** bij x en **60** bij y.

```blocks
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
```

**x 20** is bijna helemaal **links**. **y 60** is precies in het midden. Zo heb je veel tijd om de meteoren te zien aankomen.

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
```

## Probeer het

Druk op de pijltjes **omhoog** en **omlaag**. Vliegt je raket op en neer? Blijft hij op het scherm? 🚀

## 🧩 Nu: meteoren @showdialog

**Wat:** Twee keer per seconde komt er een **meteoor** van rechts.

**Waarom:** Zonder meteoren valt er niks te ontwijken!

## 💡 Steeds opnieuw @showdialog

Een klok tikt **steeds opnieuw**: tik, tik, tik. ⏰

Het blok ``||game:bij spel update elke 500 ms||`` werkt net zo. Wat erin staat, gebeurt steeds opnieuw.

**ms** betekent milliseconde. **500 ms** is een **halve seconde**.

## Twee keer per seconde

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek** in het werkveld.

```blocks
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
})
```

## 💡 Wat is een projectiel? @showdialog

Een **projectiel** is een sprite die **vanzelf vliegt**. ☄️

Net als een bal die je gooit: daarna vliegt hij zelf verder. Is hij van het scherm af? Dan ruimt de computer hem **vanzelf** op.

Een meteoor is dus een projectiel!

## Een meteoor

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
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

**projectile** is het Engelse woord voor projectiel. Dat doosje heeft steeds de **nieuwste** meteoor.

## Teken een meteoor

Klik op het **grijze vakje** in het projectiel-blok. Teken een grijze steen met deuken, en klik op **Klaar**. ☄️

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, 50, 50)
})
```

## Van rechts naar links

Typ bij **vx** **-70** en bij **vy** een **0**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
})
```

**Een min bij vx** betekent: naar **links**. De meteoor start dus **rechts** en vliegt naar jou toe. **vy 0**: hij gaat niet omhoog of omlaag.

## Probeer het

Komen er meteoren aan? Ze vliegen nu allemaal door **het midden**. Dat is te makkelijk!

## Hoe hoog?

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het projectiel-blok. Kies bij het eerste pijltje **projectile**. Klik dan op **x** en kies **y**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = 0
})
```

**y** is hoe ver naar **beneden**. Bovenaan is **0**, onderaan is **120**.

## Op elke hoogte

Zet op de **0** een ``||math:kies willekeurig 0 tot 10||`` uit ``||math:Rekenen||``. Typ **10** en **110**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = randint(10, 110)
})
```

Elke meteoor komt nu op een **andere hoogte**, als een dobbelsteen. 🎲

## Probeer het

Komen de meteoren nu overal vandaan? Vlieg er eens tegenaan. Er gebeurt nog niks...

## 🧩 Nu: botsen @showdialog

**Wat:** Raakt een meteoor je raket, dan ben je een **leven** kwijt.

**Waarom:** Anders hoef je niks te ontwijken!

Als twee sprites elkaar raken, heet dat **overlappen**. Je raket is soort **Player** (speler). Een meteoor is soort **Projectile** (projectiel).

## Als je botst

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Projectile**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = randint(10, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

**Wat staat er nu?** _Als een speler een projectiel raakt._ Dus: als een meteoor je raket raakt!

## Weg met de meteoor

Sleep ``||sprites:vernietig mySprite||`` **in** het overlap-blok. Sleep dan het blokje **otherSprite** uit de bovenkant van het overlap-blok op **mySprite**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = randint(10, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
})
```

**otherSprite** is de **andere** sprite: de meteoor. Die moet weg, anders raakt hij je steeds opnieuw.

## Een leven eraf

Klik op ``||info:Info||``. Sleep ``||info:verander leven met -1||`` **onder** het vernietig-blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = randint(10, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
})
```

**Min 1** betekent: er gaat er **één af**. 💔

## Boem!

Klik op ``||scene:Scène||``. Sleep ``||scene:cameratrilling met 4 pixels voor 500 ms||`` **onder** het leven-blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = randint(10, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
})
```

Het hele scherm **trilt** even. Zo voel je de botsing! 💥

## Drie levens

Sleep ``||info:zet leven op 3||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
info.setLife(3)
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = randint(10, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
})
```

Je begint met **3 levens**. Je ziet ze als hartjes linksboven. Zijn ze **allemaal** op? Dan stopt het spel vanzelf.

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = randint(10, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Probeer het

Laat je raken door een meteoor. Trilt het scherm? Gaat er een **hartje** af? ❤️❤️

## 🧩 Nu: punten @showdialog

**Wat:** Elke seconde dat je het volhoudt, krijg je **1 punt**.

**Waarom:** Zo zie je hoe goed je bent. Wie houdt het het langst vol?

## Elke seconde

Sleep nog een ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Klik op **500** en kies **1 seconde**, of typ **1000**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = randint(10, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(1000, function () {
})
```

## Een punt erbij

Sleep ``||info:verander score met 1||`` uit ``||info:Info||`` **in** het nieuwe blok.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(15)
effects.starField.startScreenEffect()
let mySprite = sprites.create(img`
    . 2 2 . . . . . . . . . . . . .
    . 2 2 2 2 . . . . . . . . . . .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    4 5 1 1 1 1 1 8 9 9 8 1 2 2 2 2
    5 4 1 1 1 1 1 1 8 8 1 1 2 2 2 .
    . . 1 1 1 1 1 1 1 1 1 1 1 . . .
    . 2 2 2 2 . . . . . . . . . . .
    . 2 2 . . . . . . . . . . . . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite, 0, 100)
mySprite.setPosition(20, 60)
mySprite.setStayInScreen(true)
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
game.onUpdateInterval(500, function () {
    projectile = sprites.createProjectileFromSide(img`
        . . . c c c c c c . . .
        . . c b b b b b b c . .
        . c b b e b b b b b c .
        c b b e e e b b b b b c
        c b b b e b b b b e b c
        c b b b b b b b e e b c
        c b e b b b b b b b b c
        c b e e b b b b b b b c
        c b b b b b b e b b b c
        . c b b b b b b b b c .
        . . c b b b b b b c . .
        . . . c c c c c c . . .
        `, -70, 0)
    projectile.y = randint(10, 110)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    sprites.destroy(otherSprite)
    info.changeLifeBy(-1)
    scene.cameraShake(4, 500)
})
game.onUpdateInterval(1000, function () {
    info.changeScoreBy(1)
})
```

Nu tikt je score elke seconde **1** omhoog. Je ziet hem rechtsboven. 🏆

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Vlieg met de pijltjes **omhoog** en **omlaag**, en ontwijk de meteoren! 🚀☄️

Hoeveel punten haal jij voordat je levens op zijn?

## Klaar! @showdialog

Wat een ruimtereis! Je hebt een spel gemaakt waarin je moet **ontwijken**, met levens en punten. 🌟

🔑 **Geheime code: METEORIET**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak het **drukker**: zet de **500** op **300**.
2. Maak de meteoren **sneller**: maak van **-70** een **-100**.
3. Laat ook een **ster** voorbij vliegen die je juist moet **pakken**, voor **5 punten**. Gebruik de soort **Food**.
