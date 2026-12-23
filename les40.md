# Les 40: Fladdervogel

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Fladdervogel**. 🐦

Je vogel valt steeds naar beneden. Druk op **A** en hij **fladdert** omhoog. Zo hou je hem in de lucht!

Van rechts komen **bamboestokken**, met een **gat** ertussen. Vlieg door het gat. Raak je een stok, dan is het spel uit.

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een vogel in de lucht @showdialog

**Wat:** Je maakt een blauwe lucht met een vogel erin.

**Waarom:** De vogel ben jij!

## Een blauwe lucht

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Klik op het **kleurenrondje** en kies **lichtblauw**.

```blocks
scene.setBackgroundColor(9)
```

## 💡 Wat is een sprite? @showdialog

In een spel heet een plaatje dat kan bewegen een **sprite** (zeg: sprajt). 👾

Je vogel is een sprite. Elke bamboestok straks ook.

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

## Een doosje voor de vogel

Klik op het pijltje bij **mySprite** en kies **Nieuwe variabele...** Typ **vogel** en klik op **Ok**.

```blocks
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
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

**Waarom een eigen naam?** Dan weet je straks meteen welke sprite de vogel is.

## Teken een vogel

Klik op het **grijze vakje** in het blok. Teken een ronde vogel die naar **rechts** kijkt, en klik op **Klaar**. 🐦

```blocks
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
```

**Tip:** maak je vogel **klein**. Dan past hij makkelijker door het gat.

## Naar links

Sleep ``||sprites:verplaats mySprite naar x y||`` **onderaan** in ``||loops:bij opstarten||``. Kies **vogel**. Typ **40** bij x en **60** bij y.

```blocks
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
```

Links heb je meer tijd om de stokken te zien aankomen.

## 💡 Wat is zwaartekracht? @showdialog

Laat je een bal los, dan **valt** hij. Dat komt door **zwaartekracht**. 🍎

Een computer kent geen zwaartekracht. Die zet jij erin! Je geeft je vogel een **versnelling naar beneden**. Dat heet **ay**: de versnelling in de **y**-richting.

## Zwaartekracht

Sleep ``||sprites:stel mySprite x in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Kies **vogel**. Klik op **x** en kies **ay (versnelling y)**. Typ **300**.

```blocks
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
```

**Let op:** kies echt **ay**, met een **a**. Niet **y** en niet **vy**.

## Blijf in het scherm

Sleep ``||sprites:stel mySprite in op blijf in het scherm AAN||`` **onderaan** in ``||loops:bij opstarten||``. Kies **vogel**.

```blocks
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
```

Nu valt je vogel niet van het scherm af. Hij blijft onderaan liggen.

## Probeer het

Kijk naar de spelcomputer. Valt je vogel naar **beneden**? Arme vogel! Hij moet leren fladderen. 🪶

## 🧩 Nu: fladderen @showdialog

**Wat:** Elke keer als je op **A** drukt, fladdert de vogel een stukje **omhoog**.

**Waarom:** Zo hou je hem in de lucht. Niet te vaak drukken, en niet te weinig!

## Als je op A drukt

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een **lege plek** in het werkveld.

```blocks
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

**Let op:** dit blok zet je **niet** in bij opstarten. Het staat los, en wacht tot jij op A drukt.

## Fladder omhoog

Sleep ``||sprites:stel mySprite x in op 0||`` **in** het blok ``||controller:op A knop ingedrukt||``. Kies **vogel**. Klik op **x** en kies **vy (snelheid y)**. Typ **-100**.

```blocks
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
```

**vy** is de snelheid omhoog en omlaag. **Een min** betekent **omhoog**. Daarna trekt de zwaartekracht hem weer omlaag.

## Probeer het

Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Druk steeds een keer. Blijft je vogel in de lucht? 🐦

**Tip:** niet de knop **ingedrukt houden**. Steeds **even tikken**, net als vleugels die klappen.

## 🧩 Nu: bamboestokken @showdialog

**Wat:** Elke 2 seconden komen er van rechts **twee bamboestokken**: één van **boven** en één van **onder**.

