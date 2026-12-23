# Les 41: Memory

## Welkom! @showdialog

Hoi! Vandaag maak je het spel **Memory**. 🃏

Op tafel liggen **6 kaarten**, met de plaatjes naar beneden. Draai er **twee** om. Zijn ze **hetzelfde**? Dan heb je een **paar**!

Zijn ze niet hetzelfde, dan draaien ze weer terug. Onthoud goed waar alles ligt! 🧠

## Zo werkt een les @showdialog

Bovenaan staat steeds **één opdracht**. Doe die, en ga dan naar de volgende stap.

Rechtsonder zie je een **spelcomputer op het scherm**. Die speelt meteen jouw spel. Zo kun je alles uitproberen.

Weet je het even niet? Klik op het **lampje** onder de opdracht. Dan zie je welke blokjes je nodig hebt. 💡

In het werkveld staat al het blok ``||loops:bij opstarten||``. Wat daarin staat, gebeurt **één keer**, als het spel begint.

## 🧩 Nu: een tafel @showdialog

**Wat:** Je zet een **tegelkaart** neer: een tafel met **6 oranje plekken** voor de kaarten.

**Waarom:** Daar komen straks de kaarten te liggen.

## 💡 Wat is een tegelkaart? @showdialog

Een **tegelkaart** is een speelveld van **vierkante tegels**, net als een vloer met tegels. 🟩

Elke tegel kan iets anders zijn. Op deze kaart is bijna alles **tafel**, en er zijn **6 oranje tegels**: dat zijn de lege plekken voor de kaarten.

## Een tegelkaart

Klik op ``||scene:Scène||``. Sleep ``||scene:zet tegelkaart op||`` **in** ``||loops:bij opstarten||``.

```blocks
tiles.setCurrentTilemap(tilemap`tafel`)
```

In de tip zie je al een kaart in het blok. Die kies je in de volgende stap.

## Kies de tafel

Klik op het **grijze vakje** in het blok. Klik bovenaan op **Mijn materialen** en kies de kaart **tafel**. Klik daarna op **Klaar**.

```blocks
tiles.setCurrentTilemap(tilemap`tafel`)
```

Zie je de **6 oranje tegels** op de spelcomputer? Daar komen de kaarten.

## 🧩 Nu: twee appelkaarten @showdialog

**Wat:** Je maakt **twee** kaarten met een appel. Ze komen op een **willekeurige** oranje plek.

**Waarom:** Bij Memory zoek je **paren**: twee kaarten die hetzelfde zijn. En elk spel liggen ze ergens anders!

## 💡 Iets vaker doen @showdialog

Je wilt **twee** appelkaarten. Je kunt alles twee keer bouwen. Maar het kan slimmer!

Het blok ``||loops:4 keer herhalen||`` doet wat erin staat **een paar keer**. Net als twee keer je tanden poetsen: één opdracht, twee keer doen. 🪥

## Twee keer

Klik op ``||loops:Lussen||``. Sleep ``||loops:4 keer herhalen||`` **onderaan** in ``||loops:bij opstarten||``. Klik op de **4** en typ **2**.

```blocks
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
	
}
```

## Maak een kaart

Klik op ``||sprites:Sprites||``. Sleep ``||variables:stel mySprite in op maak soort sprite||`` **in** het blok ``||loops:2 keer herhalen||``.

```blocks
let mySprite: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    mySprite = sprites.create(img`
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
}
```

## Een doosje voor de kaart

Klik op het pijltje bij **mySprite** en kies **Nieuwe variabele...** Typ **kaart** en klik op **Ok**. Klik daarna op **Player** en kies **Food**.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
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
}
```

**Waarom Food?** Zo weet de computer: dit is een **kaart**. Je speler (de hand) is straks soort **Player**.

## Teken een appelkaart

Klik op het **grijze vakje** in het kaart-blok. Teken een **kaart**: kleur het **hele vakje** wit, met een rand en een **appel** in het midden. Klik op **Klaar**. 🍏

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
}
```

**Belangrijk:** kleur echt het **hele vakje**. Dan ligt de kaart straks precies over de tegel heen.

## Op een oranje plek

Klik op ``||scene:Scène||``. Sleep ``||scene:plaats mySprite bovenop willekeurige||`` **onder** het kaart-blok, in de herhaal-lus. Kies **kaart**. Klik op het vakje en kies de **oranje** tegel.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
}
```

