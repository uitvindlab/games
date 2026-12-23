# Les 20: Racewagen

## Welkom! @showdialog

Hoi! Vandaag maak je een **racespel**. 🏎️

Je kijkt **van boven** op een racebaan. Je stuurt je auto met de **pijltjes**. Hoe langer je doorrijdt, hoe **sneller** je gaat. Maar bots je tegen de kant? Dan ben je je **vaart kwijt**!

In de volgende les komen er **rondjes** en een **stopwatch** bij.

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: de racebaan @showdialog

**Wat:** Je zet een **tegelkaart** neer met een racebaan.

**Waarom:** Het **gras** naast de baan is een **muur**. Daar kan je auto niet doorheen.

## De racebaan

Klik op ``||scene:Scène||``. Sleep ``||scene:zet tegelkaart op||`` **in** ``||loops:bij opstarten||``. Klik op het **grijze vakje**, kies bij **Mijn materialen** de kaart **circuit** en klik op **Klaar**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
```

Zie je links de **witte streep**? Dat is de **finish**. Die heb je in de volgende les nodig.

## Maak een sprite

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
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

## Een doosje voor de auto

Klik op het pijltje bij **mySprite** en kies **Nieuwe variabele...** Typ **auto** en klik op **Ok**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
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

## Teken een auto

Klik op het **grijze vakje** en teken een raceauto **van boven**, met de neus naar **rechts**. Klik op **Klaar**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
```

**Tip:** maak de auto **niet te groot**. Laat aan alle kanten een paar rijtjes leeg. Dan past hij goed door de bochten.

## Naar de start

Klik op ``||scene:Scène||``. Sleep ``||scene:plaats mySprite bovenop||`` **onderaan** in ``||loops:bij opstarten||``. Kies **auto**. Typ bij kolom **3** en bij rij **1**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
```

**Weet je nog?** Je telt kolommen van links en rijen van boven, en je begint bij **0**.

## De camera rijdt mee

Sleep ``||scene:camera volg sprite mySprite||`` **onderaan** in ``||loops:bij opstarten||``. Kies **auto**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
```

## 💡 Een variabele voor de snelheid @showdialog

De snelheid van je auto **verandert** tijdens het spel. Eerst langzaam, dan steeds sneller. En na een botsing weer langzaam. 🐢🐇

Iets wat verandert, stop je in een **variabele**: een doosje met een getal. Jouw doosje heet **snelheid**.

## Een doosje voor de snelheid

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Typ **snelheid** en klik op **Ok**. Sleep ``||variables:stel snelheid in op 0||`` **onderaan** in ``||loops:bij opstarten||``. Typ **50**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
```

## 🧩 Nu: rijden @showdialog

**Wat:** Je auto rijdt met de **pijltjes**, zo snel als er in **snelheid** staat.

**Waarom:** Het besturings-blok moet **steeds opnieuw** horen hoe snel je bent. Daarom zet je het in ``||game:bij spel update||``. Dat blok doet het heel vaak per seconde.

## Steeds opnieuw

Klik op ``||game:Spel||``. Sleep ``||game:bij spel update||`` naar een **lege plek**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
})
```

## Sturen

Sleep ``||controller:verplaats mySprite met knoppen||`` uit ``||controller:Controller||`` **in** ``||game:bij spel update||``. Kies **auto**. Klik op het **plusje**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, 100, 100)
})
```

Nu zie je **vx** en **vy**: de snelheid opzij en de snelheid omhoog en omlaag.

## Zo snel als snelheid

Sleep ``||variables:snelheid||`` uit ``||variables:Variabelen||`` op de **100** bij **vx**. Sleep nog een ``||variables:snelheid||`` op de **100** bij **vy**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
```

**Wat staat er nu?** _Verplaats auto met knoppen, zo snel als er in het doosje snelheid staat._

## Probeer het

Rij met de **pijltjes** over de baan. Kun je de **bochten** nemen? Rij eens tegen het **gras**: daar kom je niet doorheen. 🌱

## 🧩 Nu: gas geven @showdialog

**Wat:** Elke halve seconde gaat je auto een beetje **sneller**, tot **150**.

**Waarom:** Zo voelt het als een echte race. Hoe langer je goed rijdt, hoe harder je gaat! 🏁

## Elke halve seconde

Sleep ``||game:bij spel update elke 500 ms||`` naar een **lege plek**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
})
```

**500 ms** is een **halve seconde**.

## Een vraag

Sleep ``||logic:als waar dan||`` **in** het nieuwe blok.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (true) {
    }
})
```

## Nog niet te snel?

