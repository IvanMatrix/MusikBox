#!/usr/bin/env python3
"""
score2card.py —— 乐谱图片 → 旋律信息 → 可在网页里播放的"琴谱卷帘卡片"

流程：
  1) OMR（光学乐谱识别）：把乐谱图片识别成 MusicXML（oemer / homr / audiveris 任选其一）
  2) 用 music21 读取 MusicXML，抽出每个声部的音高、起点、时值、小节长度
  3) 输出：
       <name>.html   可贴进 Blogger 的播放卡片（Web Audio，带钢琴卷帘、各声部开关）
       <name>.json   音符数据（midi 音高 / 起点 / 时值，单位=十六分音符）
       <name>.mid    MIDI 文件
       并在终端打印"可疑小节"（实际拍数和拍号不符），方便你对照原谱修正识别错误

用法示例：
  python score2card.py sheet.png                          # 图片 → 卡片（默认用 oemer 识别）
  python score2card.py sheet.png --engine homr            # 换识别引擎
  python score2card.py sheet.musicxml                     # 已经有 MusicXML/.mxl/.mid，跳过识别
  python score2card.py sheet.png --title "Звёздное лето" --tempo 120 -o out/starry
"""
import argparse
import glob
import json
import shutil
import subprocess
import sys
from pathlib import Path

STEP = 4  # 1 个四分音符 = 4 个"十六分音符步"

