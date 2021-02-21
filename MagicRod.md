***

[1. 魔法杖クラスの作成](#魔法杖クラスの作成) 

[2. アイテムデータ・リソースパックの設定](#アイテムデータ・リソースパックの設定)

***

# 魔法杖クラスの作成

skill/rod/内にXXXRod.javaで新規のクラスを作ります。
クラス内にコードを記述します。

レベルごとに処理を分ける場合: 
```java
public class XXXRod implements PlayerUseMagicRodEvent {

    @Override
    public void onPlayerUseMagicRod(Player player, String mcr_id) {
        if (mcr_id.contains("rod_XXX")) {

            switch (Integer.parseInt(mcr_id.substring(mcr_id.length() - 1))) {
                case 1:
                    XXXOne(player);
                    break;

                case 2:
                    XXXTwo(player);
                    break;

                case 3:
                    XXXThree(player);
            }
        }
    }


    public void XXXOne(Player player) {
    // ･･･ 

    }
}
```

レベルごとに処理を分けない場合:
```java

public class XXXRod implements PlayerUseMagicRodEvent {

    @Override
    public void onPlayerUseMagicRod(Player player, String mcr_id) {

        if (mcr_id.contains("rod_XXX")) {

            // 杖のレベルを取得
            int level = Integer.parseInt(mcr_id.substring(mcr_id.length() - 1));

        }
    }
}
```

# リスナー登録
MincraMagics.java(メインクラス)に処理をリスナー登録を加筆します。

```java
        //rod
        eventNotifier.registerEvents(new MoveRod());
        eventNotifier.registerEvents(new CureRod());
        eventNotifier.registerEvents(new ExpRod());
        eventNotifier.registerEvents(new InfernoRod());
        eventNotifier.registerEvents(new JumpRod());
        eventNotifier.registerEvents(new WaterRod());
        eventNotifier.registerEvents(new BarrierRod());
        eventNotifier.registerEvents(new BeastRod());
        eventNotifier.registerEvents(new DestroyRod());
        eventNotifier.registerEvents(new XXXRod()); // <- New !!
``` 

# アイテムデータ・リソースパックの設定
杖のアイテムデータを設定します。
[各種データ](./Data)と既存の杖データを参考に制作してください。

[リソースパック](./ResourcePack)を参考にテクスチャを追加してください。