[1. アイテムデータ](#アイテムデータ)
   - [1.1. アイテムの追加](#アイテムの追加)
   - [1.2. アイテムの取得](#アイテムの取得)
   - [1.3. 注意点](#注意点)  

[2. スキルデータ](#スキルデータ)
   - [2.1. スキルの追加](#スキルの追加)
   - [2.2. 注意点](#注意点)



# アイテムデータ
/MincraMagics/data/items/で定義するアイテムについて説明します。


## アイテムの追加

1. /items/内に任意の名前のjsonファイルを作成します。

2. `[]`で配列を作成します。

3. `{}`でオブジェクトを作成し、その中に情報を記述します。

```
id (String) : アイテムID
mcr_id (String) : MincraMagics内で管理するID
nbt (Compound) : NBTタグを記述(外部ツールからコピペ等可)
craftable (boolean) : クラフト可能かどうか
recipe (Compound) : レシピ情報を記述
 ├ shape (Array<String>) : レシピの形を(Char×3)×3で記述
 ├ ingredient (Compound) : レシピの材料を記述
 │  └ <Char> (String) : shapeで記述した文字に対応するアイテムID
 └ show (boolean) : デフォルトでレシピ本に記載するかどうか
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

# スキルデータ
/MincraMagics/data/skills/で定義されるスキルデータについて解説します。