Sleep ``||logic:0 = 0||`` op **waar**. Klik op **=** en kies **<**. Sleep ``||variables:snelheid||`` in het **linkergat**. Typ rechts **150**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
    }
})
```

**Wat staat er nu?** _Als snelheid kleiner is dan 150._ Zo wordt je auto niet **oneindig** snel.

## Gas!

Sleep ``||variables:verander snelheid met 1||`` **in** het als-blok. Typ **10**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
```

Elke halve seconde komt er **10** bij: 50, 60, 70... tot 150.

## Probeer het

Rij een rondje. Merk je dat je auto steeds **sneller** gaat? Pas op in de bochten! 🏎️💨

## 💡 Botsen kost vaart @showdialog

In een echte race ben je na een botsing je **vaart kwijt**. 💥

Je spel heeft een blok dat merkt wanneer je **tegen een muur** botst. Het gras is een muur, weet je nog?

## Als je tegen het gras botst

Klik op ``||scene:Scène||``. Sleep ``||scene:op sprite van type Player botst tegen muur op location||`` naar een **lege plek**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
})
```

## Je vaart kwijt

Sleep ``||variables:stel snelheid in op 0||`` **in** het nieuwe blok. Typ **30**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
```

Na een botsing rij je weer **langzaam**, en moet je opnieuw vaart maken.

## Probeer het

Rij een rondje, **zonder** de kant te raken. Lukt dat? Bots je wel, dan voel je meteen dat je langzamer gaat. 🐌

## 🧩 Nu: de auto kijkt de goede kant op @showdialog

**Wat:** Druk je op een pijltje, dan krijgt je auto een plaatje dat **die kant op** kijkt.

**Waarom:** Nu rijdt je auto soms **achteruit** of **zijwaarts**. Dat ziet er gek uit!

## Naar rechts

Klik op ``||controller:Controller||``. Sleep ``||controller:op A knop ingedrukt||`` naar een lege plek. Klik op **A** en kies **rechts**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
})
```

## Plaatje naar rechts

Sleep ``||sprites:zet mySprite afbeelding op||`` uit ``||sprites:Sprites||`` **in** het rechts-blok. Kies **auto**. Klik op het vakje en teken je auto weer met de neus naar **rechts**.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
```

**Tip:** in de tekenaar zit bovenaan **Mijn materialen**. Daar staat je auto al. Kies hem, dan hoef je niet opnieuw te tekenen.

## Naar links

Dupliceer het rechts-blok. Klik in de kopie op **rechts** en kies **links**. Open het plaatje en klik op de knop **horizontaal spiegelen**. Nu kijkt de auto naar links.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
```

**Let op:** de kopie is eerst **grijs**. Er mag maar één blok voor **rechts** zijn. Kies je **links**, dan doet hij het wel.

## Naar boven

Dupliceer het blok nog een keer. Kies **omhoog**. Open het plaatje en **draai** het, zodat de neus naar **boven** wijst.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
```

## Naar beneden

Dupliceer het blok nog een keer. Kies **omlaag**. Draai het plaatje, zodat de neus naar **beneden** wijst.

```blocks
tiles.setCurrentTilemap(tilemap`circuit`)
let auto = sprites.create(img`
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . f f . . . . . . f f . . .
    . . f f f f . . . . f f f f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
    . f 2 2 2 2 f f 2 2 2 2 2 f . .
    . . f 2 2 2 2 2 2 2 2 2 2 f . .
    . . f f f f . . . . f f f f . .
    . . . f f . . . . . . f f . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    . . . . . . . . . . . . . . . .
    `, SpriteKind.Player)
tiles.placeOnTile(auto, tiles.getTileLocation(3, 1))
scene.cameraFollowSprite(auto)
let snelheid = 50
game.onUpdate(function () {
    controller.moveSprite(auto, snelheid, snelheid)
})
game.onUpdateInterval(500, function () {
    if (snelheid < 150) {
        snelheid += 10
    }
})
scene.onHitWall(SpriteKind.Player, function (sprite, location) {
    snelheid = 30
})
controller.right.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 f 9 9 f 2 2 2 2 f 5 .
        . f 2 2 2 2 f f 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.left.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . f f . . . . . . f f . . .
        . . f f f f . . . . f f f f . .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . 5 f 2 2 2 2 f 9 9 f 2 2 2 f .
        . . f 2 2 2 2 2 f f 2 2 2 2 f .
        . . f 2 2 2 2 2 2 2 2 2 2 f . .
        . . f f f f . . . . f f f f . .
        . . . f f . . . . . . f f . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.up.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . f f f f f f f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . . . . f f f f . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
controller.down.onEvent(ControllerButtonEvent.Pressed, function () {
    auto.setImage(img`
        . . . . . . . . . . . . . . . .
        . . . . . f f f f . . . . . . .
        . . . f f 2 2 2 2 f f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f 2 2 f f 2 2 f . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 f 9 9 f 2 . . . . . .
        . . . . 2 2 f f 2 2 . . . . . .
        . . . . 2 2 2 2 2 2 . . . . . .
        . . . f 2 2 2 2 2 2 f . . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . f f 2 2 2 2 2 2 f f . . . .
        . . . f f f f f f f f . . . . .
        . . . . . . 5 5 . . . . . . . .
        . . . . . . . . . . . . . . . .
        `)
})
```

