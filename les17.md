# Les 17: Klimmen en springen

## Welkom! @showdialog

Hoi! Vandaag begin je aan een **springspel in drie delen**. 🧗

Je held loopt door een hoge **toren**. Hij valt door de **zwaartekracht**, hij kan **springen**, en hij kan zelfs **tegen muren op klimmen**!

Maar pas op voor de **lava**. 🔥

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: de toren @showdialog

**Wat:** Je zet een lucht en een **tegelkaart** neer. Dat is het level: de toren.

**Waarom:** In een springspel heb je muren en plankjes nodig om op te staan.

## Een blauwe lucht

Klik op ``||scene:Scène||``. Sleep ``||scene:zet achtergrondkleur op||`` **in** ``||loops:bij opstarten||``. Kies **lichtblauw**.

```blocks
scene.setBackgroundColor(9)
```

Alles wat geen muur is, wordt straks lucht. ☁️

## 💡 Een tegelkaart @showdialog

Een **tegelkaart** is een speelveld van **vierkante tegels**, net als een vloer met tegels. 🧱

Een tegel kan een **muur** zijn. Door een muur kan je held niet heen. Hij kan er **op staan**, en straks ook **tegenop klimmen**.

Tegels tel je in **kolommen** (van links naar rechts) en **rijen** (van boven naar beneden). Je begint te tellen bij **0**.

## De toren

Sleep ``||scene:zet tegelkaart op||`` uit ``||scene:Scène||`` **onder** het achtergrond-blok. Klik op het **grijze vakje**, klik bovenaan op **Mijn materialen** en kies **toren**. Klik op **Klaar**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
```

De toren is groter dan het scherm. Je ziet nu alleen de linkerbovenhoek.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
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

## Een doosje voor je held

Klik op het pijltje bij **mySprite** en kies **Nieuwe variabele...** Typ **held** en klik op **Ok**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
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

## Teken je held

Klik op het **grijze vakje** in het blok. Teken je held, of kies er een bij **Gallerij**. Klik op **Klaar**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
```

**Tip:** laat bovenaan **twee rijtjes leeg**. Dan is je held net iets kleiner dan een tegel. Dat is straks handig bij smalle gangetjes.

## Naar het begin

Klik op ``||scene:Scène||``. Sleep ``||scene:plaats mySprite bovenop||`` **onderaan** in ``||loops:bij opstarten||``. Kies **held**. Typ bij **kolom** een **1** en bij **rij** een **14**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
```

**Waarom 1 en 14?** Kolom 1 is de tweede kolom van links. Rij 14 is net boven de vloer. Daar begint je held, linksonder in de toren.

## De camera loopt mee

Sleep ``||scene:camera volg sprite mySprite||`` **onderaan** in ``||loops:bij opstarten||``. Kies **held**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
```

Nu schuift het scherm mee met je held. 🎥

## Probeer het

Kijk naar de spelcomputer. Staat je held **linksonder** in de toren? Hij kan nog niks: niet lopen en niet vallen.

## 💡 Snelheid en zwaartekracht @showdialog

Alles wat beweegt, heeft een **snelheid**. In je spel heet dat **vx** (opzij) en **vy** (omhoog en omlaag). 🏃

**Zwaartekracht** maakt je **steeds sneller** naar beneden. Dat heet **ay**: de **versnelling**. Bij elke tik komt er wat snelheid naar beneden bij.

Een sprong is dus: je krijgt **snelheid omhoog**, en de zwaartekracht maakt die steeds kleiner. Tot je weer valt!

## Lopen

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``. Kies **held**. Klik op het **plusje** en typ bij **vx** **80** en bij **vy** **0**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
```

**Waarom vy 0?** Omhoog ga je straks door te **springen**, niet door te lopen.

## Zwaartekracht

Sleep ``||sprites:stel mySprite x in op 0||`` uit ``||sprites:Sprites||`` **onderaan** in ``||loops:bij opstarten||``. Kies **held**. Klik op **x** en kies **ay (versnelling y)**. Typ **500**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
```

**Let op:** kies **ay**, met een **a**. Niet **vy**!

## Probeer het

Valt je held op de vloer? Loop met de **pijltjes** naar links en rechts. Loop niet in de **lava**, daar gebeurt nog niks mee. 😉

## 🧩 Nu: springen @showdialog

**Wat:** Druk je op **A**, dan springt je held.

**Waarom:** Zonder springen kom je nooit boven in de toren.

