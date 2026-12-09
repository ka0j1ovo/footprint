# 足迹 · Footprint

一张中国地图，每个去过的地方一个点。点开那个点，就是那个地方的照片。

- 在线：<https://ka0j1ovo.github.io/footprint/>
- 姊妹站：<https://ka0j1ovo.github.io/where-to-go/>（旅·问：去哪儿）

## 本地预览

直接双击 `index.html` 就行——数据是 `data/*.js`，不是 fetch，不需要起服务器。

## 目录

```
index.html                 地图主页
assets/css/map.css         样式
assets/js/app.js           地图 / 地点抽屉 / 灯箱 / 搜索
assets/vendor/leaflet/     Leaflet 1.9.4
assets/photos/<id>/        压缩图（长边 1600）+ t/ 缩略图（长边 720）
data/china.js              省界（矢量底图的来源）
data/places.js             构建产物：window.FOOTPRINT
places.json                地点清单（标注工具导出 / 也可以手写）
tools/tag.html             本地照片标注工具（离线，双击打开）
tools/seed.js              给标注工具预填"已经标过的照片"（构建产物）
tools/geocode.py           给缺坐标的地点补坐标（要联网）
photo/                     原始照片，不进 Git
build.py                   构建
```

## 加照片：一条流水线

1. **放照片**：丢进 `photo/` 下面，按年份分目录、按什么分都行，脚本会递归找。
2. **标注**：双击 `tools/tag.html`，把 `photo` 文件夹拖进窗口（或者点"选择 photo 文件夹"）。
   - 照片按拍摄时间自动分组，相邻两张隔开超过 3 天就算下一组。
   - 一组通常是一次出门：在地名框里填一次，点「整组套用」，这一组就都归它了。
   - 一次旅行跨了几个城市：**点选**属于另一个城市的那几张，底部浮出的一条里指定地名。
   - **双击**任意一张看大图（←/→ 翻，Esc 关）。
   - 选中的照片还能「取消归属」或「移出相册」（只是不进网页，原图不动；构建时会跳过）。
     点顶部「已移出 N」可以只看这些照片，选中后按「移回相册」就回来了，原来的地名也一起恢复。
   - 左边「地点」里可以**重命名**（所有照片一起改）、**清空**、点名字只看这个地点；可选按张数/名称排序。
   - **填完地名会自动查坐标**（OpenStreetMap Nominatim，1 秒 1 次，结果缓存在浏览器里）；
     查不到就点面板里的「补坐标（自动搜）」重试，或者导出后用 `tools/geocode.py` 补。
   - 顶部的**撤销**（Ctrl+Z，40 步）、组排序（时间/张数/地名）、搜索（地名 / 文件名 / 日期）。
   - 名字存在浏览器里，也从 `tools/seed.js` 读上次的结果；**加了新照片就再选一次文件夹，之前填的不会丢**。
3. **导出**：点「导出 places.json」，覆盖项目根目录的 `places.json`。
4. **补坐标**：工具里填地名时会自动查，一般不用管。没查到的（离线、网络不通、查不到）有三个办法：

   - 面板里点「补坐标（自动搜）」重试；
   - 或者导出后跑 `python tools/geocode.py`；
   - 或者在 `places.json` 里直接改 `lat` / `lng`。

   坐标是"地名中心"，不是拍摄点。
5. **构建**：

   ```powershell
   python build.py
   ```

   只压缩新增或改动的照片；要全部重压用 `python build.py --force`。
6. **发布**：

   ```powershell
   git add -A
   git commit -m "更新照片"
   git push
   ```

依赖：`pillow`（`pip install pillow`）。

## 地点怎么定

- **城市级**：一座城市一个点，跨年份的照片合成同一本相册。
- **坐标是"地名中心"**，不是拍摄点。所以可以直接写县区、甚至路段，比如 `景泰县`、`G215 当金山段`，坐标给那一段的中心就行。
- 同一个地名自动合并；重名地点在构建时会被跳过并提示。
- 相册内按拍摄时间升序排，照片下面是日期时间。

## 地图

- 地点是**棕色圆点**（#8a4b30 九成透明 + 纸白细圈 + 轻投影），张数越多越大；尺寸和字号跟着缩放走（--mk，0.66–1.65 倍）。
- **矢量底图下地名常显**：标签会自动挑右/左/上/下位置避让，实在挤不下才藏（`layoutLabels`）。
  切到瓦片底图时标签收起，只留圆环——免得和地图自带的地名打架。
- **鼠标停在点上**：上方弹出一个 96×96 的小方框，一张一张轮播这个地点的照片（0.95 秒一张，右下角有 1 / 16 计数）。
- 默认**矢量省界**：离线可用、加载快，也是断网时的退路。
- 右上角「地图」切到 OpenStreetMap 瓦片；一个源连不上会自动换下一个，全连不上就退回矢量并提示。
- 底图选择记在 localStorage，下次打开沿用。
- 数据来源：省界 <https://datav.aliyun.com/portal/school/atlas/area_selector>，瓦片 © OpenStreetMap contributors。
- **为什么不用 `tile.openstreetmap.org`**：它会按使用政策给不认识的客户端直接回一张写着 "Access blocked" 的瓦片图，
  HTTP 状态还是 200，前端根本发现不了；而且那是志愿者服务器，不适合个人站长期占用。
  现在主用 OSM 德国镜像 `tile.openstreetmap.de`，备选 Wikimedia。
- 只看中国附近：地图的 `maxBounds` 限制在国境周边，拖不出去。

## 地址

每个地点都有自己的链接，可以直接分享：

```
index.html#/place/上海
```

## 和 旅·问 的关系

两个独立仓库、各自独立发布，互相有入口：

- 这里 → 旅·问：左上卡片底部「旅·问 where-to-go ↗」
- 旅·问 → 这里：顶部导航「足迹相册 ↗」，首页地图那一节还有「看我的足迹相册 →」

要换地址，改两边 `index.html` 里的链接就行。

## 发布

仓库名 `footprint`，Pages 地址：<https://ka0j1ovo.github.io/footprint/>

从 `photo-books` 改名过来时注意：

- git 那边的旧地址会被 GitHub 重定向，`git pull` 不受影响；
- **网页旧地址 `ka0j1ovo.github.io/photo-books/` 不会跳转，直接 404**（Pages 路径跟着仓库名走）。介意旧书签的话，可以在仓库里放一个 `photo-books/index.html` 做跳转，或者干脆不管。
- 本地 remote：`git remote set-url origin https://github.com/ka0j1ovo/footprint.git`（已改好）。

## 说明

- 原图只在本机 `photo/` 里，脚本只读不写。
- 网页上只有压缩副本：大图长边 1600，照片墙用 720 的缩略图，点开才加载大图。
- 照片墙是两列瀑布流，`aspect-ratio` 先占位，不会因为图片慢慢加载而跳版。