## Race!

Klik op het **rondje met het pijltje** en rij een paar rondjes. Kijkt je auto steeds de goede kant op? Hoe snel durf jij door de **haarspeldbocht**? 🏁

## Klaar! @showdialog

Je hebt een **racespel** gemaakt! Je auto rijdt met een **snelheid uit een variabele**, geeft gas en verliest vaart als hij botst. 🌟

In de **volgende les** tel je **rondjes** en meet je je **rondetijd**.

🔑 **Geheime code: RACEBAAN**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak de **topsnelheid** hoger: verander **150** in **200**. Kun je de bochten nog halen?
2. Laat een botsing **meer** pijn doen: zet de snelheid na een botsing op **10**.
3. Open de tegelkaart en maak je **eigen circuit**. Laat de finish wel staan!

```jres
{
    "transparency16": {
        "data": "hwQQABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
        "mimeType": "image/x-mkcd-f4",
        "tilemapTile": true
    },
    "circuit": {
        "id": "circuit",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAxNjAwMGYwMDAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDMwMzA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwNDA0MDQwMzAzMDQwNDAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDQwNDAzMDMwNDA0MDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwNDA0MDMwMzA0MDQwMzAzMDMwMzA0MDQwNDA0MDQwNDAzMDMwMzAzMDMwMzA0MDQwMzAzMDQwNDAzMDMwMzAzMDQwNDA0MDQwNDA0MDMwMzAzMDMwMzAzMDQwNDAzMDMwMjAyMDMwMzAzMDMwNDA0MDMwMzA0MDQwMzAzMDMwMzAzMDMwMTAxMDMwMzA0MDQwMzAzMDMwMzA0MDQwMzAzMDQwNDAzMDMwMzAzMDMwMzA0MDQwMzAzMDQwNDAzMDMwMzAzMDQwNDAzMDMwNDA0MDMwMzAzMDMwMzAzMDQwNDAzMDMwNDA0MDMwMzAzMDMwNDA0MDMwMzA0MDQwMzAzMDMwMzAzMDMwNDA0MDMwMzA0MDQwMzAzMDMwMzA0MDQwMzAzMDQwNDAzMDMwMzAzMDMwMzA0MDQwMzAzMDQwNDA0MDQwNDA0MDQwNDAzMDMwNDA0MDQwNDA0MDQwNDA0MDQwNDAzMDMwNDA0MDQwNDA0MDQwNDA0MDMwMzA0MDQwNDA0MDQwNDA0MDQwNDA0MDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzAzMDMwMzIyMjIyMjIyMjIyMjIyMjIyMjIyMjIwMjAwMDAwMDAwMDAwMDAwMDAwMDIwMDIwMDAwMDAwMDAwMDAwMDAwMDAyMDAyMjAyMjIyMjIyMjIyMjIyMjAyMjAwMjIwMjIyMjIyMjIyMjIyMjIwMjIwMDIyMDIyMDIwMDAwMjAyMjIyMDIyMDAyMjAyMjAyMDAwMDIwMjIyMjAyMjAwMjIwMjIwMjIwMDIyMDIyMjIwMjIwMDIyMDIyMDIyMDAyMjAyMjIyMDIyMDAyMjAyMjAyMjAwMjIwMjIyMjAyMjAwMjIwMjIwMjIwMDIyMDIyMjIwMjIwMDIyMDIyMDIyMDAyMjAyMjIyMDIyMDAyMDAwMDAwMjAwMjAwMDAwMDAwMjAwMjAwMDAwMDIwMDIwMDAwMDAwMDIwMjIyMjIyMjIyMjIyMjIyMjIyMjIyMg==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.dungeon.floorDark2",
            "sprites.dungeon.floorLight2",
            "sprites.castle.tileGrass1",
            "sprites.dungeon.darkGroundCenter"
        ],
        "displayName": "circuit"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