**Waarom:** Tussen de stokken zit een **gat**. Daar moet je vogel doorheen!

## Elke 2 seconden

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**. Typ **2000**.

```blocks
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
})
```

**2000 ms** is **2 seconden**. **ms** betekent milliseconde.

## 💡 Wat is een projectiel? @showdialog

Een **projectiel** is een sprite die **vanzelf beweegt**. 🎋

Je geeft hem één keer een snelheid, en hij gaat zelf verder. Is hij van het scherm af? Dan ruimt de computer hem **vanzelf** op.

Een bamboestok die voorbij schuift is dus een projectiel!

## Een stok

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel projectile in op projectiel van zijkant met vx vy||`` **in** het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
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

## Teken een lange stok

Klik op het **grijze vakje** in het projectiel-blok. Linksonder in de teken-editor staat **16** en **16**: zo groot is je tekening. Maak het tweede getal **64**. Teken een **lange groene stok**, van boven tot onder, en klik op **Klaar**. 🎋

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, 50, 50)
})
```

**64** puntjes hoog is meer dan de helft van het scherm. Het scherm is **120** hoog.

## Naar links

Typ bij **vx** **-50** en bij **vy** een **0**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
})
```

**Een min bij vx** betekent: naar **links**. De stok komt van rechts naar je vogel toe.

## Van boven

Sleep ``||sprites:stel mySprite x in op 0||`` **onder** het projectiel-blok. Kies **projectile**. Klik op **x** en kies **y**. Laat de **0** staan.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = 0
})
```

**y 0** is helemaal **bovenaan**. Het midden van de stok staat nu op de rand. De ene helft zie je, de andere helft steekt boven het scherm uit.

## Nog een stok

Klik met de **rechter muisknop** op het projectiel-blok en kies **Dupliceren**. Zet de kopie **onderaan** in het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = 0
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
})
```

## Van onder

Dupliceer ook het blok ``||sprites:stel projectile y in op 0||``. Zet het **onderaan**, en typ **120**.

```blocks
let projectile: Sprite = null
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = 0
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = 120
})
```

**y 120** is helemaal **onderaan**. Deze stok steekt dus van onder omhoog.

## Probeer het

Komen de stokken eraan? Zie je het **gat** in het midden? Vlieg erdoor! Raak je een stok, dan gebeurt er nog niks...

Maar zit het gat niet **altijd** op dezelfde plek? Dat is te makkelijk!

## 🧩 Nu: het gat verspringt @showdialog

**Wat:** Het gat zit elke keer op een **andere hoogte**.

**Waarom:** Dan moet je goed opletten waar je heen vliegt!

Je maakt een doosje **gat**. De computer kiest elke keer een getal: zo hoog zit het gat. Beide stokken kijken in dat doosje.

