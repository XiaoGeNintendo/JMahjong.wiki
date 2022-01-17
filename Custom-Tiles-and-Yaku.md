# Custom Tiles
Custom tiles, well, are pretty limited. As the system is hardcoded with the number of tiles, it's impossible to add new tiles without modifying the source. However, you can rebuild the whole project and append new stuff to `Tiles`.

If you do not want to change source, you can use the placeholder tile: 8z "他". It behaves like a normal honor tile(字牌) but you can customize it as much as you want.

# Custom Tile Property
Currently this is limited.

# Custom Yaku
Please read the comments below:
```java
public class Chiitoitsu extends Yaku {
    public Chiitoitsu() {
        super("qdz", "七対子"); //first parameter is ID - enter anything that is easy for programmers to understand. Second parameter is display name.
    }

    @Override
    public boolean isNormalOnly() { //Optional. We will talk about it later...
        return false; 
    }

    @Override
    public int getCustomShanten(int[] cntArray) { //Wow! We support custom shanten! Return -2 if you don't want to mess with it.

        int dz=0;
        for(int i:cntArray){
            if(i>=2){
                dz++;
            }
        }

        return 6-dz;
    }

    private boolean check(int[] count){
        return getCustomShanten(count)==-1;
    }

    @Override
    public int check(RonWrapper ron) { //write your game logic here! Return the number of han!
        if(!ron.isMenchin() || ron.ankans.length>0 || ron.sorted!=null){
            return 0;
        }

        int[] count=ron.raw.toCountArray();
        count[ron.lastTile.id]++;

        if(check(count)){
            return 2;
        }else{
            return 0;
        }
    }
}
```

## Normal Yaku and Special Yaku
Some yakus rely on the 4 mentsus and 1 head formation, while some not. On default your `check` function will only be called with a proper formation, but in case if you want to make your yaku *special*, you need to implement the `onNormalOnly` to return false.

## Ron Wrapper
Ron wrapper contains the following information:

- `sorted` a SortedHand containing the formation of several metsus and a head. **This value can be null if onNormalOnly is false.** Also pay attention that **this hand DOES include the ron tile**

- `raw` the raw hand **without the ron tile**

- `lastTile` the ron tile

- `agariInfo` refer to the Javadoc for more information

- `ankan` All ankans

- `fuuro` All fuuros

## Registering Yaku
Finally you need to register the Yaku to a ruleset by calling

```java
ruleset.registerYaku(new MyYaku());
```