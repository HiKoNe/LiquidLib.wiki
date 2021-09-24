Sample code for a new fluid (Oil):
```
using LiquidLib;
using Terraria.ID;

namespace TestLiquid.Liquids.Oil
{
    public class Oil : ModLiquid
    {
        public override string BucketTexture => "TestLiquid/Liquids/Oil/oil_bucket";
        public override string LiquidTexture => "TestLiquid/Liquids/Oil/oil_liquid";
        public override string SlopeTexture => "TestLiquid/Liquids/Oil/oil_slope";
        public override string WaterfallTexture => "TestLiquid/Liquids/Oil/oil_waterfall";
        public override string FlowTexture => "TestLiquid/Liquids/Oil/oil_flow";

        public override void SetStaticDefaults()
        {
            Opacity = 1.0f;
            WaterfallLength = 3;
            WaveMaskStrength = 0;
            ViscosityMask = 0;
            DustCount = 20;
            DustType = DustID.Asphalt;
            Sound = new LegacySoundStyle(SoundID.Splash, 0);
            Delay = 5;
            LiquidLoader.CollisionGet(Type, LiquidID.Water)
                .SetTileType(TileID.Diamond)
                .SetSound(SoundID.LiquidsWaterLava);
            LiquidLoader.CollisionGet(Type, LiquidID.Lava)
                .SetTileType(TileID.Stone)
                .SetSound(SoundID.LiquidsWaterLava);
            LiquidLoader.CollisionGet(Type, LiquidID.Honey)
                .SetTileType(TileID.GrayBrick)
                .SetSound(SoundID.LiquidsWaterLava);
        }
    }
}
```
Info for next description:

(...) - Value type

[...] - Value range

{...} - Default value

## Class
* `using LiquidLib` - Добавление библиотеки.
* `class Oil` - Имя класса будет именем жидкости по умолчанию.
* `ModLiquid` - Расширение для Модовой Жидкости.

## Abstract property (necessarily)
* `BucketTexture` - Texture of Bucket.
* `LiquidTexture` - Texture of Liquid.
* `SlopeTexture` - Texture of Slopes.
* `WaterfallTexture` - Texture of Waterfall.
* `FlowTexture` - Texture of Flow.

## Свойства
Все свойства устанавливаются в методе `SetStaticDefaults()`
* `Opacity` (float) [0f-1f] {0f} - Непрозрачность жидкости.
* `WaterfallLength` (int) [0-10] {5} - Длинна водопада.
* `DustCount` (int) [any] {-1} - Количество частиц при всплеске.
* `DustType ` (int) [any] {-1} - Тип частиц при всплеске.
* `Sound` (LegacySoundStyle) [new] {null} - Звук всплеска.
* `Delay` (int) [any] {0} - Задержка жидкости, она же вязкость.
* `WaveMaskStrength` (byte) [any] {0} - Сила волны.
* `ViscosityMask` (byte) [any] {0} - Вязкость волны.

## Авто Свойства
Эти свойства для чтения. Вы можете использовать их для своих целей.
* `Type` (int) - Тип этой жидкости.
* `BucketType` (int) - Тип ведра для этой жидкости.
* `Mod` (Mod) - Этот мод. (библиотека)
* `Name` (string) - Имя этой жидкости. (Вы можете изменить это переопределив это)
* `FullName` (string) - Полное внутреннее имя этой жидкости.

## Методы
* `void SetStaticDefaults()` {void} - Для установки свойств.
* `void OnCollision(int i, int j, Entity entity)` {void} - Вызывается каждый раз если любая сущность в этой жидкости.
* `bool OnInLiquid(Entity entity)` {true} - Вызывается один раз если любая сущность вошла в эту жидкость.
* `bool OnOutLiquid(Entity entity)` {true} - Вызывается один раз если любая сущность вышла из этой жидкости.
* `bool OnUpdate(Liquid liquid)` {true} - Вызывается каждый раз при обновлении этой жидкости.
* `bool OnBucket(Item bucket)` {true} - Вызывается каждый раз при использовании ведра этой жидкости.
* `void OnTilePlaceByLiquid(int i, int j, int liquidType)` {void} - Вызывается один раз после того как эта жидкость вызвала реакцию с другой жидкостью.