***

[1. アイテムデータ](#アイテムデータ)
   - [1.1. アイテムの追加](#アイテムの追加)
   - [1.2. アイテムの取得](#アイテムの取得)
   - [1.3. 注意点](#注意点)  

[2. スキルデータ](#スキルデータ)
   - [2.1. スキルの追加](#スキルの追加)  

[3. モブデータ](#モブデータ)
   - [3.1. モブの追加](#モブの追加)

***

# アイテムデータ
/MincraMagics/data/items/で定義するアイテムについて説明します。


## アイテムの追加

1. /items/内に任意の名前のjsonファイルを作成します。

2. `[]`で配列を作成します。

3. `{}`でオブジェクトを作成し、その中に情報を記述します。

```
id : アイテムID
mcr_id : MincraMagics内で管理するID
nbt : NBTタグを記述(外部ツールからコピペ等可)
craftable : クラフト可能かどうか
recipe : レシピ情報を記述
 ├ shape : レシピの形を(Char×3)×3の配列で記述
 ├ ingredient : レシピの材料を記述
 │  └ <Char> : shapeで記述した文字に対応するアイテムID
 └ show : デフォルトでレシピ本に記載するかどうか
```

例)
```json
[{
  "id": "blaze_rod",
  "mcr_id": "rod_move_1",
  "nbt": {
    "display":{
      "Name":"{\"text\":\"翠水晶の杖lv1\",\"color\":\"green\",\"bold\":true,\"italic\":false}",
      "Lore":[]},
    "CustomModelData": 10000,
    "MincraMagics":{
      "type": "rod"
    }
  },
  "craftable": true,
  "recipe": {
    "shape": [
      " fe",
      " bf",
      "b  "],
    "ingredient": {
      "f": "feather",
      "e": "emerald",
      "b": "blaze_rod"
    },
    "show": true
  }
}]
```

## アイテムの取得

`/mcr give <target> <item> [<count>]`で取得できます。

## 注意点

mcr_idとスキルのidが一致している場合、loreは自動で適切に設定されます。  
'*'と'@'は使用できません。  


# スキルデータ
/MincraMagics/data/skills/で定義されるスキルデータについて解説します。

## スキルの追加

1. /skills/内に任意の名前のjsonファイルを作成します。

2. `[]`で配列を作成します。

3. `{}`でオブジェクトを作成し、その中に情報を記述します。

```
id : スキルを適用するアイテムのmcr_id
name : スキルの名前
lore : スキルの説明文
cooltime : スキルのクールタイム
exp_lv : スキルの消費exp(レベル)
exp : スキルの消費exp
break_rate : 崩壊確率
```

例)
```json
[
  {
    "id": "rod_move_1",
    "name": "&a&l翠水晶の杖lv1",
    "lore": "自分自身を少し加速させる。",
    "cooltime": 0,
    "exp_lv": 0,
    "exp": 0,
    "break_rate": 0.01
  }
]
```

# モブデータ
/MincraMagics/data/mobs/で定義されるスキルデータについて解説します。

## スキルの追加

1. /mobs/内に任意の名前のjsonファイルを作成します。

2. `[]`で配列を作成します。

3. `{}`でオブジェクトを作成し、その中に情報を記述します。

```
id : エンティティID
mcr_id : MincraMagics内で管理するID
nbt : モブのnbt
chance : スポーンする確率
```

例)
```json
[
  {
    "id": "zombie",
    "mcr_id": "example_zombie",
    "nbt": {
      "CustomName": "{\"text\":\"Example Zombie\",\"color\":\"dark_green\",\"bold\":true,\"italic\":false}",
      "HandItems": [
        {"id": "minecraft:stone_sword", "Count": 1},{}
      ]
    },
    "chance": 10
  }
]
```