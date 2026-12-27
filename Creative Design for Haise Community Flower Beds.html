<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>海丝社区花坛创意设计</title>
<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/css2?family=Noto+Serif+SC:wght@600;700;900&family=Noto+Sans+SC:wght@400;500;700;900&display=swap">
<style>
  :root{
    --paper:#ffffff;
    --outer:#eef5ff;
    --card:#ffffff;
    --ink:#172033;
    --ink-soft:#64748b;
    --gold:#2457c5;
    --jade:#2457c5;
    --line:#dbe4ef;
    --yellow:#e8f1ff;
    --warn:#dc2626;
    --blue:#2563eb;
    --blue-dark:#1744ad;
    --blue-soft:#eaf2ff;
    --radius:14px;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%;overflow:hidden}
  body{
    background:var(--paper);
    color:var(--ink);
    font-family:"Noto Sans SC","PingFang SC","Microsoft YaHei",sans-serif;
    -webkit-font-smoothing:antialiased;
    position:relative;
  }

  /* ===== 固定 1600×900 设计稿，JS 等比缩放居中（任何窗口都完整不裁切） ===== */
  .stage{
    position:absolute;left:50%;top:50%;
    width:1600px;height:748px;
    margin-left:-800px;margin-top:-374px;
    transform-origin:center center;
    display:flex;flex-direction:column;
    gap:12px;
    padding:22px;
    overflow:hidden;
  }
  header.head{flex:0 0 auto;display:flex;align-items:center;justify-content:space-between;gap:24px;min-height:76px;padding:0 6px}
  header.head h1{
    margin:0;color:var(--blue-dark);font-size:28px;font-weight:900;
    letter-spacing:1px;line-height:1.2;white-space:nowrap;
  }
  .head-info{display:flex;align-items:center;gap:18px;flex:0 0 auto}
  .head-info .id-field{width:205px;gap:8px;padding:8px 12px;border:2px solid #93c5fd;border-radius:12px;background:#f0f7ff;box-shadow:0 2px 8px rgba(37,99,235,.08)}
  .head-info .id-field:first-child{width:225px}
  .head-info .id-k{font-size:24px;font-weight:800;color:#1744ad;white-space:nowrap}
  .head-info input{font-size:24px;font-weight:700;padding:4px 2px;color:#172033}
  .head-info input::placeholder{color:#8aa4c8;font-weight:500}

  /* ===== 主体：左画布 | 右列(参数 + 记录) ===== */
  .grid{
    flex:1;min-height:0;
    display:grid;
    grid-template-columns:1.18fr .92fr;
    gap:18px;
    padding:16px;
    border:2px solid var(--line);
    border-radius:22px;
    background:var(--outer);
  }
  .right-col{display:flex;flex-direction:column;gap:14px;min-height:0;min-width:0}
  .right-col .control-card{flex:0 0 auto}
  .right-col .record-card{flex:1 1 auto}
  .card{
    background:var(--card);
    border:1.5px solid var(--line);
    border-radius:var(--radius);
    padding:13px 15px;
    min-height:0;min-width:0;
    display:flex;flex-direction:column;
    overflow:hidden;
  }
  .card h2{font-size:17px;font-weight:700;color:var(--gold);margin-bottom:8px;letter-spacing:1px;flex:0 0 auto}

  /* 左：画布 */
  .canvas-card{padding:0;position:relative}
  #stage{display:block;width:100%;height:100%;touch-action:none;cursor:grab}
  #stage.dragging{cursor:grabbing}

  /* 参数：半径输入 */
  .input-row{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:10px;flex:0 0 auto;width:100%;min-width:0}
  .field{display:flex;flex-direction:column;gap:4px;min-width:0}
  .field label{font-size:12.5px;color:var(--ink-soft);white-space:nowrap}
  .input-wrap{
    display:flex;align-items:center;gap:7px;
    background:#f8fbff;border:1.5px solid var(--line);
    border-radius:10px;padding:0 11px;min-height:34px;min-width:0;
  }
  .input-wrap:focus-within{border-color:var(--gold)}
  .input-wrap input{
    flex:1 1 auto;width:100%;min-width:0;border:0;outline:0;background:transparent;
    font-family:inherit;font-size:16px;font-weight:700;color:var(--ink);
    font-variant-numeric:tabular-nums;
  }
  .input-wrap .unit{flex:0 0 auto;font-size:12px;color:var(--ink-soft)}

  .seg-label{font-size:12px;color:var(--ink-soft);margin:6px 0 4px;flex:0 0 auto}
  .seg{display:flex;gap:8px;flex:0 0 auto;flex-wrap:wrap}
  .seg-btn{
    flex:1 1 0;min-width:0;border:1.5px solid var(--line);background:#f8fbff;color:var(--ink);
    border-radius:10px;padding:6px 8px;font-family:inherit;font-size:13px;cursor:pointer;
    display:flex;align-items:center;justify-content:center;gap:6px;
    transition:background .15s,border-color .15s,color .15s;
  }
  .seg-btn:hover{background:#e4efff;border-color:var(--blue)}
  .seg-btn.active{background:var(--blue);border-color:var(--blue);color:#fff}

  /* 配色色卡（固定搭配） */
  .swatches{display:flex;gap:9px;flex:0 0 auto;align-items:center;flex-wrap:wrap}
  .swatch{
    width:30px;height:30px;border-radius:50%;cursor:pointer;
    border:3px solid transparent;outline:1.5px solid var(--line);
    transition:transform .15s,border-color .15s;
  }
  .swatch:hover{transform:scale(1.06)}
  .swatch.active{border-color:var(--blue);outline-color:var(--blue)}

  /* 操作按钮 */
  .btn-row{display:flex;gap:10px;flex:0 0 auto;margin-top:10px}
  .btn{
    flex:1 1 0;border:1.5px solid var(--blue);background:var(--blue-soft);color:var(--blue-dark);
    border-radius:10px;padding:8px 12px;font-family:inherit;font-size:13.5px;font-weight:700;cursor:pointer;
    transition:background .15s;
  }
  .btn:hover{background:#d9e9ff}
  .btn.primary{background:var(--blue);border-color:var(--blue);color:#fff}
  .btn.primary:hover{background:var(--blue-dark)}
  /* 提交按钮与「重置画布」同款描边样式，仅保留禁用态 */
  .btn.submit:disabled{opacity:.6;cursor:not-allowed}
  .submit-status{margin-top:8px;font-size:13px;line-height:1.5;min-height:18px}
  .submit-status.ok{color:#0b8043}
  .submit-status.err{color:#dc2626}
  .submit-status.info{color:#2563eb}

  /* 数据记录：填写栏 */
  .id-row{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px;flex:0 0 auto;margin-bottom:8px}
  .id-field{display:flex;align-items:center;gap:7px;min-width:0}
  .id-field .id-k{font-size:13px;color:var(--ink-soft);flex:0 0 auto;white-space:nowrap}
  .id-field input{
    flex:1 1 auto;width:100%;min-width:0;border:0;border-bottom:1.5px dashed var(--line);
    outline:0;background:transparent;padding:3px 4px;
    font-family:inherit;font-size:14.5px;color:var(--ink);
  }
  .id-field input:focus{border-bottom-color:var(--gold)}

  /* 数据记录 */
  .record-grid{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px;flex:0 0 auto}
  .rec-cell{background:#f8fbff;border:1px solid var(--line);border-radius:10px;padding:8px 10px}
  .rec-cell .k{font-size:12.5px;color:var(--ink-soft)}
  .rec-cell .v{font-size:18px;font-weight:800;margin-top:2px;font-variant-numeric:tabular-nums;color:var(--blue)}
  .rec-cell .v.small{font-size:14px;line-height:1.35}
  .rec-cell .v .unit{font-size:.55em;font-weight:700;margin-left:3px}
  .formula{margin-top:8px;font-size:13px;color:var(--ink-soft);line-height:1.55;flex:0 0 auto}
  .inner-area{margin-top:4px;font-size:12.5px;color:var(--ink-soft);line-height:1.5}
  .layout-state{margin-top:7px;display:flex;align-items:center;gap:9px;flex:0 0 auto;font-size:13.5px;color:var(--ink-soft)}
  .state-tag{
    padding:5px 13px;border-radius:999px;font-size:13.5px;font-weight:700;
    border:1.5px solid var(--line);background:var(--paper);color:var(--ink-soft);white-space:nowrap;
  }
  .state-tag.on-center{background:rgba(37,99,235,.12);border-color:var(--blue);color:var(--blue)}
  .state-tag.on-ecc{background:rgba(37,99,235,.12);border-color:var(--blue);color:var(--blue)}
  .err-msg{margin-top:6px;font-size:12.5px;color:var(--warn);font-weight:700;display:none;flex:0 0 auto}
  .err-msg.show{display:block}
</style>
</head>
<body>
  <div class="stage" id="stageBox" style="transform: scale(0.59625);">
    <header class="head">
      <h1 style="font-size: 45px">海丝社区花坛创意设计</h1>
      <div class="head-info">
        <div class="id-field">
          <span class="id-k">班级</span>
          <input id="stuClass" type="text" placeholder="填写班级" autocomplete="off">
        </div>
        <div class="id-field">
          <span class="id-k">姓名</span>
          <input id="stuName" type="text" placeholder="填写姓名" autocomplete="off">
        </div>
        <div class="id-field">
          <span class="id-k">学号</span>
          <input id="stuNo" type="text" inputmode="numeric" pattern="[0-9]*" placeholder="填写学号" autocomplete="off">
        </div>
      </div>
    </header>
    <main class="grid">
      <!-- 左：花坛预览画布 -->
      <section class="card canvas-card">
        <canvas id="stage" aria-label="花坛设计画布" width="629" height="433"></canvas>
      </section>

      <div class="right-col">
        <!-- 上：设计参数 -->
        <section class="card control-card">
          <h2>设计参数</h2>

          <div class="input-row">
            <div class="field">
              <label for="inputR">外圆半径 R</label>
              <div class="input-wrap">
                <input id="inputR" type="number" min="0.1" step="0.1" value="6">
                <span class="unit">cm</span>
              </div>
            </div>
            <div class="field">
              <label for="inputr">内圆半径 r</label>
              <div class="input-wrap">
                <input id="inputr" type="number" min="0.1" step="0.1" value="3">
                <span class="unit">cm</span>
              </div>
            </div>
          </div>

          <div class="seg-label">布局方式</div>
          <div class="seg" id="layoutBtns">
            <button class="seg-btn active" data-layout="center">同心花坛</button>
            <button class="seg-btn" data-layout="eccentric">偏心花坛</button>
          </div>

          <div class="seg-label">环带纹样</div>
          <div class="seg" id="patternBtns">
            <button class="seg-btn" data-pattern="none">纯色</button>
            <button class="seg-btn" data-pattern="wave">波浪纹</button>
            <button class="seg-btn active" data-pattern="scroll">卷草纹</button>
            <button class="seg-btn" data-pattern="dots">点饰</button>
            <button class="seg-btn" data-pattern="huiwen">回纹</button>
          </div>

          <div class="seg-label">花坛搭配（蓝色为主圆）</div>
          <div class="swatches" id="swatches"><div class="swatch active" title="深海蓝" style="background: rgb(29, 78, 216);"></div><div class="swatch" title="晴空蓝" style="background: rgb(59, 130, 246);"></div><div class="swatch" title="湖水蓝" style="background: rgb(14, 165, 233);"></div><div class="swatch" title="靛青蓝" style="background: rgb(67, 56, 202);"></div><div class="swatch" title="薄雾蓝" style="background: rgb(96, 165, 250);"></div><div class="swatch" title="藏青蓝" style="background: rgb(30, 58, 138);"></div></div>

          <div class="btn-row">
            <button class="btn" id="resetBtn">重置画布</button>
            <button class="btn submit" id="submitBtn">提交设计</button>
          </div>
          <div class="submit-status" id="submitStatus" role="status" aria-live="polite"></div>
        </section>

        <!-- 下：数据记录 -->
        <section class="card record-card">
          <h2>数据记录</h2>
          <div class="record-grid">
            <div class="rec-cell">
              <div class="k">外圆半径 R</div>
              <div class="v"><span id="rOut">6</span><span class="unit">cm</span></div>
            </div>
            <div class="rec-cell">
              <div class="k">内圆半径 r</div>
              <div class="v small" id="rInCell">r = 3 cm</div>
            </div>
            <div class="rec-cell">
              <div class="k">环宽 R − r</div>
              <div class="v"><span id="ringW">3</span><span class="unit">cm</span></div>
            </div>
            <div class="rec-cell">
              <div class="k">花坛面积 S</div>
              <div class="v"><span id="areaVal">84.78</span><span class="unit">cm²</span></div>
            </div>
          </div>
          <div class="formula" id="formulaLine">S = π × (R² − r²) = 3.14 × (6² − 3²) = 3.14 × 27 = <strong>84.78 cm²</strong></div>
          <div class="formula inner-area" id="innerAreaLine">内圆面积：S₁ = 3.14 × 3² = 28.26 cm²</div>
          <div class="layout-state">
            布局：<span class="state-tag on-ecc" id="stateVal">偏心花坛</span>
          </div>
          <div class="err-msg" id="tip"></div>
        </section>
      </div>
    </main>
  </div>

<script>
(function(){
  "use strict";
  var PI = 3.14;
  var DESIGN_W = 1600, DESIGN_H = 748;

  /* ===== 预设配色：band 主圆(环带)绿色 / pattern 纹样点缀 / core 内圆浅色 ===== */
  var SCHEMES = [
    {name:'深海蓝', band:'#1d4ed8', core:'#ffffff', pattern:'#bfdbfe', edge:'#1744ad'},
    {name:'晴空蓝', band:'#3b82f6', core:'#f8fbff', pattern:'#dbeafe', edge:'#2563eb'},
    {name:'湖水蓝', band:'#0ea5e9', core:'#f0f9ff', pattern:'#bae6fd', edge:'#0369a1'},
    {name:'靛青蓝', band:'#4338ca', core:'#f8faff', pattern:'#c7d2fe', edge:'#3730a3'},
    {name:'薄雾蓝', band:'#60a5fa', core:'#ffffff', pattern:'#eff6ff', edge:'#2563eb'},
    {name:'藏青蓝', band:'#1e3a8a', core:'#eef5ff', pattern:'#93c5fd', edge:'#172554'}
  ];

  /* ===== 固定设计稿等比缩放 ===== */
  var stageBox = document.getElementById('stageBox');
  function fitStage(){
    var s = Math.min(window.innerWidth / DESIGN_W, window.innerHeight / DESIGN_H);
    stageBox.style.transform = 'scale(' + s + ')';
  }
  window.addEventListener('resize', fitStage);
  fitStage();

  var canvas = document.getElementById('stage');
  var ctx = canvas.getContext('2d');
  var inputR = document.getElementById('inputR');
  var inputr = document.getElementById('inputr');
  var tip = document.getElementById('tip');
  var rOut = document.getElementById('rOut');
  var rInCell = document.getElementById('rInCell');
  var ringW = document.getElementById('ringW');
  var areaVal = document.getElementById('areaVal');
  var formulaLine = document.getElementById('formulaLine');
  var innerAreaLine = document.getElementById('innerAreaLine');
  var stateVal = document.getElementById('stateVal');
  var layoutBtns = Array.prototype.slice.call(document.querySelectorAll('#layoutBtns .seg-btn'));
  var patternBtns = Array.prototype.slice.call(document.querySelectorAll('#patternBtns .seg-btn'));
  var swatchBox = document.getElementById('swatches');
  var resetBtn = document.getElementById('resetBtn');

  /* ===== 状态（单内圆） ===== */
  var R = 6, r = 3;
  var hole = {x:0, y:0};
  var W = 0, H = 0, dpr = 1;
  var cx = 0, cy = 0, scale = 1;
  var dragging = false, dragOffsetX = 0, dragOffsetY = 0;
  var animId = null;
  var schemeIdx = 0;
  var pattern = 'scroll';
  var layoutMode = 'center';

  function currentScheme(){ return SCHEMES[schemeIdx]; }

  /* ===== 画布尺寸与高清适配 ===== */
  function resize(){
    var rect = canvas.parentElement.getBoundingClientRect();
    W = Math.max(50, rect.width);
    H = Math.max(50, rect.height);
    dpr = Math.min(window.devicePixelRatio || 1, 2);
    canvas.width = Math.round(W * dpr);
    canvas.height = Math.round(H * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    cx = W / 2; cy = H / 2;
    computeScale();
    var c = clampInner(hole.x, hole.y);
    hole.x = c.x; hole.y = c.y;
    draw();
  }
  function computeScale(){
    var margin = Math.min(W, H) * 0.05 + 8;
    var fit = Math.min(W, H) / 2 - margin;
    scale = Math.max(1, fit / Math.max(R, 0.1));
  }

  /* ===== 校验 ===== */
  function validate(){
    var rv = parseFloat(inputR.value);
    var rvv = parseFloat(inputr.value);
    if(!isFinite(rv) || !isFinite(rvv) || rv <= 0 || rvv <= 0){
      tip.textContent = '半径必须是大于 0 的数字';
      tip.classList.add('show'); return null;
    }
    if(rvv >= rv){
      tip.textContent = '内圆半径 r 必须小于外圆半径 R';
      tip.classList.add('show'); return null;
    }
    tip.classList.remove('show');
    return {R:rv, r:rvv};
  }

  function maxDistPx(){ return (R - r) * scale; }
  function clampInner(x, y){
    var dx = x - cx, dy = y - cy;
    var d = Math.hypot(dx, dy);
    var maxD = maxDistPx();
    if(d > maxD){
      if(d === 0){ dx = maxD; dy = 0; }
      else { dx = dx / d * maxD; dy = dy / d * maxD; }
      return {x:cx + dx, y:cy + dy};
    }
    return {x:x, y:y};
  }

  /* ===== 纹样绘制（画在 rpx ~ Rpx 环带内） ===== */
  function drawPattern(style, rpx, Rpx, color){
    if(style === 'none') return;
    var mid = (rpx + Rpx) / 2;
    var band = Rpx - rpx;
    var i;

    if(style === 'wave'){
      ctx.strokeStyle = color; ctx.lineWidth = 1.4;
      ctx.setLineDash([7, 6]);
      [rpx + band * 0.32, rpx + band * 0.68].forEach(function(rad){
        ctx.beginPath(); ctx.arc(cx, cy, rad, 0, Math.PI * 2); ctx.stroke();
      });
      ctx.setLineDash([]);
    } else if(style === 'scroll'){
      var N = 14;
      ctx.fillStyle = color;
      for(i = 0; i < N; i++){
        var ang = (i / N) * Math.PI * 2;
        var rad = (i % 2 === 0) ? rpx + band * 0.30 : rpx + band * 0.72;
        var x = cx + Math.cos(ang) * rad;
        var y = cy + Math.sin(ang) * rad;
        ctx.save(); ctx.translate(x, y); ctx.rotate(ang + Math.PI / 2);
        ctx.beginPath();
        ctx.ellipse(0, 0, Math.max(3, rpx * 0.07), Math.max(6, rpx * 0.16), 0, 0, Math.PI * 2);
        ctx.fill(); ctx.restore();
      }
    } else if(style === 'dots'){
      ctx.fillStyle = color;
      var M = 12;
      for(i = 0; i < M; i++){
        var a1 = (i / M) * Math.PI * 2;
        var x1 = cx + Math.cos(a1) * (rpx + band * 0.30);
        var y1 = cy + Math.sin(a1) * (rpx + band * 0.30);
        ctx.beginPath(); ctx.arc(x1, y1, Math.max(2.5, rpx * 0.05), 0, Math.PI * 2); ctx.fill();
        var a2 = a1 + Math.PI / M;
        var x2 = cx + Math.cos(a2) * (rpx + band * 0.70);
        var y2 = cy + Math.sin(a2) * (rpx + band * 0.70);
        ctx.beginPath(); ctx.arc(x2, y2, Math.max(2.5, rpx * 0.05), 0, Math.PI * 2); ctx.fill();
      }
    } else if(style === 'huiwen'){
      ctx.strokeStyle = color; ctx.lineWidth = 1.3;
      var K = 10;
      for(i = 0; i < K; i++){
        var a = (i / K) * Math.PI * 2;
        var rad = mid;
        var x = cx + Math.cos(a) * rad;
        var y = cy + Math.sin(a) * rad;
        ctx.save(); ctx.translate(x, y); ctx.rotate(a + Math.PI / 2);
        var s = Math.max(6, band * 0.22);
        ctx.strokeRect(-s/2, -s/2, s, s);
        ctx.beginPath();
        ctx.moveTo(-s*0.18, -s*0.18); ctx.lineTo(s*0.18, -s*0.18); ctx.lineTo(s*0.18, s*0.18);
        ctx.stroke();
        ctx.restore();
      }
    }
  }

  /* ===== 绘制 ===== */
  function draw(){
    var sch = currentScheme();
    ctx.clearRect(0, 0, W, H);
    var Rpx = R * scale, rpx = r * scale;

    // 外圆空地底
    ctx.beginPath();
    ctx.arc(cx, cy, Rpx, 0, Math.PI * 2);
    ctx.fillStyle = 'rgba(37,99,235,.08)';
    ctx.fill();

    // 环带绿植：外圆挖去内圆
    ctx.beginPath();
    ctx.arc(cx, cy, Rpx, 0, Math.PI * 2);
    ctx.moveTo(hole.x + rpx, hole.y);
    ctx.arc(hole.x, hole.y, rpx, 0, Math.PI * 2, true);
    ctx.fillStyle = sch.band;
    ctx.fill('evenodd');

    // 纹样（装饰层，画在内圆之下）
    drawPattern(pattern, rpx, Rpx, sch.pattern);

    // 内圆中心（空地 / 景观），取搭配浅色；遮挡外圆环带与纹样装饰
    ctx.beginPath();
    ctx.arc(hole.x, hole.y, rpx, 0, Math.PI * 2);
    ctx.fillStyle = sch.core;
    ctx.fill();

    // 外圆描边（细）
    ctx.beginPath();
    ctx.arc(cx, cy, Rpx, 0, Math.PI * 2);
    ctx.strokeStyle = sch.edge; ctx.lineWidth = 2; ctx.stroke();

    // 内圆虚线描边 + 圆心点 + 标注
    ctx.beginPath();
    ctx.arc(hole.x, hole.y, rpx, 0, Math.PI * 2);
    ctx.strokeStyle = '#2563eb'; ctx.lineWidth = 1.5;
    ctx.setLineDash([9, 6]); ctx.stroke();
    ctx.setLineDash([]);

    ctx.beginPath();
    ctx.moveTo(cx, cy); ctx.lineTo(hole.x, hole.y);
    ctx.strokeStyle = '#64748b'; ctx.lineWidth = 1;
    ctx.setLineDash([5, 4]); ctx.stroke();
    ctx.setLineDash([]);

    ctx.beginPath(); ctx.arc(hole.x, hole.y, 4, 0, Math.PI * 2);
    ctx.fillStyle = '#2563eb'; ctx.fill();

    if(Rpx > 120){
      ctx.fillStyle = '#1744ad';
      ctx.font = '600 ' + Math.max(12, Math.min(15, Rpx * 0.07)) + 'px "Noto Sans SC","Microsoft YaHei",sans-serif';
      ctx.textAlign = 'left'; ctx.textBaseline = 'middle';
      ctx.lineWidth = 3.5; ctx.strokeStyle = '#ffffff';
      ctx.strokeText('r = ' + r + ' cm', hole.x + 8, hole.y - rpx * 0.5);
      ctx.fillText('r = ' + r + ' cm', hole.x + 8, hole.y - rpx * 0.5);
    }

    // R 半径标注
    ctx.beginPath();
    ctx.moveTo(cx, cy); ctx.lineTo(cx + Rpx, cy);
    ctx.strokeStyle = sch.edge; ctx.lineWidth = 1; ctx.stroke();
    ctx.fillStyle = sch.edge;
    ctx.font = '600 ' + Math.max(12.5, Math.min(16, Rpx * 0.08)) + 'px "Noto Sans SC","Microsoft YaHei",sans-serif';
    ctx.textAlign = 'center'; ctx.textBaseline = 'bottom';
    ctx.lineWidth = 3.5; ctx.strokeStyle = '#ffffff';
    ctx.strokeText('R = ' + R + ' cm', cx + Rpx * 0.72, cy - 7);
    ctx.fillText('R = ' + R + ' cm', cx + Rpx * 0.72, cy - 7);

    // 外圆心点
    ctx.beginPath(); ctx.arc(cx, cy, 4, 0, Math.PI * 2);
    ctx.fillStyle = '#1744ad'; ctx.fill();

    updateData();
  }

  /* ===== 数据记录 ===== */
  function updateData(){
    var isCenter = Math.hypot(hole.x - cx, hole.y - cy) < 0.15;
    var state = isCenter ? '同心花坛' : '偏心花坛';
    stateVal.textContent = state;
    stateVal.className = 'state-tag ' + (isCenter ? 'on-center' : 'on-ecc');

    rOut.textContent = R;
    rInCell.textContent = 'r = ' + r + ' cm';
    ringW.textContent = (R - r).toFixed(2).replace(/\.?0+$/, '');

    var diff = R * R - r * r;
    var area = PI * diff;
    areaVal.textContent = area.toFixed(2);

    formulaLine.innerHTML =
      'S = π × (R² − r²) = 3.14 × (' + R + '² − ' + r + '²) = 3.14 × ' + diff +
      ' = <strong>' + area.toFixed(2) + ' cm²</strong>';

    var innerArea = PI * r * r;
    innerAreaLine.innerHTML = '内圆面积：S₁ = 3.14 × ' + r + '² = ' + innerArea.toFixed(2) + ' cm²';
  }

  /* ===== 布局切换动画 ===== */
  function easeInOutCubic(t){ return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2; }
  function animateTo(tx, ty){
    if(animId) cancelAnimationFrame(animId);
    var fromX = hole.x, fromY = hole.y;
    var start = performance.now(), dur = 620;
    function frame(now){
      var t = Math.min(1, (now - start) / dur);
      var e = easeInOutCubic(t);
      var nx = fromX + (tx - fromX) * e;
      var ny = fromY + (ty - fromY) * e;
      var c = clampInner(nx, ny);
      hole.x = c.x; hole.y = c.y;
      draw();
      if(t < 1) animId = requestAnimationFrame(frame); else animId = null;
    }
    animId = requestAnimationFrame(frame);
  }

  function setLayoutActive(layout){
    layoutMode = layout;
    layoutBtns.forEach(function(b){ b.classList.toggle('active', b.dataset.layout === layout); });
  }
  function goCenter(){
    setLayoutActive('center');
    animateTo(cx, cy);
  }
  function goEccentric(){
    setLayoutActive('eccentric');
    var maxD = maxDistPx();
    animateTo(cx + maxD * 0.55, cy - maxD * 0.42);
  }
  layoutBtns.forEach(function(btn){
    btn.addEventListener('click', function(){
      if(btn.dataset.layout === 'center') goCenter(); else goEccentric();
    });
  });

  /* ===== 纹样切换 ===== */
  function setPatternActive(p){
    patternBtns.forEach(function(b){ b.classList.toggle('active', b.dataset.pattern === p); });
  }
  patternBtns.forEach(function(btn){
    btn.addEventListener('click', function(){
      pattern = btn.dataset.pattern;
      setPatternActive(pattern);
      draw();
    });
  });

  /* ===== 配色色卡 ===== */
  function buildSwatches(){
    SCHEMES.forEach(function(sch, i){
      var el = document.createElement('div');
      el.className = 'swatch' + (i === schemeIdx ? ' active' : '');
      el.style.background = sch.band;
      el.title = sch.name;
      el.addEventListener('click', function(){
        schemeIdx = i;
        swatchBox.querySelectorAll('.swatch').forEach(function(s, k){ s.classList.toggle('active', k === i); });
        draw();
      });
      swatchBox.appendChild(el);
    });
  }
  buildSwatches();

  /* ===== 手动拖动 ===== */
  function pointFromEvent(e){
    var rect = canvas.getBoundingClientRect();
    return {x:e.clientX - rect.left, y:e.clientY - rect.top};
  }
  canvas.addEventListener('pointerdown', function(e){
    var p = pointFromEvent(e);
    var dist = Math.hypot(p.x - hole.x, p.y - hole.y);
    if(dist <= r * scale + 12){
      dragging = true;
      if(animId){ cancelAnimationFrame(animId); animId = null; }
      dragOffsetX = p.x - hole.x;
      dragOffsetY = p.y - hole.y;
      canvas.classList.add('dragging');
      try{ canvas.setPointerCapture(e.pointerId); }catch(err){}
      setLayoutActive('eccentric');
      e.preventDefault();
    }
  });
  canvas.addEventListener('pointermove', function(e){
    if(!dragging) return;
    var p = pointFromEvent(e);
    var c = clampInner(p.x - dragOffsetX, p.y - dragOffsetY);
    hole.x = c.x; hole.y = c.y;
    draw();
    e.preventDefault();
  });
  function endDrag(e){
    if(!dragging) return;
    dragging = false;
    canvas.classList.remove('dragging');
    try{ canvas.releasePointerCapture(e.pointerId); }catch(err){}
  }
  canvas.addEventListener('pointerup', endDrag);
  canvas.addEventListener('pointercancel', endDrag);

  /* ===== 半径输入联动 ===== */
  function onInput(){
    var v = validate();
    if(!v) return;
    R = v.R; r = v.r;
    computeScale();
    var c = clampInner(hole.x, hole.y);
    hole.x = c.x; hole.y = c.y;
    draw();
  }
  inputR.addEventListener('input', onInput);
  inputr.addEventListener('input', onInput);

  var stuClass = document.getElementById('stuClass');
  var stuNo = document.getElementById('stuNo');
  var lastStuNo = '';
  function sanitizeStuNo(){
    var digits = stuNo.value.replace(/\D/g, '');
    if(stuNo.value !== digits){
      stuNo.value = digits;
    }
    lastStuNo = digits;
  }
  stuNo.addEventListener('input', sanitizeStuNo);
  stuNo.addEventListener('paste', function(e){
    e.preventDefault();
    var text = ((e.clipboardData || window.clipboardData).getData('text') || '').replace(/\D/g, '');
    var start = stuNo.selectionStart || 0;
    var end = stuNo.selectionEnd || 0;
    stuNo.value = stuNo.value.slice(0, start) + text + stuNo.value.slice(end);
    sanitizeStuNo();
    stuNo.setSelectionRange(stuNo.value.length, stuNo.value.length);
  });

  /* ===== 重置 ===== */
  function resetAll(){
    R = 6; r = 3;
    schemeIdx = 0; pattern = 'scroll';
    inputR.value = '6'; inputr.value = '3';
    stuClass.value = '';
    document.getElementById('stuName').value = '';
    stuNo.value = '';
    lastStuNo = '';
    setPatternActive('scroll');
    setLayoutActive('center');
    layoutMode = 'center';
    swatchBox.querySelectorAll('.swatch').forEach(function(s, k){ s.classList.toggle('active', k === 0); });
    computeScale();
    hole.x = cx; hole.y = cy;
    draw();
  }
  resetBtn.addEventListener('click', resetAll);

  var PATTERN_NAME = {none:'纯色', wave:'波浪纹', scroll:'卷草纹', dots:'点饰', huiwen:'回纹'};

  /* ===== 提交到老师（GitHub 自动收集，按学号覆盖） =====
     部署后把下面的 SUBMIT_URL 改成你的 Cloudflare Worker 地址。
     留空时仅在本地演示（不联网），方便先测试界面。 */
  var SUBMIT_URL = 'https://CHANGE-ME.your-name.workers.dev/submit';
  var submitBtn = document.getElementById('submitBtn');
  var submitStatus = document.getElementById('submitStatus');

  function setStatus(msg, type){
    submitStatus.textContent = msg || '';
    submitStatus.className = 'submit-status' + (type ? ' ' + type : '');
  }
  function num(v){ var n = parseFloat(v); return isFinite(n) ? Math.round(n * 100) / 100 : null; }

  function buildRecord(){
    var v = validate();
    if(!v) return null;
    var cls = stuClass.value.trim();
    var name = document.getElementById('stuName').value.trim();
    var no = stuNo.value.trim();
    if(!cls){ setStatus('请先填写班级。', 'err'); return null; }
    if(!name){ setStatus('请先填写姓名。', 'err'); return null; }
    if(!no){ setStatus('请先填写学号。', 'err'); return null; }

    var R = v.R, r = v.r;
    var diff = R * R - r * r;
    var area = PI * diff;
    var innerArea = PI * r * r;
    var sch = currentScheme();
    var isCenter = layoutMode === 'center';

    // 偏心量：圆心相对外圆心的位移（cm），用于完整还原设计
    var dx = hole.x - cx, dy = hole.y - cy;
    var offset = Math.hypot(dx, dy);
    var ang = Math.atan2(dy, dx) * 180 / Math.PI;

    return {
      schema: 1,
      submittedAt: new Date().toISOString(),
      class: cls,
      name: name,
      studentNo: no,
      R: R,
      r: r,
      ringWidth: Math.round((R - r) * 100) / 100,
      area: Math.round(area * 100) / 100,
      innerArea: Math.round(innerArea * 100) / 100,
      formula: 'S = 3.14 × (' + R + '² − ' + r + '²) = 3.14 × ' + diff + ' = ' + area.toFixed(2) + ' cm²',
      layout: isCenter ? 'center' : 'eccentric',
      layoutName: isCenter ? '同心花坛' : '偏心花坛',
      offsetX: Math.round(dx * 100) / 100,
      offsetY: Math.round(dy * 100) / 100,
      offsetDistance: Math.round(offset * 100) / 100,
      offsetAngleDeg: Math.round(ang * 10) / 10,
      pattern: pattern,
      patternName: PATTERN_NAME[pattern] || pattern,
      colorScheme: sch.name,
      colors: { band: sch.band, core: sch.core, pattern: sch.pattern, edge: sch.edge }
    };
  }

  // 从提交地址推导查询地址：.../submit -> .../check
  function checkUrl(){
    return SUBMIT_URL.replace(/\/submit(\?.*)?$/, '/check');
  }

  function doSubmit(rec){
    submitBtn.disabled = true;
    setStatus('正在提交…', 'info');
    fetch(SUBMIT_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(rec)
    }).then(function(resp){
      return resp.json().catch(function(){ return {}; }).then(function(j){
        if(!resp.ok){ throw new Error(j.error || ('HTTP ' + resp.status)); }
        var action = j.updated ? '已更新（同学号覆盖）' : '提交成功';
        setStatus(action + '，老师可在数据文件中查看。', 'ok');
      });
    }).catch(function(err){
      setStatus('提交失败：' + (err && err.message ? err.message : '网络错误') + '，请重试或联系老师。', 'err');
    }).finally(function(){
      submitBtn.disabled = false;
    });
  }

  function submitRecord(){
    var rec = buildRecord();
    if(!rec) return;
    if(!SUBMIT_URL || SUBMIT_URL.indexOf('CHANGE-ME') === 0){
      setStatus('当前为本地演示模式：数据未联网。请先在页面配置 Worker 提交地址。', 'info');
      console.log('【演示数据】', rec);
      return;
    }

    submitBtn.disabled = true;
    setStatus('正在检查学号…', 'info');

    // 先查询该学号是否已提交，存在则二次确认是否覆盖
    fetch(checkUrl() + '?studentNo=' + encodeURIComponent(rec.studentNo), { cache: 'no-store' })
      .then(function(resp){
        if(!resp.ok) throw new Error('HTTP ' + resp.status);
        return resp.json();
      })
      .then(function(j){
        if(j && j.exists){
          var oldTime = j.updatedAt || j.submittedAt || '';
          var timeText = oldTime ? ('（上一次提交：' + oldTime.replace('T', ' ').slice(0, 16) + '）') : '';
          var ok = window.confirm(
            '检测到学号「' + rec.studentNo + '」已经提交过设计' + timeText + '。\n\n' +
            '再次提交会覆盖上一条设计，且无法恢复。\n\n' +
            '确定要覆盖并提交新的设计吗？'
          );
          if(!ok){
            setStatus('已取消提交，原有设计未被修改。', 'info');
            submitBtn.disabled = false;
            return;
          }
        }
        doSubmit(rec);
      })
      .catch(function(err){
        // 查询失败时不阻断提交，但提示学生；真正的覆盖仍由服务端按学号处理
        console.warn('学号检查失败：', err);
        setStatus('学号检查失败，仍尝试提交；若重复将由系统覆盖。', 'info');
        doSubmit(rec);
      });
  }
  submitBtn.addEventListener('click', submitRecord);


  /* ===== 尺寸自适应 ===== */
  var ro = new ResizeObserver(function(){ fitStage(); resize(); });
  ro.observe(canvas.parentElement);
  window.addEventListener('resize', function(){ fitStage(); resize(); });

  /* ===== 初始化 ===== */
  resize();
  hole.x = cx; hole.y = cy;
  draw();
})();
</script>
<div data-html-page-server-download-watermark="true" aria-label="Doubao AI" style="position:fixed!important;right:12px!important;bottom:12px!important;z-index:2147483647!important;pointer-events:none!important;user-select:none!important;display:block!important;margin:0!important;padding:0!important;line-height:0!important;"></div>


</body>
</html>