## Een doosje: gat

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Typ **gat** en klik op **Ok**. Sleep ``||variables:stel gat in op 0||`` **bovenaan** in het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
let gat = 0
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    gat = 0
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = 0
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = 120
})
```

## Een verrassingshoogte

Sleep ``||math:kies willekeurig 0 tot 10||`` uit ``||math:Rekenen||`` op de **0** in ``||variables:stel gat in op||``. Typ **40** en **80**.

```blocks
let projectile: Sprite = null
let gat = 0
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    gat = randint(40, 80)
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = 0
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = 120
})
```

Nu zit het gat ergens tussen **40** en **80**. Dat is rond het midden. 🎲

## De bovenste stok

Sleep ``||math:0 - 0||`` uit ``||math:Rekenen||`` op de **0** in het **eerste** blok ``||sprites:stel projectile y in op||``. Sleep ``||variables:gat||`` op de eerste 0, en typ **60** op de tweede.

```blocks
let projectile: Sprite = null
let gat = 0
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    gat = randint(40, 80)
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat - 60
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = 120
})
```

**gat - 60** betekent: **60 boven** het gat. Daar hangt de bovenste stok.

## De onderste stok

Doe hetzelfde bij het **tweede** blok ``||sprites:stel projectile y in op||``, maar nu met ``||math:0 + 0||``: **gat + 60**.

```blocks
let projectile: Sprite = null
let gat = 0
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    gat = randint(40, 80)
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat - 60
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat + 60
})
```

**gat + 60** is **60 onder** het gat. Tussen de twee stokken blijft precies genoeg ruimte over.

## Probeer het

Zit het gat nu steeds op een **andere hoogte**? Vlieg er maar door! 🐦

## Een punt per stok

Sleep ``||info:verander score met 1||`` uit ``||info:Info||`` **onderaan** in het blok ``||game:bij spel update||``.

```blocks
let projectile: Sprite = null
let gat = 0
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    gat = randint(40, 80)
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat - 60
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat + 60
    info.changeScoreBy(1)
})
```

Zolang je vliegt, krijg je bij elke nieuwe stok een **punt**. 🏆

## 🧩 Nu: au, een stok! @showdialog

**Wat:** Raakt je vogel een stok, dan is het spel **afgelopen**.

**Waarom:** Anders kun je gewoon door de stokken heen vliegen!

Als twee sprites elkaar raken, heet dat **overlappen**. Je vogel is soort **Player** (speler). Een stok is soort **Projectile** (projectiel).

## Als je een stok raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Projectile**.

```blocks
let projectile: Sprite = null
let gat = 0
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    gat = randint(40, 80)
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat - 60
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat + 60
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
})
```

## Game over

Klik op ``||game:Spel||``. Sleep ``||game:game over WIN||`` **in** het overlap-blok. Klik op **WIN** en kies **VERLIES**.

```blocks
let projectile: Sprite = null
let gat = 0
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    gat = randint(40, 80)
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat - 60
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat + 60
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
```

**Let op:** ligt je vogel op de grond of plakt hij tegen het plafond? Dan raakt hij de volgende stok ook. Blijf dus fladderen!

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
let projectile: Sprite = null
let gat = 0
scene.setBackgroundColor(9)
let vogel = sprites.create(img`
    . . . . . f f f f . . . . . .
    . . . f f 3 3 3 3 f f . . . .
    . . f 3 3 3 3 3 1 f 1 f . . .
    . f 3 3 3 3 3 3 1 f 1 3 f . .
    . f a a a 3 3 3 3 3 3 3 5 5 .
    . f a a a a 3 3 3 3 3 3 5 5 4
    . f 3 a a 3 3 3 3 3 3 3 5 5 .
    . f 3 3 3 1 1 1 1 1 3 3 f . .
    . . f 3 3 1 1 1 1 1 3 f . . .
    . . . f f 3 3 3 3 f f . . . .
    . . . . . f f f f . . . . . .
    `, SpriteKind.Player)
vogel.setPosition(40, 60)
vogel.ay = 300
vogel.setStayInScreen(true)
game.setGameOverMessage(false, "Helaas!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    vogel.vy = -100
})
game.onUpdateInterval(2000, function () {
    gat = randint(40, 80)
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat - 60
    projectile = sprites.createProjectileFromSide(img`
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f f 6 6 6 6 6 6 6 6 6 6 f f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        . f 6 7 7 7 5 7 7 7 7 7 7 6 f .
        `, -50, 0)
    projectile.y = gat + 60
    info.changeScoreBy(1)
})
sprites.onOverlap(SpriteKind.Player, SpriteKind.Projectile, function (sprite, otherSprite) {
    game.gameOver(false)
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. 🐦🎋

Hoeveel stokken haal jij? Speel nog een keer: verbreek je je **eigen record**?

## Klaar! @showdialog

Fladder fladder! Je hebt een spel gemaakt met **zwaartekracht**, een **variabele** en **rekenen** met y. 🌟

🔑 **Geheime code: VLEUGELSLAG**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak het gat **kleiner**: zet **60** op **55**. Of groter, als het te moeilijk is.
2. Laat je vogel een **geluid** maken bij elke fladder. Zoek ``||music:play sound||`` in ``||music:Muziek||``.
3. Laat de stokken **sneller** gaan. Let op: als ze sneller gaan, moeten ze ook **vaker** komen!
