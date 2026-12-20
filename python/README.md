# score2card：乐谱图片 → 旋律信息 → 网页播放卡片

## 安装
    python -m venv venv && source venv/bin/activate     # Windows: venv\Scripts\activate
    pip install -r requirements.txt

## 使用
    python score2card.py sheet.png --title "曲名" --tempo 120 -o out/song
    # 生成 out/song.html（可贴进 Blogger）、out/song.json（音符数据）、out/song.mid

    python score2card.py sheet.png --engine homr         # 换识别引擎（pip install homr）
    python score2card.py song.musicxml -o out/song        # 已有 MusicXML/.mxl/.mid，跳过识别
    python score2card.py example_test.musicxml -o out/t   # 不装识别引擎，先试试后半段

## 流程
1. OMR 识别：oemer / homr / Audiveris 把图片识别成 MusicXML（这一步决定准确度）
2. music21 解析：每个声部的音高、起点、时值，处理连音线、和弦、变拍号、弱起小节
3. 输出 html / json / mid，并打印"可疑小节"（识别出的拍数和拍号对不上，多半是识别错了）

## 提高准确度
- 图片越清晰越好：建议宽度 ≥ 1500 px 或 300 dpi 的扫描/PDF 导出，不要用手机截图的小图。
- 先看终端里的"可疑小节"，再对照原谱改 MusicXML（MuseScore 可以直接打开修改），改完用 `python score2card.py 改好的.musicxml` 重新生成。
- oemer 推理比较吃内存（大图建议 8GB 以上内存）；Audiveris 对干净的印刷谱通常更准。

## 已知限制
- 时间格是十六分音符，三连音、更细的节奏会就近对齐（终端会提示数量）。
- 播放用的是简单的钢琴/弦乐合成音色，音高为乐谱记谱音高（移调乐器如萨克斯不会自动转成实际音高）。