TEMPLATE = r"""<!--
  Blogger Component: Shostakovich - "Waltz No. 2" (Alto Sax part, m.1-36) Piano Roll Visualizer
  Designed for Blogger with isolated CSS and HTML5 Web Audio API.
-->

<div class="ssp-app">
  <style>
    /* 局部作用域与全局隔离，防止干扰 Blogger 主题 */
    .ssp-app {
      --ssp-bg-color: #121319;
      --ssp-panel-bg: #1a1c24;
      --ssp-accent-red: #ff3b30;
      --ssp-accent-gold: #ffcc00;
      --ssp-accent-cyan: #00d2ff;
      --ssp-text-main: #f0f2f5;
      --ssp-text-muted: #8a90a2;
      --ssp-border-color: #2e3240;

      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.6;
      color: var(--ssp-text-main);
      margin: 2em 0;
    }

    .ssp-app * {
      box-sizing: border-box;
    }

    .ssp-container {
      background: var(--ssp-panel-bg);
      border: 1px solid var(--ssp-border-color);
      border-radius: 12px;
      padding: 24px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.4);
    }

    .ssp-header {
      border-bottom: 1px solid var(--ssp-border-color);
      padding-bottom: 16px;
      margin-bottom: 20px;
    }

    .ssp-title {
      font-size: 1.35rem;
      color: var(--ssp-text-main);
      margin: 0;
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .ssp-badge {
      font-size: 0.75rem;
      background: var(--ssp-accent-red);
      color: #fff;
      padding: 2px 8px;
      border-radius: 4px;
      text-transform: uppercase;
      letter-spacing: 1px;
    }

    .ssp-subtitle {
      font-size: 0.88rem;
      color: var(--ssp-text-muted);
      margin-top: 6px;
      margin-bottom: 0;
    }

    .ssp-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      margin-bottom: 20px;
      background: rgba(0,0,0,0.25);
      padding: 12px 16px;
      border-radius: 8px;
    }

    .ssp-btn-primary {
      background: linear-gradient(135deg, var(--ssp-accent-red), #b30000);
      color: #ffffff !important;
      border: none;
      padding: 10px 20px;
      font-weight: bold;
      border-radius: 6px;
      cursor: pointer;
      transition: all 0.2s ease;
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.9rem;
    }

    .ssp-btn-primary:hover {
      transform: translateY(-1px);
      box-shadow: 0 4px 12px rgba(255, 59, 48, 0.4);
    }

    .ssp-tempo-control {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.85rem;
      color: var(--ssp-text-muted);
      margin-left: auto;
    }

    .ssp-tempo-control input[type="range"] {
      accent-color: var(--ssp-accent-gold);
      cursor: pointer;
    }

    .ssp-canvas-card {
      background: #0f1015;
      border: 1px solid var(--ssp-border-color);
      border-radius: 8px;
      padding: 14px;
      margin-bottom: 12px;
    }

    .ssp-canvas-card h3 {
      font-size: 0.85rem;
      color: var(--ssp-text-muted);
      margin-top: 0;
      margin-bottom: 10px;
      text-transform: uppercase;
      letter-spacing: 0.5px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
    }

    .ssp-legend {
      display: flex;
      gap: 14px;
      font-size: 0.8rem;
    }

    .ssp-legend-item {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .ssp-legend-color {
      width: 12px;
      height: 12px;
      border-radius: 2px;
    }

    .ssp-canvas-card canvas {
      width: 100%;
      height: auto;
      display: block;
      background: #090a0d;
      border-radius: 4px;
    }

    /* 当前 4 小节一页的小节显示 */
    .ssp-chord-display {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
      margin-bottom: 16px;
    }

    .ssp-chord-box {
      background: rgba(255,255,255,0.03);
      border: 1px solid var(--ssp-border-color);
      border-radius: 6px;
      padding: 10px;
      text-align: center;
      transition: all 0.2s ease;
    }

    .ssp-chord-box.active {
      border-color: var(--ssp-accent-gold);
      background: rgba(255, 204, 0, 0.1);
    }

    .ssp-chord-name {
      font-size: 0.95rem;
      font-weight: bold;
      color: var(--ssp-accent-gold);
      margin-bottom: 2px;
    }

    .ssp-chord-notes {
      font-size: 0.78rem;
      color: var(--ssp-text-muted);
      letter-spacing: 1px;
    }

    .ssp-foot {
      font-size: 0.78rem;
      color: var(--ssp-text-muted);
      margin: 0;
    }
  </style>

  <div class="ssp-container">
    <div class="ssp-header">
      <h3 class="ssp-title">
        __TITLE__
        <span class="ssp-badge">__BADGE__</span>
      </h3>
      <p class="ssp-subtitle">__SUBTITLE__</p>
    </div>

    <div class="ssp-controls">
      <button id="abPlayBtn" class="ssp-btn-primary">
        <svg id="abPlayIcon" width="16" height="16" viewBox="0 0 24 24" fill="currentColor"><path d="M8 5v14l11-7z"/></svg>
        <span id="abPlayText">播放乐谱 (Play Score)</span>
      </button>

      <div class="ssp-tempo-control" style="margin-left:0">
        <label for="abTimbre">音色</label>
        <select id="abTimbre"><option value="piano">钢琴</option><option value="string">弦乐</option></select>
      </div>

      <div class="ssp-tempo-control">
        <label for="abBpmSlider">♩ = <span id="abBpmVal">__BPM__</span></label>
        <input type="range" id="abBpmSlider" min="__BPMMIN__" max="__BPMMAX__" value="__BPM__">
      </div>
    </div>

    <!-- 当前页 4 个小节（每页 4 小节，共 9 页） -->
    <div class="ssp-chord-display" id="abBarDisplay"></div>

    <!-- 钢琴卷帘画布 -->
    <div class="ssp-canvas-card">
      <h3>
        琴谱卷帘 (Piano Roll)
        <div class="ssp-legend" id="abLegend"></div>
      </h3>
      <canvas id="abPianoRollCanvas" width="850" height="360"></canvas>
    </div>

    <p class="ssp-foot">__FOOT__</p>
  </div>

  <script>
    (function() {
      const DATA = __DATA__;
      const COLORS = ['#00d2ff','#ffcc00','#ff3b30','#4cd964','#c77dff','#ff9f1c'];
      const NAMES = ['C','C#','D','D#','E','F','F#','G','G#','A','A#','B'];
      const BPP = 4;                       // 每页小节数
      const bars = DATA.bars;              // [{start, len}]，单位：十六分音符
      const TOTAL_BARS = bars.length;
      const TOTAL = bars[TOTAL_BARS-1].start + bars[TOTAL_BARS-1].len;
      const nParts = DATA.parts.length;

      const barOf = new Array(TOTAL).fill(0);
      bars.forEach((b, i) => { for (let s = b.start; s < b.start + b.len; s++) barOf[s] = i; });
      const events = DATA.events.map(e => ({ p:e.p, midi:e.midi, start:e.start, dur:e.dur,
                                              bar: barOf[Math.min(e.start, TOTAL-1)], name: NAMES[e.midi % 12].replace('#','♯') }));
      // 和弦内音符越多，每个音越轻
      const grp = {};
      events.forEach(e => { const k = e.p + ':' + e.start; grp[k] = (grp[k] || 0) + 1; });
      events.forEach(e => { e.g = 0.2 / Math.sqrt(nParts) / Math.sqrt(grp[e.p + ':' + e.start]); });
      const eventAt = {};
      events.forEach(e => { (eventAt[e.start] = eventAt[e.start] || []).push(e); });
      const barNames = bars.map(() => []);
      events.slice().sort((a,b) => a.start - b.start).forEach(e => {
        const n = e.name.replace('♯','#');
        if (barNames[e.bar].indexOf(n) === -1) barNames[e.bar].push(n);
      });

      const PAGE_MAX = Math.max.apply(null, bars.map((_, i) => {
        const f = Math.floor(i / BPP) * BPP;
        let t = 0; for (let j = f; j < Math.min(f + BPP, TOTAL_BARS); j++) t += bars[j].len; return t;
      }));
      let minM = 200, maxM = 0;
      events.forEach(e => { minM = Math.min(minM, e.midi); maxM = Math.max(maxM, e.midi); });
      const MIN_MIDI = minM - 1, MAX_MIDI = maxM + 1;

      const muted = DATA.parts.map(() => false);
      let timbre = 'piano';
      let audioCtx = null, master = null, isPlaying = false;
      let currentStep = 0, nextNoteTime = 0, timerID = null, bpm = DATA.tempo;
      let visualQueue = [], activeStep = -1;

      // 图例（每个声部一个开关）
      const legend = document.getElementById('abLegend');
      DATA.parts.forEach((p, i) => {
        const lab = document.createElement('label');
        lab.className = 'ssp-legend-item'; lab.style.cursor = 'pointer';
        lab.innerHTML = '<input type="checkbox" checked><div class="ssp-legend-color" style="background:' +
                        COLORS[i % COLORS.length] + '"></div>' + p.name;
        lab.firstChild.addEventListener('change', e => { muted[i] = !e.target.checked; });
        legend.appendChild(lab);
      });

      function initAudio() {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
      }
      function midiToFreq(m) { return 440 * Math.pow(2, (m - 69) / 12); }

      const PARTIALS = [1,2,3,4,5,6], PAMPS = [1.0,0.55,0.28,0.16,0.08,0.04];
      function playPiano(freq, when, dur, gv) {
        const end = when + dur * 0.96, rel = 0.18;
        const f = audioCtx.createBiquadFilter();
        f.type = 'lowpass';
        f.frequency.setValueAtTime(Math.min(6000, 1200 + freq * 3), when);
        f.connect(master);
        PARTIALS.forEach((k, i) => {
          const fr = freq * k;
          if (fr > 9000) return;
          const o = audioCtx.createOscillator(), g = audioCtx.createGain();
          o.type = 'sine';
          o.frequency.setValueAtTime(fr, when);
          const peak = gv * 0.7 * PAMPS[i];
          const atEnd = peak * (0.45 / (1 + 0.8 * i));
          g.gain.setValueAtTime(0.0001, when);
          g.gain.linearRampToValueAtTime(peak, when + 0.008);
          g.gain.exponentialRampToValueAtTime(Math.max(atEnd, 0.0002), end);
          g.gain.exponentialRampToValueAtTime(0.0001, end + rel);
          o.connect(g); g.connect(f);
          o.start(when); o.stop(end + rel + 0.05);
        });
      }
      function playString(freq, when, dur, gv) {
        const end = when + dur * 0.97;
        const f = audioCtx.createBiquadFilter();
        f.type = 'lowpass';
        f.frequency.setValueAtTime(Math.min(4200, 900 + freq * 4), when);
        f.Q.setValueAtTime(0.7, when);
        const g = audioCtx.createGain();
        g.gain.setValueAtTime(0.0001, when);
        g.gain.linearRampToValueAtTime(gv * 0.8, when + 0.03);
        g.gain.setValueAtTime(gv * 0.7, Math.max(when + 0.04, end - 0.05));
        g.gain.linearRampToValueAtTime(0.0001, end + 0.06);
        [-6, 6].forEach(d => {
          const o = audioCtx.createOscillator();
          o.type = 'sawtooth';
          o.frequency.setValueAtTime(freq, when);
          o.detune.setValueAtTime(d, when);
          o.connect(f);
          o.start(when); o.stop(end + 0.1);
        });
        f.connect(g); g.connect(master);
      }

      function scheduler() {
        const stepDur = 60 / bpm / 4;   // 一个十六分音符
        while (nextNoteTime < audioCtx.currentTime + 0.12) {
          (eventAt[currentStep] || []).forEach(ev => {
            if (muted[ev.p]) return;
            (timbre === 'piano' ? playPiano : playString)(midiToFreq(ev.midi), nextNoteTime, ev.dur * stepDur, ev.g);
          });
          visualQueue.push({ step: currentStep, time: nextNoteTime });
          nextNoteTime += stepDur;
          currentStep = (currentStep + 1) % TOTAL;
        }
        timerID = setTimeout(scheduler, 25);
      }

      // ---------- 小节显示 ----------
      const barDisplay = document.getElementById('abBarDisplay');
      let shownPage = -1, shownActiveBar = -1;
      function renderBars(page) {
        let h = '';
        for (let i = 0; i < BPP; i++) {
          const b = page * BPP + i;
          if (b >= TOTAL_BARS) { h += '<div class="ssp-chord-box" style="visibility:hidden"></div>'; continue; }
          const n = barNames[b];
          const txt = n.length ? n.slice(0, 8).join(' ') + (n.length > 8 ? ' …' : '') : '休止';
          h += '<div class="ssp-chord-box" data-bar="' + b + '"><div class="ssp-chord-name">第 ' + (b+1) + ' 小节</div>' +
               '<div class="ssp-chord-notes">' + txt + '</div></div>';
        }
        barDisplay.innerHTML = h;
        shownPage = page; shownActiveBar = -1;
      }
      function setActiveBar(bar) {
        if (bar === shownActiveBar) return;
        shownActiveBar = bar;
        Array.prototype.forEach.call(barDisplay.children, el => {
          el.classList.toggle('active', parseInt(el.getAttribute('data-bar'),10) === bar);
        });
      }

      // ---------- 钢琴卷帘 ----------
      const canvas = document.getElementById('abPianoRollCanvas');
      const ctx = canvas.getContext('2d');
      canvas.height = Math.max(220, Math.min(420, (MAX_MIDI - MIN_MIDI + 1) * 9));

      function drawPianoRoll() {
        const w = canvas.width, h = canvas.height, L = 34;
        const rows = MAX_MIDI - MIN_MIDI + 1, rowH = h / rows;
        const gridW = w - L, stepW = gridW / PAGE_MAX;

        if (audioCtx && isPlaying) {
          const now = audioCtx.currentTime;
          while (visualQueue.length && visualQueue[0].time <= now) activeStep = visualQueue.shift().step;
        }
        const activeBar = activeStep >= 0 ? barOf[activeStep] : 0;
        const page = Math.floor(activeBar / BPP);
        const firstBar = page * BPP;
        const lastBar = Math.min(firstBar + BPP, TOTAL_BARS) - 1;
        const pageStart = bars[firstBar].start;
        const pageLen = bars[lastBar].start + bars[lastBar].len - pageStart;
        if (page !== shownPage) renderBars(page);
        setActiveBar(activeStep >= 0 ? activeBar : -1);

        ctx.clearRect(0, 0, w, h);
        const yOf = m => h - (m - MIN_MIDI + 1) * rowH;

        for (let m = MIN_MIDI; m <= MAX_MIDI; m++) {
          const pc = m % 12, y = yOf(m), black = [1,3,6,8,10].indexOf(pc) !== -1;
          ctx.fillStyle = black ? '#0b0c10' : '#12141b';
          ctx.fillRect(L, y, pageLen * stepW, rowH);
          if (!black && (rowH >= 9 || pc === 0)) {
            ctx.fillStyle = '#8a90a2'; ctx.font = '9px sans-serif'; ctx.textAlign = 'left';
            ctx.fillText(NAMES[pc] + (Math.floor(m/12) - 1), 4, y + rowH - 2);
          }
          if (pc === 0) {
            ctx.strokeStyle = '#2b3042'; ctx.lineWidth = 1;
            ctx.beginPath(); ctx.moveTo(L, y + rowH); ctx.lineTo(L + pageLen * stepW, y + rowH); ctx.stroke();
          }
        }
        for (let b = firstBar; b <= lastBar; b++) {
          for (let i = 0; i < bars[b].len; i += 2) {
            const x = L + (bars[b].start - pageStart + i) * stepW;
            if (i === 0) { ctx.strokeStyle = '#3b4055'; ctx.lineWidth = 2; }
            else if (i % 4 === 0) { ctx.strokeStyle = '#232736'; ctx.lineWidth = 1; }
            else { ctx.strokeStyle = '#171a24'; ctx.lineWidth = 1; }
            ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, h); ctx.stroke();
          }
          ctx.fillStyle = '#8a90a2'; ctx.font = '10px sans-serif'; ctx.textAlign = 'left';
          ctx.fillText('m.' + (b + 1), L + (bars[b].start - pageStart) * stepW + 4, 11);
        }
        const endX = L + pageLen * stepW;
        ctx.strokeStyle = '#3b4055'; ctx.lineWidth = 2;
        ctx.beginPath(); ctx.moveTo(endX, 0); ctx.lineTo(endX, h); ctx.stroke();

        events.forEach(ev => {
          if (ev.bar < firstBar || ev.bar > lastBar) return;
          const x = L + (ev.start - pageStart) * stepW + 1;
          const y = yOf(ev.midi);
          const nw = Math.min(ev.dur, pageStart + pageLen - ev.start) * stepW - 2;
          const on = isPlaying && activeStep >= ev.start && activeStep < ev.start + ev.dur;
          ctx.globalAlpha = muted[ev.p] ? 0.15 : 1;
          ctx.fillStyle = on ? '#ffffff' : COLORS[ev.p % COLORS.length];
          ctx.fillRect(x, y + 1, nw, Math.max(rowH - 2, 3));
          if (nw >= 20 && rowH >= 9 && !on) {
            ctx.fillStyle = '#04222b'; ctx.font = 'bold 10px sans-serif'; ctx.textAlign = 'left';
            ctx.fillText(ev.name, x + 3, y + rowH - 2);
          }
        });
        ctx.globalAlpha = 1;
        if (isPlaying && activeStep >= pageStart && activeStep < pageStart + pageLen) {
          const cx = L + (activeStep - pageStart) * stepW;
          ctx.fillStyle = 'rgba(255,255,255,0.18)'; ctx.fillRect(cx, 0, stepW, h);
          ctx.fillStyle = '#ffffff'; ctx.fillRect(cx, 0, 2, h);
        }
        requestAnimationFrame(drawPianoRoll);
      }

      // ---------- 控制 ----------
      const playBtn = document.getElementById('abPlayBtn');
      playBtn.addEventListener('click', () => {
        initAudio();
        if (audioCtx.state === 'suspended') audioCtx.resume();
        isPlaying = !isPlaying;
        if (isPlaying) {
          master = audioCtx.createGain();
          master.gain.setValueAtTime(1, audioCtx.currentTime);
          master.connect(audioCtx.destination);
          visualQueue = []; activeStep = -1; currentStep = 0;
          nextNoteTime = audioCtx.currentTime + 0.05;
          scheduler();
          playBtn.style.background = 'linear-gradient(135deg, #4cd964, #2b8a3e)';
          document.getElementById('abPlayText').innerText = '停止 (Stop)';
        } else {
          clearTimeout(timerID);
          if (master) {
            master.gain.cancelScheduledValues(audioCtx.currentTime);
            master.gain.setTargetAtTime(0, audioCtx.currentTime, 0.03);
          }
          visualQueue = []; activeStep = -1;
          playBtn.style.background = 'linear-gradient(135deg, var(--ssp-accent-red), #b30000)';
          document.getElementById('abPlayText').innerText = '播放乐谱 (Play Score)';
        }
      });
      document.getElementById('abBpmSlider').addEventListener('input', e => {
        bpm = parseInt(e.target.value, 10);
        document.getElementById('abBpmVal').innerText = bpm;
      });
      document.getElementById('abTimbre').addEventListener('change', e => { timbre = e.target.value; });

      renderBars(0);
      drawPianoRoll();
    })();
  </script>
</div>
"""


