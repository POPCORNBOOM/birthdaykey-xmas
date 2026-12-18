# 可选素材（缺了也能用，页面会自动退回程序化绘制）

生成好原图后直接丢给 Claude，由它负责抠图、切格、拼成下面的图集。

| 文件 | 规格 | 用途 |
|---|---|---|
| `fir-sprigs.png` | 4×4 格、每格 256×128、透明底，枝条一律朝右 | 替换树上的程序化针叶，换成照片质感（需通过 http 打开页面，file:// 下浏览器禁止给图片重新着色） |
| `ornaments.png` | 4×2 格、每格 256×256、透明底，顺序：彩球、星星、铃铛、拐杖糖、礼物、雪花、(树顶星)、(空) | 照片质感挂件，按用户选的颜色自动着色 |
| `paper.jpg` | 2048×1400，可平铺，偏浅 | 贺卡纸张纹理 |

## 提示词

**fir-sprigs**
> Studio photograph of a single Nordmann fir branch tip, horizontal, pointing right, dense glossy dark-green needles, soft top light, isolated on pure transparent background, no shadow, photorealistic macro, 16 variations of different shapes and lengths, evenly spaced grid

**ornaments**（全部做成银白/中性色，页面会按用户选的颜色着色；拐杖糖保留红白）
> Product photo set of luxury glass Christmas ornaments, silver-white mirror finish, each with a small antique-gold cap: round bauble, five-point faceted star, bell, red-and-white candy cane, small wrapped gift box with satin ribbon, crystal snowflake, ornate tree-topper star. Front view, centered, soft studio lighting, isolated on transparent background, no shadow, photorealistic, 8 separate objects

**paper**
> Seamless texture of heavy cotton letterpress paper, warm ivory, subtle fibers and deckle grain, flat even lighting, no shadows, no objects, top-down scan, high resolution
