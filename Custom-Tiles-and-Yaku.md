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

## Ignoring other yakus
When we have 清一色 and 混一色 all together, we don't consider 混一色. You can specify which yakus to ignore when your yaku is present!

To do this implement the `ignore` function returning all the Yaku IDs:

```java
//From Chinroutou
@Override
public String[] ignore() {
    return new String[]{"hqdyj","cqdyj","hlt"};
}
```

The ID for default yakus are their **Chinese name shortened**. Here's the full list:
```
ybk 一盃口
hys 混一色
wlz W立直
dh 地和
qdz 七対子
lys 緑一色
dsx 大四喜
qys 清一色
dsy 大三元
yf 一発
lz 立直
bp ドラ
zys 字一色
qg 搶槓
lskh 嶺上開花
yp 役牌
xsx 小四喜
3ak 三暗刻
4ak 四暗刻
xsy 小三元
cqdyj 纯全帯幺九
sstk 三色同刻
4akdq 四暗刻単騎
hqdyj 混全帯幺九
czjlbd 純正九蓮宝燈
hdlyu 河底撈魚
mqzm 門前清自摸和
gsws13 国士無双１３面待ち
3gz 三槓子
4gz 四槓子
ssts 三色同順
ddh 対々
ebk 二盃口
hlt 混老頭
yqtg 一気通貫
dyj 断幺九
th 天和
jlbd 九連宝燈
hbp 赤ドラ
ph 平和
qlt 清老頭
gsws 国士無双
hdly 海底撈月
```
## Registering Yaku
Finally you need to register the Yaku to a ruleset by calling

```java
ruleset.registerYaku(new MyYaku());
```