# ---------------------------------------------------------------- 1. OMR
def run_omr(image: Path, engine: str, workdir: Path) -> Path:
    workdir.mkdir(parents=True, exist_ok=True)
    if engine == "oemer":
        exe = shutil.which("oemer")
        if not exe:
            sys.exit("找不到 oemer：先运行  pip install oemer")
        cmd = [exe, str(image), "-o", str(workdir)]
    elif engine == "homr":
        exe = shutil.which("homr")
        if not exe:
            sys.exit("找不到 homr：先运行  pip install homr")
        # homr 会把 .musicxml 写在图片旁边，先复制一份到工作目录
        tmp = workdir / image.name
        shutil.copy(image, tmp)
        image = tmp
        cmd = [exe, str(image)]
    elif engine == "audiveris":
        exe = shutil.which("audiveris") or shutil.which("Audiveris")
        if not exe:
            sys.exit("找不到 Audiveris：请安装 https://github.com/Audiveris/audiveris 并加入 PATH")
        cmd = [exe, "-batch", "-export", "-output", str(workdir), str(image)]
    else:
        sys.exit(f"未知引擎：{engine}")
    print("[1/3] 乐谱识别：", " ".join(cmd))
    subprocess.run(cmd, check=True)
    found = []
    for pat in ("*.musicxml", "*.mxl", "*.xml"):
        found += glob.glob(str(workdir / "**" / pat), recursive=True)
    if not found:
        sys.exit("识别结束，但没有找到 MusicXML 输出，请检查上面的报错信息。")
    found.sort(key=lambda p: Path(p).stat().st_mtime, reverse=True)
    return Path(found[0])