## Als je op A drukt

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een **lege plek** in het werkveld.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## Omhoog!

Sleep ``||sprites:stel mySprite x in op 0||`` **in** het A-blok. Kies **held** en **vy (snelheid y)**. Typ **-200**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    held.vy = -200
})
```

**Waarom min?** Bovenaan het scherm is y **0**. Omhoog is dus **min**. De zwaartekracht trekt je daarna weer naar beneden.

## Probeer het

Druk op de **spatiebalk** (dat is knop **A**). Je springt! Druk nu een paar keer **snel achter elkaar**. Oei: je springt ook **in de lucht**. Zo vlieg je weg. 🚀

## Een vraag

Sleep ``||logic:als waar dan||`` uit ``||logic:Logisch||`` in het A-blok. Zet het **vy**-blok **in** het als-blok.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (true) {
        held.vy = -200
    }
})
```

## Sta je op de grond?

Sleep ``||scene:mySprite botst met muur links||`` uit ``||scene:Scène||`` op **waar**. Kies **held** en klik op **links**. Kies **onderaan**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom)) {
        held.vy = -200
    }
})
```

**Wat staat er nu?** _Als held onderaan een muur raakt._ Dus: als hij **op** iets staat. Alleen dan mag hij springen.

## 💡 Of @showdialog

Bij een **muursprong** zet je je af tegen een **muur**. Dat zie je in echte springspellen. 🧗

Je held mag dus springen als hij **op de grond** staat **of** als hij **tegen een muur** aan zit.

Het blok ``||logic:of||`` zegt **ja** als **één van de twee** klopt. Het maakt niet uit welke.

## Of tegen een muur links

Sleep ``||logic:of||`` uit ``||logic:Logisch||`` naar een lege plek. Sleep het blok **held botst met muur onderaan** in het **linkergat** van of. Zet in het **rechtergat** een nieuw ``||scene:mySprite botst met muur links||`` met **held**. Zet het of-blok in het als-blok.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left)) {
        held.vy = -200
    }
})
```

**Wat staat er nu?** _Als held onderaan een muur raakt **of** links een muur raakt._

## Of tegen een muur rechts

Sleep nog een ``||logic:of||`` naar een lege plek. Zet het **hele** of-blok uit het als-blok in het linkergat. Zet in het rechtergat ``||scene:mySprite botst met muur links||`` met **held**, en kies **rechts**. Zet het nieuwe of-blok in het als-blok.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
```

Nu mag je held springen vanaf de **grond**, een muur **links** en een muur **rechts**.

## Probeer het: klimmen!

Loop naar de **hoge muur** in het midden. Hou het pijltje **naar de muur** ingedrukt en druk steeds op de **spatiebalk** (dat is knop **A**). Klim je omhoog? 🧗

Kom je **boven op** de muur? Klim dan nog hoger, naar de plankjes bovenin.

## 🧩 Nu: lava en levens @showdialog

**Wat:** Val je in de **lava**, dan ben je een **leven** kwijt en begin je opnieuw. Na **3** keer is het game over.

**Waarom:** Zonder gevaar is er niks spannends aan.

## Als je de lava raakt

Sleep ``||scene:op sprite van type Player overlapt op location||`` uit ``||scene:Scène||`` naar een **lege plek**. Klik op het vakje en kies de **lava**.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
})
```

## Terug naar het begin

Klik met de **rechtermuisknop** op ``||scene:plaats held bovenop||`` in ``||loops:bij opstarten||`` en kies **Dupliceren**. Zet de kopie **in** het lava-blok.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
```

Nu staan dezelfde getallen er al in: kolom **1**, rij **14**.

## Drie levens

Sleep ``||info:zet leven op 3||`` uit ``||info:Info||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
```

Linksboven zie je nu drie hartjes. ❤️❤️❤️

## Een leven eraf

