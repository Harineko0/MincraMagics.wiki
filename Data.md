[1. アイテムデータ](#アイテムデータ)
   - [1.1. アイテムの追加](#アイテムの追加)
   - [1.2. アイテムの取得](#アイテムの取得)
   - [1.3. 注意点](#注意点)


# アイテムデータ
/MincraMagics/data/items/で定義するアイテムについて説明します。


## アイテムの追加

1. /items/内に任意の名前のjsonファイルを作成します。

2. `[]`で配列を作成します。

3. `{}`でオブジェクトを作成し、その中に情報を記述します。

| key | value |
| ------------- | ------------- |
|id |マイクラのアイテムID |
|mcr_id |MincraMagics内で割り当てるID |
|nbt |アイテムのnbtタグ |
|recipe |レシピを追加する場合はここに |
|shape |レシピの形を指定 (詳しくは例を参照) |
|ingredient |shapeで指定した文字に対応する材料をmcid又はmcr_idで設定 |

```
id： String アイテムID
mcr_id: String MincraMagics内で管理するID
nbt: Compound NBTタグを記述(外部ツールからコピペ等可)
craftable: boolean クラフト可能かどうか
recipe: Compound レシピ情報を記述
├ shape: StringArray レシピの形を(Char×3)×3で記述
├ ingredient: Compound レシピの材料を記述
   └ "‹Char›"
```

例)
```json
[
  {
    "id": "apple",
    "mcr_id": "example",
    "nbt": {
      "display":{
        "Name": "{\"text\":\"Example Item\",\"color\":\"white\",\"bold\":true,\"italic\":false}",
        "Lore":[
          "{\"text\":\"This is a example item.\",\"color\":\"gray\",\"italic\":false}"]},
      "CustomModelData":114514
    },
    "recipe": {
      "shape": [
        " a ",
        "aba",
        " a "],
      "ingredient": {
        "a": "red_dye",
        "b": "apple"
      }
    }
  }
]
```

## アイテムの取得

`/mcr give <target> <item> [<count>]`で取得できます。

## 注意点

mcr_idとスキルのidが一致している場合、loreは自動で適切に設定されます。