# 調色配對 · Color Matching (Offline)

一個原創嘅離線調色小遊戲：用九種顏料溝出目標顏色，再睇你有幾接近。
An original offline paint-mixing colour game: mix nine paints to match a target colour and see how close you get.

Inspired by the idea of paint-mixing colour-matching games such as colormatching.art. All code, design and text here are original; nothing was copied from that site.

## 玩法 How to play

1. 睇上面「目標 Target」嘅顏色。Look at the target swatch.
2. 㩒下面九種顏料（白、黑、紅、黃、藍、綠、橙、紫、啡），每㩒一下加一點。Tap a paint to add one dab.
3. 喺調色盤上面用手指或者滑鼠拖動，將顏料攪勻。Drag on the palette to stir.
4. 㩒「完成 Done」。分數用 CIE Lab ΔE（CIEDE2000）計，0–100%，並提示偏淺、偏深、偏紅、偏綠、偏黃、偏藍、太鮮或者太灰，但唔會話你知配方。
5. 「復原 Undo」取消最後一點，「清空 Reset」重新調，「下一題 Next」換新目標。

顏料用類似真顏料嘅減法混色（Kubelka–Munk），所以藍加黃會變綠，唔會變灰。
Mixing is subtractive, so blue + yellow makes green rather than grey.

## 模式 Modes

- **練習 Practice**：隨機目標，每個目標都係由呢九種顏料溝得出。Random targets that can be reached with the nine paints. 最佳分數會記喺你部機。
- **自訂色碼 Custom HEX**：輸入任何 HEX（例如 `#3A7D44`）或者用揀色器設定目標。自訂顏色未必一定溝得到十足。

## 離線開啟 Open offline

1. 下載 `index.html`（喺 GitHub 頁面撳個檔案，再揀 Download raw file）。
2. 用瀏覽器打開佢：電腦直接雙擊；iPhone 可以喺「檔案」app 或者 Safari 打開，或者先「分享」到可以開 HTML 嘅 app。
3. 成個遊戲只有一個檔案，CSS 同 JavaScript 都喺入面，冇用網絡、CDN、外部字型或者圖片。下載之後冇網絡都玩到。

Download `index.html` and open it in any browser. It is a single self-contained file with no network calls, so it works fully offline.

網上版 Online (needs internet to load once): https://glenn8hk.github.io/color-matching-offline/
