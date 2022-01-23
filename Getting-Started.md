This will be a simple tutorial on JMahjong. This tutorial is adapted for the latest Github Package version.

# Creating Your Hand
A hand is a set of tiles you have, well, in your hands. The tile count is usually 3n+1 or 3n+2 (n is an integer).

You can create your hand from the suffix notation format:
```java
Hand hd = HandUtil.fromNotation("123m456p789s12345z");
```

or you can use the primitive way:
```java
Hand hd = new Hand(new Tile[]{new Tile(Tiles.East.ordinal()),new Tile(Tiles.East.ordinal())});
```

`Tile`'s constructor has a parameter named `id`. Tile IDs are the same as `Tiles.<Tile>.ordinal()`

# Hand Breakdown
You can break down a hand to lots of Mentsus and a Toitsu. Please notice that this method only works for ron-able hands of 3n+2 tiles.

```java
var x=HandUtil.breakdown(hd.toCountArray());
```

Let's try breakdown this hard-to-breakdown hand: `11223344556677m`

The output is:
```
[SortedHand{mentsus=[[二三四], [二三四], [五六七], [五六七]], head=[一一], indicating -1}, 
SortedHand{mentsus=[[一二三], [一二三], [五六七], [五六七]], head=[四四], indicating -1}, 
SortedHand{mentsus=[[一二三], [一二三], [四五六], [四五六]], head=[七七], indicating -1}]
```

The mentsus and head is very easy to understand. But what does "indicating" mean?

`lastTileIndicator` field in `SortedHand` points out which mentsu the last tile(aka ron-tile) is located. This is useful when checking Pinfu or Ankous. 0-3 indicates the metsus, 4 indicates the toitsu(head) and -1 means unknown. Pay attention that hand is unordered, so the system cannot decide which one is the last tile, thus -1 is returned.

But this is all useless...

# Shanten Calculation
Shanten means the number of tiles needed to reach tenpai. You can use 
```java
ShantenCalculator.getNormalShanten(hand.toCountArray())
```
to get the current shanten of the hand. This method requires a 3n+1 or 3n+2 format hand.

To get the shanten with 7-pairs or 13-orphans or with any other custom yakus, you can use
```java
ShantenCalculator.getShanten(hand.toCountArray(),ruleset) //probably you want ruleset=new DefaultRuleset()
```

# Giving Suggestion (牌理)
Giving suggestion feature imitates the one from [Tenhou](https://tenhou.net/2/).

You can use
```java
var x = ShantenCalculator.suggest(hand.toCountArray(), new DefaultRuleset());
```
to find suggestions and then print them out like
```java
for(Suggestion y:x){
    if(y.throwID==-1) {
        System.out.print("Waiting for " + y.efficiency + " tiles - ");
    }else{
        System.out.print("Discard" + Tiles.from(y.throwID).utf + " and wait for " + y.efficiency + " tiles - ");
    }

    for (int z : y.waitID) {
        System.out.print(Tiles.from(z).utf);
    }
    System.out.println();
}
```

# Validation
You can validate your hand by:
```java
HandValidator.validate(hand,ignoreMinor);
```
or
```java
HandValidator.validate(hand,lastTile,ankan,fuuro,ignoreMinor);
```

For more detail, please take a look at `ValidatorResult` enum.
# Score Calculation
Consider the following case: 

In 東一 you are 東家(Dora:東) and your initial hand looks like this: `122233344455z1p 2z`. You quickly call an ankan and get another `3z`... After calling lots of ankans, you get: `155z1p2p` with three ankans: `2222z 3333z 4444z`

You throw away `1p` and your 下家 throws out a `5z`. You call a "Pon" and throw away `2p`. Now your hand is `1z` with ankan `2222z 3333z 4444z` and fuuro `555z`. You quickly ron a `1z` and you wonder how may score that would be.

Let's put that down:
```java
Hand hd = HandUtil.fromNotation("1z");

Tile lastTile = new Tile(Tiles.East.ordinal());

Mentsu[] ankans = new Mentsu[]{
new Mentsu(Tiles.North.ordinal(), Mentsu.Kantsu),
new Mentsu(Tiles.South.ordinal(), Mentsu.Kantsu),
new Mentsu(Tiles.West.ordinal(), Mentsu.Kantsu)
};

Mentsu[] fuuro = new Mentsu[]{
new Mentsu(Tiles.White.ordinal(), Mentsu.Kotsu)
};

int[] doraIDs = new int[]{Tiles.East.ordinal()};
```

Then you can create an `AgariInfo` indicating the environment:
```java
AgariInfo info = new AgariInfo(AgariInfo.TileSource.Ron, Wind.East, Wind.East, doraIDs);
// method signature: AgariInfo(TileSource source, Wind prevalentWind, Wind seatWind, int[] doras)
```

Use the default ruleset to describe your hand:
```java
DefaultRuleset ruleset = new DefaultRuleset();
HandDescriber desc = ruleset.describe(hd, lastTile, ankans, fuuro, new Tile[0], info);

// method signature: HandDescriber describe(Hand hand, Tile lastTile, Mentsu[] ankan, Mentsu[] fuuro, Tile[] other, AgariInfo agariInfo)

```

Finally:
```java
System.out.println("===========================");
System.out.println(desc.getHan()+" Han "+desc.fu+" Fu");
System.out.println("Score："+ruleset.score(desc,info));

for(Map.Entry<String, Integer> e:desc.yakumans.entrySet()){
    System.out.println(ruleset.yakus.get(e.getKey()).displayName+" "+e.getValue()+"Han");
}
for(Map.Entry<String, Integer> e:desc.yakus.entrySet()){
    System.out.println(ruleset.yakus.get(e.getKey()).displayName+" "+e.getValue()+"Han");
}
System.out.println("===========================");
```

Output:
```
35 Han 130 Fu
Score：96000
字一色 13Han
小四喜 13Han
三槓子 2Han
役牌 1Han
対々 2Han
三暗刻 2Han
ドラ 2Han
```

## Using Aotenjou
Simply add this immediately after the creation of the object:
```
defaultRuleset.isAotenjou=true;
```

## Avoid Making Unronable Scenario Ronable
Take a look at the following example:

```
3333666699991s TSUMO 5s
```

You called `describe` and was shocked to find out that:

```
7 Han 25 Fu
Pts: 76800
門前清自摸和 1 Han
清一色 6 Han
```
!!!!!!!!!!!!!!!!!!!!

Suddenly an unronable hand becomes more powerful than 90% of what you have roned.

Please notice that the `describe` function is designed to be called with a ron-able hand. **So it is strictly recommended to call `Shanten.getShanten()`(not `Shanten.getNormalShanten()`!) first**

If you are still uncertain about the code, you can take a look at real usages [here(Kotlin)](https://github.com/HellHoleStudios/HHS-Mahjong-Site/blob/01324d9c1580b2d187acbede1a5cfad29e7ff217/src/main/kotlin/Ticket.kt#L88)