# ---------------------------------------------------------------- 2. 解析
def extract(score_path: Path, expand_repeats: bool, tempo_arg):
    from music21 import chord, converter, note, stream, tempo as m21tempo

    score = converter.parse(str(score_path))
    if expand_repeats:
        try:
            score = score.expandRepeats()
        except Exception as e:  # 反复记号识别不全时常见
            print("  （反复记号展开失败，按原样读取：", e, "）")

    parts = list(score.parts) or [score]

    # --- 小节：用第一个声部的小节偏移量，能处理弱起小节和变拍号
    first = parts[0]
    measures = list(first.getElementsByClass(stream.Measure))
    bars, suspicious = [], []
    if measures:
        ends = [m.offset for m in measures[1:]] + [first.highestTime]
        for i, (m, end) in enumerate(zip(measures, ends)):
            start_s = int(round(m.offset * STEP))
            len_s = max(1, int(round((end - m.offset) * STEP)))
            bars.append({"start": start_s, "len": len_s})
            try:
                nominal = m.barDuration.quarterLength
                actual = max(
                    (p_m.highestTime for p_m in [pt.measure(m.number) for pt in parts] if p_m is not None),
                    default=0,
                )
                if i not in (0, len(measures) - 1) and abs(nominal - actual) > 0.01:
                    suspicious.append((i + 1, nominal, actual))
            except Exception:
                pass
    else:
        total = int(round(first.highestTime * STEP))
        n = max(1, total // 16)
        bars = [{"start": k * 16, "len": 16} for k in range(n)]

    # --- 音符
    events, off_grid = [], 0
    part_info = []
    for pi, part in enumerate(parts):
        name = (part.partName or f"声部 {pi + 1}")
        part_info.append({"name": str(name)})
        try:
            p = part.stripTies()
        except Exception:
            p = part
        flat = p.flatten() if hasattr(p, "flatten") else p.flat
        for el in flat.notes:
            if el.duration.isGrace:
                continue
            raw = el.offset * STEP
            start = int(round(raw))
            if abs(raw - start) > 0.05:
                off_grid += 1
            dur = max(1, int(round(el.duration.quarterLength * STEP)))
            pitches = el.pitches if isinstance(el, chord.Chord) else [el.pitch]
            for pt in pitches:
                events.append({"p": pi, "midi": int(pt.midi), "start": start, "dur": dur})

    events.sort(key=lambda e: (e["start"], e["p"], e["midi"]))
    # 去重
    seen, uniq = set(), []
    for e in events:
        k = (e["p"], e["midi"], e["start"])
        if k not in seen:
            seen.add(k)
            uniq.append(e)
    events = uniq

    # 保证小节覆盖到最后一个音符
    if events:
        last_end = max(e["start"] + e["dur"] for e in events)
        cover = bars[-1]["start"] + bars[-1]["len"]
        if last_end > cover:
            bars[-1]["len"] += last_end - cover

    # 速度
    bpm = tempo_arg
    if bpm is None:
        bpm = 120
        try:
            for mm in score.flatten().getElementsByClass(m21tempo.MetronomeMark):
                q = mm.getQuarterBPM()
                if q:
                    bpm = int(round(q))
                    break
        except Exception:
            pass

    title = None
    if score.metadata is not None and score.metadata.title:
        title = str(score.metadata.title)

    data = {"tempo": int(bpm), "parts": part_info, "bars": bars, "events": events}
    return score, data, title, suspicious, off_grid


# ---------------------------------------------------------------- 3. 输出
def build_html(data, title, subtitle, badge, foot):
    bpm = data["tempo"]
    payload = json.dumps(data, ensure_ascii=False).replace("</", "<\\/")
    html = TEMPLATE
    html = html.replace("__DATA__", payload)
    html = html.replace("__TITLE__", title)
    html = html.replace("__BADGE__", badge)
    html = html.replace("__SUBTITLE__", subtitle)
    html = html.replace("__FOOT__", foot)
    html = html.replace("__BPMMIN__", str(max(40, int(bpm * 0.6))))
    html = html.replace("__BPMMAX__", str(int(bpm * 1.6)))
    html = html.replace("__BPM__", str(bpm))
    return html


def main():
    ap = argparse.ArgumentParser(description="乐谱图片 → 旋律信息 → 播放卡片")
    ap.add_argument("input", help="乐谱图片（png/jpg/pdf）或已有的 MusicXML/.mxl/.mid 文件")
    ap.add_argument("-o", "--out", help="输出文件名前缀（默认与输入同名）")
    ap.add_argument("--engine", default="oemer", choices=["oemer", "homr", "audiveris"], help="识别引擎")
    ap.add_argument("--title", help="卡片标题（默认取乐谱里的标题）")
    ap.add_argument("--subtitle", default="", help="副标题")
    ap.add_argument("--badge", default="OMR", help="标题右侧的小标签")
    ap.add_argument("--tempo", type=int, help="速度（每分钟四分音符数），默认读乐谱，读不到则 120")
    ap.add_argument("--no-repeats", action="store_true", help="不展开反复记号")
    args = ap.parse_args()

    src = Path(args.input)
    if not src.exists():
        sys.exit(f"文件不存在：{src}")
    prefix = Path(args.out) if args.out else src.with_suffix("")
    prefix.parent.mkdir(parents=True, exist_ok=True)

    if src.suffix.lower() in (".musicxml", ".xml", ".mxl", ".mid", ".midi"):
        xml = src
        print("[1/3] 已是乐谱文件，跳过识别")
    else:
        xml = run_omr(src, args.engine, prefix.parent / (prefix.name + "_omr"))
        print("      识别结果：", xml)

    print("[2/3] 解析音符 …")
    score, data, title, suspicious, off_grid = extract(xml, not args.no_repeats, args.tempo)
    title = args.title or title or prefix.name
    print(f"      声部 {len(data['parts'])} 个，小节 {len(data['bars'])} 个，音符 {len(data['events'])} 个，速度 ♩={data['tempo']}")
    if off_grid:
        print(f"      注意：有 {off_grid} 个音不在十六分音符格上（连音/三连音等），已就近对齐")
    if suspicious:
        print("      可疑小节（实际拍数 ≠ 拍号，多半是识别错了，请对照原谱检查）：")
        for n, nom, act in suspicious[:30]:
            print(f"        第 {n} 小节：应为 {nom:g} 拍，识别出 {act:g} 拍")

    print("[3/3] 写出文件 …")
    foot = "音符由乐谱识别（OMR）自动生成，个别音高或节奏可能有出入；可勾选/取消各声部单独听。"
    html = build_html(data, title, args.subtitle or f"{len(data['bars'])} 小节 · {len(data['parts'])} 个声部", args.badge, foot)
    Path(str(prefix) + ".html").write_text(html, encoding="utf-8")
    Path(str(prefix) + ".json").write_text(json.dumps(data, ensure_ascii=False, indent=1), encoding="utf-8")
    try:
        score.write("midi", fp=str(prefix) + ".mid")
    except Exception as e:
        print("      MIDI 导出失败：", e)
    print("完成：", str(prefix) + ".html", "/ .json / .mid")


if __name__ == "__main__":
    main()