**Tip:** de oranje tegel zit in **Mijn materialen**, omdat hij al in je tafel zit.

## Probeer het

Zie je **twee appelkaarten** op de tafel? Klik een paar keer op het **rondje met het pijltje** onder het scherm. Liggen ze steeds ergens anders? 🎲

Soms liggen ze allebei op **dezelfde** plek! Dan zie je er maar één. Dat lossen we op.

## 💡 Plek bezet @showdialog

Liggen er twee kaarten op dezelfde plek? Dan kun je er een niet vinden. 🙈

Daarom maak je de tegel **onder** een kaart **blauwgroen**. Die plek is dan **bezet**. De volgende kaart kiest alleen nog uit de **oranje** plekken.

En de blauwgroene tegel lijkt op de **achterkant** van een kaart. Handig!

## Maak de plek bezet

Sleep ``||scene:zet op tegelkaar kolom rij||`` uit ``||scene:Scène||`` **onderaan** in de herhaal-lus. Klik op het **eerste vakje** en kies de **blauwgroene** tegel uit **Mijn materialen**.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(tiles.getTileLocation(0, 0), sprites.dungeon.buttonTeal)
}
```

Dit blok legt een tegel op een plek in je tegelkaart. Op welke plek? Dat zeg je in de volgende stap.

## Op de plek van de kaart

Sleep ``||scene:tegelkaart locatie van mySprite||`` uit ``||scene:Scène||`` op ``||scene:tegelkaar kolom 0 rij 0||``. Kies **kaart**.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
}
```

Nu wordt de plek **onder de kaart** blauwgroen. Daar kiest de volgende kaart niet meer.

## 💡 Onzichtbaar @showdialog

Bij Memory liggen de kaarten **omgekeerd**. Je ziet alleen de **achterkant**. 🃏

Daarom maak je de kaart **onzichtbaar**. Dan zie je alleen de blauwgroene tegel eronder: de achterkant! Straks maak je een kaart **zichtbaar** als je hem omdraait.

## Omgekeerd

Klik op ``||sprites:Sprites||``. Sleep ``||sprites:stel mySprite in op automatisch vernietigen UIT||`` **onderaan** in de herhaal-lus. Kies **kaart**. Klik op **automatisch vernietigen** en kies **onzichtbaar**. Zet **UIT** op **AAN**.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
```

Je ziet nu twee **blauwgroene** tegels. Daaronder liggen de appels, onzichtbaar. 🤫

## Sterkaarten

Klik met de **rechter muisknop** op ``||loops:2 keer herhalen||`` en kies **Dupliceren**. Zet de kopie **onderaan** in ``||loops:bij opstarten||``. Klik op het plaatje in de kopie en teken een **ster** in plaats van de appel. ⭐

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
```

**Dupliceren** kopieert de lus met alles erin. Handig!

## Hartkaarten

Dupliceer de lus nog een keer. Zet hem **onderaan**, en teken een **hart** in plaats van de ster. ❤️

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
```

Nu liggen er **6 kaarten**: 2 appels, 2 sterren en 2 harten. Je ziet alleen de achterkant. 🃏🃏🃏

## 🧩 Nu: een hand @showdialog

**Wat:** Je maakt een **hand** die je met de **pijltjes** over de tafel beweegt.

**Waarom:** Met de hand wijs je straks een kaart aan, en draai je hem om met **A**.

## Een hand

Sleep nog een ``||variables:stel mySprite in op maak soort sprite||`` **onderaan** in ``||loops:bij opstarten||``. Klik op het vakje en teken een **wijzende hand** of een **pijltje**. Klik op **Klaar**.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
```

**Tip:** maak de hand **klein**. Dan wijs je precies één kaart aan.

## Bewegen met de pijltjes

