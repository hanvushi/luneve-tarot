# Lunève · 月境塔罗

[开始试玩 · Play in your browser](https://hanvushi.github.io/luneve-tarot/)

一个中英双语的三张牌塔罗网页。每局从 78 张插画牌中随机抽出 20 张，分两页展示。任选三张，依次揭晓现状、阻碍和建议。

## 怎么玩

1. 写下问题或在心里默念。点击洗牌，也可以开启手势后张开手掌横挥。
2. 点击选牌，或用食指瞄准、拇指和食指捏合确认。松开手指后再抽下一张。
3. 翻页保留选择。抽满三张后可点开大图，切换解读角度或查看牌册。

## Privacy and compatibility

Use a modern desktop browser for optional webcam gestures. The gesture feature loads MediaPipe from jsDelivr and a hand model from Google storage. Video frames are processed locally. Mouse and touch work without a camera.

Basic readings use local rules. On-device AI depends on browser support. Copying a prompt places it on your clipboard. Only paste it into another service if you want to share the question and cards there.

摄像头可选，视频在本机处理。手势模型需要联网，加载失败时可直接点击。基础解读使用本地规则，本机 AI 取决于浏览器支持。复制提问后，请自行决定是否粘贴到其他服务。

插画由 AI 辅助生成。解读仅供娱乐与自我探索。

## Local use

Open `index.html` directly for click or touch play. For camera access, use the HTTPS site or run `python -m http.server 8000` and visit [localhost](http://localhost:8000). No API key or build step is required.
