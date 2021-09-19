Example:
`using LiquidLib;`
`using Terraria.ID;`

`namespace TestLiquid.Liquids.Oil`
`{`
    `internal class Oil : ModLiquid`
    `{`
        `public override string BucketTexture => "TestLiquid/Liquids/Oil/oil_bucket";`
        `public override string LiquidTexture => "TestLiquid/Liquids/Oil/oil_liquid";`
        `public override string SlopeTexture => "TestLiquid/Liquids/Oil/oil_slope";`
        `public override string WaterfallTexture => "TestLiquid/Liquids/Oil/oil_waterfall";`
        `public override string FlowTexture => "TestLiquid/Liquids/Oil/oil_flow";`

        `public override void SetStaticDefaults()`
        `{`
            `Opacity = 1.0f;`
            `WaterfallLength = 3;`
            `DustCount = 20;`
            `DustType = DustID.Asphalt;`
            `SoundType = SoundID.Splash;`
            `SoundStyle = 0;`
            `Delay = 10;`
            `LiquidCollision(0).TileType = TileID.Dirt;`
            `LiquidCollision(0).Sound = SoundID.LiquidsWaterLava;`
            `LiquidCollision(1).TileType = TileID.Stone;`
            `LiquidCollision(1).Sound = SoundID.LiquidsWaterLava;`
            `LiquidCollision(2).TileType = TileID.GrayBrick;`
            `LiquidCollision(2).Sound = SoundID.LiquidsWaterLava;`
        `}`
    `}`
`}`