Klik op ``||controller:Controller||``. Sleep ``||controller:verplaats mySprite met knoppen||`` **onderaan** in ``||loops:bij opstarten||``.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
```

## 🧩 Nu: omdraaien @showdialog

**Wat:** Wijst je hand een kaart aan en druk je op **A**? Dan draait de kaart om.

**Waarom:** Zo kijk je welk plaatje eronder ligt.

Als twee sprites elkaar raken, heet dat **overlappen**. Je hand is soort **Player**. Een kaart is soort **Food**.

## Als de hand een kaart raakt

Sleep ``||sprites:op sprite van type Player overlapt met otherSprite van type Player||`` uit ``||sprites:Sprites||`` naar een **lege plek**. Kies bij het **tweede** pijltje **Food**.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
})
```

**otherSprite** is de **andere** sprite: de kaart die je hand aanwijst.

## Alleen met A

Sleep ``||logic:als waar dan||`` uit ``||logic:Logisch||`` **in** het overlap-blok. Sleep ``||controller:als A knop ingedrukt||`` uit ``||controller:Controller||`` op het woord **waar**.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
    	
    }
})
```

**Wat staat er nu?** _Als de hand een kaart raakt, en A is ingedrukt._ Zo draai je alleen een kaart om als **jij** dat wilt.

## Draai de kaart om

Sleep ``||sprites:stel mySprite in op automatisch vernietigen UIT||`` **in** het blok ``||logic:als dan||``. Kies **onzichtbaar** en laat het op **UIT** staan. Sleep **otherSprite** uit de bovenkant van het overlap-blok op **mySprite**.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
    }
})
```

**Onzichtbaar UIT** betekent: je **ziet** de kaart weer. Hij is omgedraaid!

## 💡 Een open kaart @showdialog

Een kaart die open ligt, moet je niet nog een keer kunnen omdraaien. 🙅

Daarom geef je een open kaart een **andere soort**: **Projectile**. De hand reageert alleen op soort **Food**, dus een open kaart doet niet meer mee.

## Kaart ligt open

Sleep ``||sprites:stel mySprite in op soort Player||`` **onder** het onzichtbaar-blok. Sleep **otherSprite** op **mySprite**, en kies **Projectile**.

```blocks
let kaart: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
    }
})
```

**Probeer het:** beweeg de hand naar een kaart met de **pijltjes**. Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. Draait de kaart om? Je kunt nu nog **alle** kaarten omdraaien. Bij Memory mag je er maar **twee** tegelijk!

## 🧩 Nu: tellen tot twee @showdialog

**Wat:** De computer **telt** hoeveel kaarten je hebt omgedraaid. De eerste onthoudt hij als **eerste**, de tweede als **tweede**.

**Waarom:** Na twee kaarten kijkt de computer: zijn ze **hetzelfde**?

## Tellen

Klik op ``||variables:Variabelen||`` en dan op **Maak een variabele...** Typ **omgedraaid** en klik op **Ok**. Sleep ``||variables:verander omgedraaid met 1||`` **onderaan** in het blok ``||logic:als dan||``.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
    }
})
```

Bij elke kaart die je omdraait, komt er **1** bij.

## De eerste of de tweede?

Sleep ``||logic:als waar dan anders||`` uit ``||logic:Logisch||`` **onder** het blok ``||variables:verander omgedraaid met 1||``. Zet op **waar** een ``||logic:0 = 0||``. Sleep ``||variables:omgedraaid||`` op de eerste 0, en typ **1** op de tweede.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
        } else {
        }
    }
})
```

**Tip:** heb je ``||logic:als waar dan||`` zonder **anders**? Klik op het **plusje** onderaan het blok.

## Onthoud de eerste

Maak een variabele **eerste**. Sleep ``||variables:stel eerste in op 0||`` **in** het **dan**-deel. Sleep **otherSprite** op de **0**.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
        }
    }
})
```

Nu onthoudt de computer: deze kaart was de **eerste**.

## Onthoud de tweede

Maak een variabele **tweede**. Sleep ``||variables:stel tweede in op 0||`` **in** het **anders**-deel. Sleep **otherSprite** op de **0**.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
        }
    }
})
```

## 💡 Zijn ze hetzelfde? @showdialog

Nu heb je twee kaarten open. Zijn het **twee appels**? Of een **appel en een ster**? 🍏⭐

De computer kan twee **plaatjes vergelijken**. Is het plaatje van **eerste** gelijk aan het plaatje van **tweede**? Dan is het een **paar**!

