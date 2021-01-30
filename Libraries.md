[1. MincraParticle](#mincraparticle-魔法陣などの生成)
   - [1.1. 魔法陣の生成方法](https://github.com/Harineko0/MincraMagics/wiki/Libraries#魔法陣の生成方法)
   - 1.2. 基本図形の生成方法
   - 1.2. 回転
   - 1.3. メソッドの追加

# MincraParticle (魔法陣などの生成)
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
# vertex: 魔法陣の星の頂点数 / type: 魔法陣のタイプ / count: 1つの座標に描画するパーティクルの量 / speed: パーティクルのスピード
mincraParticle.drawMagicCircle(location, <vertex>, <type>, <count>, <offset>, <speed>);
```