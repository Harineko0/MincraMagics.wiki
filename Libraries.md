***

[1. MincraParticle](#mincraparticle)
   - [1.1. 魔法陣の生成方法](#魔法陣の生成方法)
   - [1.2. 基本図形の生成方法](#基本図形の生成方法)
      - [1.2.1. 線分](#線分)
      - [1.2.2. 円](#円)
      - [1.2.3. 星](#星)
   - [1.2. 回転(テスト版)](#回転)
   - 1.3. メソッドの追加

***

# MincraParticle
指定した座標に魔法陣や図形などを生成します。

## 魔法陣の生成方法
```java
# MincraParticleのインスタンスを生成
MincraParticle mincraParticle = new MincraParticle();


# 魔法陣の半径を指定
mincraParticle.setRadius(2.4);


# 描画するパーティクルを指定
mincraParticle.setParticle(Particle.SPELL_INSTANT);


# 生成先のLocationを設定 e.g.
Location location = player.getLocation();


# 魔法陣を生成
# vertex: 魔法陣の星の頂点数 / type: 魔法陣のタイプ / count: 1点に描画するパーティクルの量 / offset: パーティクルのバラつき / speed: パーティクルのスピード
mincraParticle.drawMagicCircle(location, <vertex>, <type>, <count>, <offset>, <speed>);
```

## 基本図形の生成方法
線分・円などの基本図形を生成します。

### 線分
```java
# MincraParticleのインスタンスを生成
MincraParticle mincraParticle = new MincraParticle();


# 線分の始点と終点を指定 e.g.
Location location1 = player1.getLocation();
Location location2 = player2.getLocation();


# 線分を生成
# particle: パーティクルの種類 / count: 1点に描画するパーティクルの量 / offset: パーティクルのバラつき / distanceBetween: 1点同士の距離
mincraParticle.drawLine(<particle>, location1, location2, <count>, <offset>, <speed>, <distanceBetween>);
```

### 円
```java
// MincraParticleのインスタンスを生成
MincraParticle mincraParticle = new MincraParticle();

//円を生成
mincraParticle.drawCircle(particle, location, count, offset, speed, radius, amount);

```


## 回転
生成する図形を指定した角度に回転させます。