## Vergelijk de plaatjes

Sleep nog een ``||logic:als waar dan anders||`` **onder** ``||variables:stel tweede in op||``. Klik op ``||advanced:Geavanceerd||`` en dan op ``||images:Plaatjes||``. Sleep ``||images:picture is equal to image||`` op het woord **waar**. Sleep ``||sprites:mySprite afbeelding||`` uit ``||sprites:Sprites||`` op **picture** en kies **eerste**. Sleep er nog een op het **vakje** en kies **tweede**.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
            } else {
            }
        }
    }
})
```

**is equal to image** is Engels voor: **is hetzelfde als het plaatje**.

## Een paar!

Sleep ``||info:verander score met 1||`` uit ``||info:Info||`` in het **dan**-deel van het vergelijk-blok.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
                info.changeScoreBy(1)
            } else {
            }
        }
    }
})
```

Elk paar dat je vindt, is een **punt**. 🏆

## 💡 Geen paar @showdialog

Zijn de twee kaarten **niet** hetzelfde? Dan draaien ze weer **om**. Maar niet meteen! Eerst krijg je **1 seconde** om goed te kijken. 👀

## Even kijken

Sleep ``||loops:pauzeer 100 ms||`` uit ``||loops:Lussen||`` in het **anders**-deel van het vergelijk-blok. Typ **1000**.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
                info.changeScoreBy(1)
            } else {
                pause(1000)
            }
        }
    }
})
```

**1000 ms** is **1 seconde**.

## Draai de eerste terug

Zet onder de pauze een ``||sprites:stel mySprite in op automatisch vernietigen UIT||`` met **eerste**, **onzichtbaar** en **AAN**. Zet daaronder ``||sprites:stel mySprite in op soort Player||`` met **eerste** en **Food**.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
                info.changeScoreBy(1)
            } else {
                pause(1000)
                eerste.setFlag(SpriteFlag.Invisible, true)
                eerste.setKind(SpriteKind.Food)
            }
        }
    }
})
```

Nu is de eerste kaart weer **dicht**, en doet hij weer mee.

## Draai de tweede terug

Doe hetzelfde voor **tweede**. **Tip:** dupliceer de twee blokken van de vorige stap, en kies **tweede**.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
                info.changeScoreBy(1)
            } else {
                pause(1000)
                eerste.setFlag(SpriteFlag.Invisible, true)
                eerste.setKind(SpriteKind.Food)
                tweede.setFlag(SpriteFlag.Invisible, true)
                tweede.setKind(SpriteKind.Food)
            }
        }
    }
})
```

## Opnieuw tellen

Sleep ``||variables:stel omgedraaid in op 0||`` **onderaan** in het **anders**-deel van het blok ``||logic:als omgedraaid = 1||``. Laat de **0** staan.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed()) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
                info.changeScoreBy(1)
            } else {
                pause(1000)
                eerste.setFlag(SpriteFlag.Invisible, true)
                eerste.setKind(SpriteKind.Food)
                tweede.setFlag(SpriteFlag.Invisible, true)
                tweede.setKind(SpriteKind.Food)
            }
            omgedraaid = 0
        }
    }
})
```

Na twee kaarten begint het tellen weer bij **0**. Dan kun je een nieuw paar proberen.

## Probeer het

Draai twee kaarten om. Zijn ze **hetzelfde**? Dan krijg je een punt en blijven ze open. Zijn ze **niet** hetzelfde? Dan draaien ze na een seconde terug. 🃏

## 💡 Niet te snel! @showdialog

Wat gebeurt er als je in die ene seconde **nog een kaart** omdraait? Dan raakt de computer in de war! 😵

Daarom zeg je: je mag alleen een kaart omdraaien als **A** is ingedrukt **en** er nog **geen twee** kaarten open liggen.

## A en minder dan twee