Sleep ``||info:verander leven met -1||`` **bovenaan** in het lava-blok, **boven** het plaats-blok.

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
```

Zijn alle levens op? Dan stopt het spel vanzelf.

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **WIN** zodat er **VERLIES** staat. Klik op **GAME OVER!** en typ **Helaas!**

```blocks
scene.setBackgroundColor(9)
tiles.setCurrentTilemap(tilemap`toren`)
let held = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . f f f f f f . . . . .
    . . . . f e e e e e e f . . . .
    . . . . f 2 2 2 2 2 2 f 2 2 . .
    . . . . f d d d d d d f . 2 . .
    . . . . f d f d d f d f . . . .
    . . . . f d d d d d d f . . . .
    . . . . . f f d d f f . . . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . f d 8 8 8 8 8 8 d f . . .
    . . . f f 8 8 8 8 8 8 f f . . .
    . . . . f 8 8 8 8 8 8 f . . . .
    . . . . f 8 8 f f 8 8 f . . . .
    . . . . f f f . . f f f . . . .
    . . . f f f f . . f f f f . . .
    `, SpriteKind.Player)
tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
scene.cameraFollowSprite(held)
controller.moveSprite(held, 80, 0)
held.ay = 500
info.setLife(3)
game.setGameOverMessage(false, "Helaas!")
controller.A.onEvent(ControllerButtonEvent.Pressed, function () {
    if (held.isHittingTile(CollisionDirection.Bottom) || held.isHittingTile(CollisionDirection.Left) || held.isHittingTile(CollisionDirection.Right)) {
        held.vy = -200
    }
})
scene.onOverlapTile(SpriteKind.Player, sprites.dungeon.hazardLava1, function (sprite, location) {
    info.changeLifeBy(-1)
    tiles.placeOnTile(held, tiles.getTileLocation(1, 14))
})
```

**Waarom?** Zonder dit blok zegt je spel **GAME OVER** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Spring over de lava, klim tegen de muur op en kom zo hoog als je kunt! 🏔️

**Tip:** springen = de **spatiebalk** (dat is knop **A**). Klimmen = pijltje naar de muur, en steeds springen.

## Klaar! @showdialog

Je held heeft **zwaartekracht**, kan **springen** en zelfs **tegen muren op klimmen**. Je hebt ook geleerd hoe ``||logic:of||`` werkt. 🌟

In de **volgende les** komen er **liften** in je spel!

🔑 **Geheime code: KLIMREK**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Spring **hoger**: maak van **-200** het getal **-250**.
2. Maak je held **sneller**: zet **vx** op **120**.
3. Open de tegelkaart en teken een **eigen toren**, met lava en hoge muren.

```jres
{
    "transparency16": {
        "data": "hwQQABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
        "mimeType": "image/x-mkcd-f4",
        "tilemapTile": true
    },
    "toren": {
        "id": "toren",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxNDAwMTAwMDAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMTAxMDAwMDAxMDEwMTAxMDAwMDAwMDAwMDAxMDEwMTAxMDAwMDAwMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMTAxMDAwMDAwMDAwMDAwMDEwMTAwMDAwMTAwMDAwMDAwMDAwMDAwMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMDAwMDAwMDAwMDEwMTAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMTAxMDAwMDAxMDEwMDAwMDAwMDAwMDAwMTAwMDAwMDAwMDAwMDAwMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMDAwMDAwMDAwMDAwMDAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAxMDEwMDAwMDAwMTAxMDAwMDAwMDAwMDAwMDEwMTAwMDAwMTAwMDAwMDAwMDAwMDAwMDEwMTAwMDAwMDAwMDAwMDAwMDAwMDAwMDEwMDAwMDAwMDAwMDAwMDAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMDAxMDAwMDAwMDAwMDAwMDAwMTAxMDEwMTAxMDEwMzAzMDMwMTAxMDEwMTAxMDEwMTAxMDEwMTAxMDEyMjIyMjIyMjIyMjIyMjIyMjIyMjAyMDAwMDAwMDAwMDAwMDAwMDIwMDIwMDAwMDAwMDAwMDAwMDAwMjAwMjIwMjIwMjAwMDAyMjIyMDAyMDAyMDAwMDAwMDAwMDAwMDAwMDIwMDIwMDAwMDAwMDIwMDAwMDAwMjAwMjAwMDAyMDAyMjAwMDAwMDAyMDAyMDAwMDAwMDAyMDAwMDAyMDIyMDIwMDAwMDAwMDIwMDAwMDAwMjAwMjIwMDIwMDAwMjAwMDAwMDAyMDAyMDAwMDAwMDAyMDAwMDAwMDIwMDIwMDAwMDAwMDIwMDAyMjAwMjAwMjAwMDAyMDAyMjAwMDAwMDAyMDAyMDAwMDAwMDAyMDAwMDAwMDIwMDIwMDAwMDAwMDIwMDAwMDAwMjAyMjIyMDIwMDIyMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.builtin.brick",
            "sprites.dungeon.doorLockedNorth",
            "sprites.dungeon.hazardLava1"
        ],
        "displayName": "toren"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
