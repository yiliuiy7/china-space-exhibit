# 白色摄影棚效果图说明

共 44 张，2400×1800 PNG。全部来自 `中国航天-内部结构展馆.html?studio=1&clean=1` 的同一套 WebGL 模型。

浏览索引：打开 [index.html](index.html)。

## 01 长征系列运载火箭

### 长征二号F

载人 · 神舟载人飞船

- [合拢外观](01-rockets/cz2f-closed.png)
- [半开](01-rockets/cz2f-half.png)
- [全开](01-rockets/cz2f-full.png)
- [结构分解](01-rockets/cz2f-explode.png)
- [分离过程](01-rockets/cz2f-separation.png)

### 长征七号

货运 · 天舟货运飞船

- [合拢外观](01-rockets/cz7-closed.png)
- [半开](01-rockets/cz7-half.png)
- [全开](01-rockets/cz7-full.png)
- [结构分解](01-rockets/cz7-explode.png)
- [分离过程](01-rockets/cz7-separation.png)

### 长征五号B

空间站舱段 · 天和核心舱

- [合拢外观](01-rockets/cz5b-closed.png)
- [半开](01-rockets/cz5b-half.png)
- [全开](01-rockets/cz5b-full.png)
- [结构分解](01-rockets/cz5b-explode.png)
- [分离过程](01-rockets/cz5b-separation.png)

### 长征十号

载人登月 · 揽月着陆器组合体

- [合拢外观](01-rockets/cz10-closed.png)
- [半开](01-rockets/cz10-half.png)
- [全开](01-rockets/cz10-full.png)
- [结构分解](01-rockets/cz10-explode.png)
- [分离过程](01-rockets/cz10-separation.png)

## 02 神舟载人飞船

### 神舟载人飞船

轨道舱 · 返回舱 · 推进舱

- [合拢外观](02-shenzhou/shenzhou-closed.png)
- [半开](02-shenzhou/shenzhou-half.png)
- [全开](02-shenzhou/shenzhou-full.png)
- [结构分解](02-shenzhou/shenzhou-explode.png)

## 03 天舟货运飞船

### 天舟货运飞船

货物舱 · 推进舱

- [合拢外观](03-tianzhou/tianzhou-closed.png)
- [半开](03-tianzhou/tianzhou-half.png)
- [全开](03-tianzhou/tianzhou-full.png)
- [结构分解](03-tianzhou/tianzhou-explode.png)

## 04 中国空间站

### 中国空间站

天和 · 问天 · 梦天 T 字构型

- [合拢外观](04-station/station-closed.png)
- [半开](04-station/station-half.png)
- [全开](04-station/station-full.png)
- [结构分解](04-station/station-explode.png)

## 05 巡天光学舱

### 巡天光学舱（CSST）

2 m 口径 · 28 m 焦距 · 五终端

- [合拢外观](05-csst/csst-closed.png)
- [半开](05-csst/csst-half.png)
- [全开](05-csst/csst-full.png)
- [结构分解](05-csst/csst-explode.png)

## 06 梦舟 · 揽月

### 梦舟载人飞船 · 揽月月面着陆器

合拢外观 / 半开 / 全开 / 结构分解

- [合拢外观](06-mengzhou/mengzhou-closed.png)
- [半开](06-mengzhou/mengzhou-half.png)
- [全开](06-mengzhou/mengzhou-full.png)
- [结构分解](06-mengzhou/mengzhou-explode.png)

## 07 月球车

### 玉兔二号 · 载人月球车“探索”

半开、全开为车体剖切表示

- [合拢外观](07-rover/rover-closed.png)
- [半开](07-rover/rover-half.png)
- [全开](07-rover/rover-full.png)
- [结构分解](07-rover/rover-explode.png)

## 说明

- 效果图为屏幕渲染，不是官方 CAD 或宣传照；模型是结构示意。
- 载人月球车没有封闭外壳，半开 / 全开沿用中缝剖切表示。
- 神舟、天舟的“结构分解”切回可拆解舱段模型；空间站继续使用 T 字构型 GLB 并拉开舱段。
- 重新生成：`npm run build` → `node scripts/render.mjs` → `node scripts/gallery.mjs`。