Sleep ``||logic:en||`` uit ``||logic:Logisch||`` op een lege plek. Sleep ``||controller:als A knop ingedrukt||`` van het bovenste ``||logic:als||``-blok naar het **eerste** gat van ``||logic:en||``. Zet in het **tweede** gat een ``||logic:0 < 0||`` met **omgedraaid** en **2**. Sleep het ``||logic:en||``-blok dan terug op de lege plek bovenaan.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed() && omgedraaid < 2) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
                info.changeScoreBy(1)
            } else {
                pause(1000)
                eerste.setFlag(SpriteFlag.Invisible, true)
                eerste.setKind(SpriteKind.Food)
                tweede.setFlag(SpriteFlag.Invisible, true)
                tweede.setKind(SpriteKind.Food)
            }
            omgedraaid = 0
        }
    }
})
```

**Wat staat er nu?** _Als A is ingedrukt **en** omgedraaid kleiner is dan 2._

## 🧩 Nu: gewonnen! @showdialog

**Wat:** Heb je alle **3 paren** gevonden? Dan heb je **gewonnen**!

**Waarom:** Elk spel moet een einde hebben. 🏁

## Bij 3 punten

Klik op ``||info:Info||``. Sleep ``||info:op score 100||`` naar een **lege plek**. Typ **3**.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed() && omgedraaid < 2) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
                info.changeScoreBy(1)
            } else {
                pause(1000)
                eerste.setFlag(SpriteFlag.Invisible, true)
                eerste.setKind(SpriteKind.Food)
                tweede.setFlag(SpriteFlag.Invisible, true)
                tweede.setKind(SpriteKind.Food)
            }
            omgedraaid = 0
        }
    }
})
info.onScore(3, function () {
})
```

Dit blok wacht tot je score **3** is. Dan heb je alle drie de paren.

## Gewonnen

Sleep ``||game:game over WIN||`` uit ``||game:Spel||`` **in** het blok ``||info:op score 3||``.

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed() && omgedraaid < 2) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
                info.changeScoreBy(1)
            } else {
                pause(1000)
                eerste.setFlag(SpriteFlag.Invisible, true)
                eerste.setKind(SpriteKind.Food)
                tweede.setFlag(SpriteFlag.Invisible, true)
                tweede.setKind(SpriteKind.Food)
            }
            omgedraaid = 0
        }
    }
})
info.onScore(3, function () {
    game.gameOver(true)
})
```

## Jouw eigen tekst

Klik op ``||game:Spel||``. Sleep ``||game:gebruik bericht GAME OVER! voor WIN||`` **onderaan** in ``||loops:bij opstarten||``. Klik op **GAME OVER!** en typ **Gewonnen!**

```blocks
let kaart: Sprite = null
let omgedraaid = 0
let eerste: Sprite = null
let tweede: Sprite = null
tiles.setCurrentTilemap(tilemap`tafel`)
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 e e 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 e 7 7 1 1 1 1 b
        b 1 1 1 1 7 7 7 e 7 7 7 1 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 1 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 7 7 7 7 7 7 7 7 7 7 1 1 b
        b 1 1 1 7 7 7 7 7 7 7 7 1 1 1 b
        b 1 1 1 1 7 7 7 7 7 7 1 1 1 1 b
        b 1 1 1 1 1 7 1 1 7 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 5 5 1 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 1 1 1 1 5 5 5 5 1 1 1 1 1 b
        b 1 5 5 5 5 5 5 5 5 5 5 5 5 1 b
        b 1 1 5 5 5 5 5 5 5 5 5 5 1 1 b
        b 1 1 1 5 5 5 5 5 5 5 5 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 1 5 5 5 5 5 5 1 1 1 1 b
        b 1 1 1 5 5 5 1 1 5 5 5 1 1 1 b
        b 1 1 1 5 5 1 1 1 1 5 5 1 1 1 b
        b 1 1 5 5 1 1 1 1 1 1 5 5 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
