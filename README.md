# 拍照姿勢資料庫

線上使用：https://mshmwr.github.io/pose-reference/

從團體照裡一格一格裁出來的拍照姿勢範本，分男生／女生，也可以依類型（動態、站姿、坐姿、手勢、互動、特寫）和來源照片篩選。

- 線條人：可切換「照片／疊線條人／只看線條」，關節點由 MediaPipe Pose 事先算好存在 `poses.json`
- 相機對照（練習模式）：開前鏡頭即時辨識你的姿勢，跟範本比對每段手腳的方向，顯示相似度；綠色的線是對上的部位，紅色是要調整的。可勾選「對上自動下一個」。只能在 GitHub Pages 版使用（Claude 預覽不能開相機）
- 修正線條人（練習模式）：拖曳關節點改到正確位置，按「送出修正到 GitHub」會開一張附上座標的 issue（標籤 `skeleton-fix`），Claude 讀到就能收進 `poses.json`
- 點任何一張就能全螢幕練習：上一個 / 下一個 / 隨機、鏡像、自動換（5–20 秒）、3 秒倒數
- 「新增範本」：載入照片、框出每個人、設定名稱／性別／類型，馬上出現在資料庫（只存在自己的瀏覽器）
- 要永久收進資料庫：按「複製資料」，把資料連同照片加進 repo

## 資料結構

- `photos/<id>.jpg` — 原始團體照
- `poses.json` — 所有範本

```json
{
  "photos": [{ "id": "sorezore-no-isu", "title": "乃木坂46「それぞれの椅子」", "file": "photos/sorezore-no-isu.jpg", "w": 600, "h": 532 }],
  "poses": [{ "id": "sorezore-no-isu-01", "photo": "sorezore-no-isu", "box": [175, 265, 300, 483], "name": "…", "gender": "female", "tags": ["動態"] }]
}
```

`box` 是 `[x0, y0, x1, y1]`，單位是原始照片的像素；`gender` 是 `female` 或 `male`。

`kp`（選填）是 15 個關節點 `[x, y, 可信度]`，同樣是原始照片的像素，順序為：鼻子、左耳、右耳、左肩、右肩、左肘、右肘、左腕、右腕、左髖、右髖、左膝、右膝、左踝、右踝。可信度低於 0.3 的點不畫。太小、被遮住或臉部特寫的範本沒有 `kp`。

單一 `index.html`，不需要 build。相機功能用的 MediaPipe Tasks Vision 0.10.21（Apache-2.0）放在 `vendor/mediapipe/`，模型 `pose_landmarker_lite.task` 放在 `models/`，都從同一個網站載入。
