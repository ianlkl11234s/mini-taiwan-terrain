# Mini Taiwan Terrain

**把台灣的山，做成一張可以飛越的 3D 紙地圖。**

用真實的高程資料，畫成老式印刷地形圖的樣子。你可以在山峰之間飛行、走在地面上，或加上河川、鐵路和颱風。
用瀏覽器就能看，免費，不必註冊。

### [▶ 打開地圖](https://mini-taiwan-terrain.itsmigu.com/)

建議用電腦開啟。

[English](README.md) · **繁體中文** · [回報問題](https://github.com/ianlkl11234s/mini-taiwan-terrain/issues)

[![玉山群峰，有等高線和高度顏色](docs/screenshots/yushan.jpg)](https://mini-taiwan-terrain.itsmigu.com/)

## 你可以做什麼

- **前往一個地方**：從玉山等八個地點中選一個，或輸入座標。
- **認識山峰**：點選名稱就會飛過去，並顯示高度。
- **看導覽飛行**：讓鏡頭在兩點之間飛、繞著山峰轉，或沿著等高線走。
- **走路**：用 W、A、S、D 鍵，以第一人稱在地面探索。
- **加圖層**：超過 20 種可選，例如河川、水庫、鐵路、機場、電塔和醫院。
- **看列車**：台鐵和高鐵列車依時刻表移動，你可以改變時間。
- **換外觀**：調整等高線、光線、天氣和紙張質感，或打開颱風。

![南化水庫，標示蓄水率 90%](docs/screenshots/nanhua-reservoir.jpg)

*南化水庫。標籤是截圖當時的蓄水率。*

## 使用前請先知道

- **地形的細節有限。** 高程資料每 20 公尺一個點，小斷崖和小路不會出現。
- **列車位置是估算的。** 我們依時刻表推算，所以看不到誤點。
- **颱風是特效。** 它不是預報，也不是真實的颱風。
- **有些山峰沒有列出。** 清單沒有涵蓋台灣所有的山。

請不要用這張地圖登山或導航。

## 資料從哪裡來

| 資料 | 來源 |
|---|---|
| 高程 | 內政部國土測繪中心 20 公尺數值地形模型（2024） |
| 台灣周邊海岸線 | Natural Earth |
| 水庫、列車和其他圖層 | 為 [Mini Taiwan Pulse](https://github.com/ianlkl11234s/mini-taiwan-pulse) 收集的資料 |

## 怎麼做到的

- **高度存在顏色裡。** 每張圖磚都是 PNG 圖片，一個像素的紅、綠、藍數值可以換算成高度（公尺），瀏覽器再把它還原成地形。見 [`dem.js`](src/engine/dem.js)。
- **地形分兩圈載入。** 近處精細，遠處粗略。每一格畫面最多建兩塊，並控制在約 12 毫秒內，所以拖動時仍然順暢。見 [`chunks.js`](src/engine/chunks.js)。
- **河道是從地形算出來的。** 程式讓水在約 2.6 億個網格上往低處流，再統計每一格流過多少水，畫成「River Sim」圖層。見 [`bake_flow_accum.py`](scripts/bake_flow_accum.py)。
- **颱風全靠數學。** 它沒有用到圖片或氣象資料。雲的起伏和紋理來自同一條公式，所以颱風眼、眼牆和雨帶一定對得上。見 [`typhoon.js`](src/engine/typhoon.js)。
- **你停下來，它也休息。** 畫面沒有動靜時，地圖只畫一張清晰的靜止畫面就停止，比較省電。見 [`index.js`](src/engine/index.js)。

## 在自己的電腦執行

你需要 [Node.js](https://nodejs.org) 22 以上版本。地形檔不在這個 repo 裡，請指定網站讀取我們的檔案：

```bash
git clone --depth 1 https://github.com/ianlkl11234s/mini-taiwan-terrain.git
cd mini-taiwan-terrain
npm ci
VITE_TILE_BASE=https://tiles.itsmigu.com npm run dev
```

接著打開 <http://localhost:5173>。水庫即時蓄水率需要資料庫，這部分沒有公開。

使用 React、Vite 和 Three.js 製作。圖層、資料腳本和部署方式，請看[技術文件](docs/TECHNICAL.md)。

## 感謝和授權

這個專案從 kaolti 的 [monolith-terrain](https://github.com/kaolti/monolith-terrain) 開始，我們加上了台灣的地形、山峰、圖層和颱風。

程式碼採用 [MIT 授權](LICENSE)，並保留原作者的著作權聲明。資料依各來源的規定使用。

---

Migu 的個人專案。歡迎到 [Threads](https://www.threads.com/@ianlkl1314) 打招呼。