for (let index = 0; index < 2; index++) {
    kaart = sprites.create(img`
        b b b b b b b b b b b b b b b b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 2 2 2 1 1 1 1 2 2 2 1 1 b
        b 1 2 2 2 2 2 1 1 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 1 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 2 2 2 2 2 2 2 2 2 2 2 2 1 b
        b 1 1 2 2 2 2 2 2 2 2 2 2 1 1 b
        b 1 1 1 2 2 2 2 2 2 2 2 1 1 1 b
        b 1 1 1 1 2 2 2 2 2 2 1 1 1 1 b
        b 1 1 1 1 1 2 2 2 2 1 1 1 1 1 b
        b 1 1 1 1 1 1 2 2 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b 1 1 1 1 1 1 1 1 1 1 1 1 1 1 b
        b b b b b b b b b b b b b b b b
        `, SpriteKind.Food)
    tiles.placeOnRandomTile(kaart, sprites.dungeon.buttonOrange)
    tiles.setTileAt(kaart.tilemapLocation(), sprites.dungeon.buttonTeal)
    kaart.setFlag(SpriteFlag.Invisible, true)
}
let mySprite = sprites.create(img`
    f . . . . . . .
    f f . . . . . .
    f 1 f . . . . .
    f 1 1 f . . . .
    f 1 1 1 f . . .
    f 1 1 1 1 f . .
    f 1 1 1 1 1 f .
    f 1 1 f f f f .
    f f . f 1 f . .
    f . . f 1 f . .
    . . . . f f . .
    `, SpriteKind.Player)
controller.moveSprite(mySprite)
game.setGameOverMessage(true, "Gewonnen!")
sprites.onOverlap(SpriteKind.Player, SpriteKind.Food, function (sprite, otherSprite) {
    if (controller.A.isPressed() && omgedraaid < 2) {
        otherSprite.setFlag(SpriteFlag.Invisible, false)
        otherSprite.setKind(SpriteKind.Projectile)
        omgedraaid += 1
        if (omgedraaid == 1) {
            eerste = otherSprite
        } else {
            tweede = otherSprite
            if (eerste.image.equals(tweede.image)) {
                info.changeScoreBy(1)
            } else {
                pause(1000)
                eerste.setFlag(SpriteFlag.Invisible, true)
                eerste.setKind(SpriteKind.Food)
                tweede.setFlag(SpriteFlag.Invisible, true)
                tweede.setKind(SpriteKind.Food)
            }
            omgedraaid = 0
        }
    }
})
info.onScore(3, function () {
    game.gameOver(true)
})
```

**Waarom?** Zonder dit blok zegt je spel **YOU WIN!** in het Engels. Maar het is jouw spel, dus jij kiest de tekst! ✏️

Onder je tekst staat je **Score**, en bij een record **New Best Score!** (Engels voor: nieuwe beste score). Die woorden kun je niet veranderen.

## Speel!

Klik op het **rondje met het pijltje** onder het scherm. Wijs een kaart aan met de **pijltjes**. Druk op de **spatiebalk**. Dat is knop **A**. Je kunt ook op de knop **A** van de spelcomputer klikken. 🃏

Vind jij alle paren? Hoe sneller, hoe beter!

## Klaar! @showdialog

Gevonden! Je hebt een **herhaal-lus** gebruikt, een **teller**, en de computer laten **vergelijken**. 🌟

🔑 **Geheime code: TWEELING**. Typ hem op de lessenpagina bij deze les. Dan krijgt de les een vinkje en verdien je badges!

**Uitdagingen:**

1. Maak een **vierde paar**. Zet er in de tegelkaart twee **oranje** tegels bij, en zet de score bij ``||info:op score||`` op **4**.
2. Laat je spel een **geluid** maken bij een paar. Zoek ``||music:play sound in background||`` in ``||music:Muziek||``.
3. Zet er een **klok** bij: ``||info:start aftellen 10 (s)||``. Vind jij alle paren in **30 seconden**?

```jres
{
    "transparency16": {
        "data": "hwQQABAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA==",
        "mimeType": "image/x-mkcd-f4",
        "tilemapTile": true
    },
    "tafel": {
        "id": "tafel",
        "mimeType": "application/mkcd-tilemap",
        "data": "MTAwYTAwMDgwMDAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDMwMjAzMDIwMzAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAzMDIwMzAyMDMwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMjAyMDIwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMA==",
        "tileset": [
            "myTiles.transparency16",
            "sprites.dungeon.buttonTeal",
            "sprites.dungeon.floorDark2",
            "sprites.dungeon.buttonOrange"
        ],
        "displayName": "tafel"
    },
    "*": {
        "mimeType": "image/x-mkcd-f4",
        "dataEncoding": "base64",
        "namespace": "myTiles"
    }
}
```
