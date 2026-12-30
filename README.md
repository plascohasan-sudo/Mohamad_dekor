<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>محمد دکور | استودیو طراحی کابینت</title>
<link href="https://cdn.jsdelivr.net/gh/rastikerdar/vazirmatn@v33.003/Vazirmatn-font-face.css" rel="stylesheet">
<style>
  *{margin:0;padding:0;box-sizing:border-box;font-family:'Vazirmatn',sans-serif}
  :root{--gold:#d4af37;--dark:#1c1712;--cream:#faf7f2}
  body{background:var(--cream);color:#2d2a26;min-height:100vh}
  /* هدر لوکس */
  header{background:linear-gradient(135deg,#1c1712,#3a2d1f);color:#fff;padding:18px 40px;
    display:flex;justify-content:space-between;align-items:center;box-shadow:0 4px 20px rgba(0,0,0,.3)}
  .brand{display:flex;align-items:center;gap:14px}
  .logo{width:46px;height:46px;border-radius:12px;background:linear-gradient(135deg,var(--gold),#a67c1a);
    display:flex;align-items:center;justify-content:center;font-size:24px;box-shadow:0 2px 10px rgba(212,175,55,.4)}
  .brand h1{font-size:20px;letter-spacing:1px}
  .brand small{color:var(--gold);font-size:12px;display:block}
  .btn{background:linear-gradient(135deg,var(--gold),#b8912a);color:#fff;border:none;border-radius:10px;
    padding:10px 22px;font-size:14px;font-weight:700;cursor:pointer;font-family:inherit;transition:.2s}
  .btn:hover{transform:translateY(-2px);box-shadow:0 6px 16px rgba(212,175,55,.35)}
  main{display:flex;gap:20px;padding:24px;max-width:1440px;margin:auto;flex-wrap:wrap}
  .card{background:#fff;border-radius:16px;padding:24px;box-shadow:0 4px 20px rgba(28,23,18,.08)}
  .form{flex:0 0 310px}
  .cv-panel{flex:1;min-width:480px}
  .card h3{font-size:15px;color:var(--dark);border-right:4px solid var(--gold);padding-right:10px;margin-bottom:14px}
  label{display:block;margin:10px 0 4px;font-size:12.5px;font-weight:600;color:#6b5a48}
  input,select{width:100%;padding:9px 12px;border:1.5px solid #e8e0d0;border-radius:10px;
    font-family:inherit;font-size:14px;background:#fbf9f5;transition:.2s}
  input:focus,select:focus{outline:none;border-color:var(--gold);box-shadow:0 0 0 3px rgba(212,175,55,.15)}
  input[type=color]{height:42px;padding:4px;cursor:pointer}
  .row{display:flex;gap:10px}.row>div{flex:1}
  .cv-panel canvas{width:100%;background:#f5efe4;border-radius:12px;border:1px solid #eee2cc}
  table{width:100%;border-collapse:collapse;margin-top:12px;font-size:12.5px}
  th{background:linear-gradient(#3a2d1f,#5a4632);color:#fff;padding:8px;font-weight:600}
  td{border:1px solid #eee;padding:6px;text-align:center}
  tr:nth-child(even) td{background:#faf7f0}
  .badge{display:inline-block;background:#f5eddc;color:#8a6d1f;border-radius:20px;padding:3px 12px;font-size:12px;margin:4px 2px}
</style>
</head>
<body>
<header>
  <div class="brand">
    <div class="logo">🪵</div>
    <div><h1>محمد دکور</h1><small>استودیو طراحی کابینت ام‌دی‌اف</small></div>
  </div>
  <button class="btn" onclick="savePNG()">⬇ دانلود طرح PNG</button>
</header>

<main>
  <div class="card form">
    <h3>📐 اندازه‌های دقیق (سانتی‌متر)</h3>
    <div class="row">
      <div><label>طول دیوار</label><input id="len" type="number" value="300" min="50"></div>
      <div><label>ارتفاع سقف</label><input id="h" type="number" value="270"></div>
    </div>
    <div class="row">
      <div><label>ارتفاع زمینی</label><input id="lh" type="number" value="70"></div>
      <div><label>ارتفاع معلق</label><input id="uh" type="number" value="100"></div>
    </div>
    <div class="row">
      <div><label>فاصله (جا کاشی)</label><input id="gap" type="number" value="55"></div>
      <div><label>حداکثر عرض درب</label><input id="dw" type="number" value="50"></div>
    </div>
    <div class="row">
      <div><label>محل سینک از راست</label><input id="sink" type="number" value="100"></div>
      <div><label>عرض سینک</label><input id="sinkW" type="number" value="80"></div>
    </div>
    <div class="row">
      <div><label>محل اجاق از راست</label><input id="stove" type="number" value="220"></div>
      <div><label>عرض اجاق</label><input id="stoveW" type="number" value="60"></div>
    </div>
    <label>مدل</label>
    <select id="style"><option>مدرن</option><option>کلاسیک</option><option>مینیمال</option></select>
    <label>متریال</label>
    <select id="mat"><option>های‌گلاس</option><option>ممبران</option><option>سلف‌چوب</option><option>وکیوم</option></select>
    <div class="row">
      <div><label>رنگ درب</label><input id="color" type="color" value="#8a5a3b"></div>
      <div><label>رنگ دیوار</label><input id="wall" type="color" value="#e8e2d5"></div>
    </div>
    <button class="btn" style="width:100%;margin-top:16px" onclick="draw()">🎨 طراحی کن</button>
  </div>

  <div class="card cv-panel">
    <h3>🖼 نمای روبه‌رو (مقیاس دقیق)</h3>
    <canvas id="cv" width="1200" height="640"></canvas>
    <div id="info" style="margin-top:14px"></div>
    <div id="cutlist"></div>
  </div>
</main>

<script>
const cv=document.getElementById('cv'), ctx=cv.getContext('2d');
const $=id=>document.getElementById(id);

function draw(){
  const L=+$('len').value, H=+$('h').value;
  const lh=+$('lh').value, uh=+$('uh').value, gap=+$('gap').value, dwMax=+$('dw').value;
  const sinkX=+$('sink').value, sinkW=+$('sinkW').value;
  const stoveX=+$('stove').value, stoveW=+$('stoveW').value;
  const doorC=$('color').value, wallC=$('wall').value;

  ctx.clearRect(0,0,cv.width,cv.height);
  const scale=Math.min((cv.width-180)/L,(cv.height-140)/H);
  const ox=(cv.width-L*scale)/2, oy=cv.height-80;
  const X=v=>ox+v*scale, Y=v=>oy-v*scale, S=v=>v*scale;

  /* دیوار با گرادیانت نور */
  const g=ctx.createLinearGradient(X(0),0,X(L),0);
  g.addColorStop(0,shade(wallC,-15)); g.addColorStop(.5,wallC); g.addColorStop(1,shade(wallC,-10));
  ctx.fillStyle=g; ctx.fillRect(X(0),Y(H),S(L),S(H));
  /* کف چوبی */
  ctx.fillStyle='#a08254'; ctx.fillRect(0,oy,cv.width,80);
  ctx.strokeStyle='rgba(0,0,0,.12)'; ctx.lineWidth=1;
  for(let i=0;i<12;i++){const yy=oy+6+i*6.5;ctx.beginPath();ctx.moveTo(0,yy);ctx.lineTo(cv.width,yy);ctx.stroke();}
  ctx.fillStyle='rgba(0,0,0,.25)'; ctx.fillRect(0,oy,cv.width,8); /* سایه پای دیوار */

  const y1=lh, y2=lh+gap, y3=y2+uh;
  /* اسپلش */
  ctx.fillStyle=shade(wallC,8); ctx.fillRect(X(0),Y(y2),S(L),S(gap));
  /* کابینت‌ها با سایه */
  ctx.save(); ctx.shadowColor='rgba(0,0,0,.25)'; ctx.shadowBlur=12;
  drawRun(L,y1,doorC,scale,ox,oy);
  drawRun(L,y3,doorC,scale,ox,oy);
  ctx.restore();
  /* سینک و اجاق و هود */
  fixture(sinkX,sinkW,y1,'🚿 سینک');
  fixture(stoveX,stoveW,y1,'🔥 اجاق');
  const hg=ctx.createLinearGradient(0,Y(y2+32),0,Y(y2+2));
  hg.addColorStop(0,'#555'); hg.addColorStop(1,'#222');
  ctx.fillStyle=hg; ctx.fillRect(X(stoveX+stoveW/2)-S(37),Y(y2+32),S(74),S(30));
  ctx.fillStyle='#c9a24b'; ctx.fillRect(X(stoveX+stoveW/2)-S(8),Y(y2+2),S(16),S(6));

  /* خط‌کش‌ها */
  rulerH(ox,oy+26,L,'طول کل: '+L+' سانت',scale);
  rulerV(ox-26,oy,lh,lh+'',scale);
  rulerV(ox-26,oy-y2,gap,gap+'',scale);
  rulerV(X(L)+26,oy-y2,uh,uh+'',scale);

  ctx.fillStyle='#5a4632'; ctx.font='bold 24px Vazirmatn'; ctx.textAlign='center';
  ctx.fillText('محمد دکور  ✦  '+$('style').value+'  ✦  '+$('mat').value,cv.width/2,36);
  ctx.textAlign='start';

  /* خروجی اطلاعات */
  const n=Math.max(1,Math.ceil(L/dwMax)), dw=Math.round(L/n*10)/10;
  $('info').innerHTML=
    '<span class="badge">🔢 '+n+' درب در هر ردیف</span>'+
    '<span class="badge">📏 عرض هر درب: '+dw+' سانت</span>'+
    '<span class="badge">📐 زمینی '+lh+' / کاشی '+gap+' / معلق '+uh+'</span>'+
    '<span class="badge">🚿 سینک '+sinkW+' در '+sinkX+'</span>'+
    '<span class="badge">🔥 اجاق '+stoveW+' در '+stoveX+'</span>';
  const dLH=lh-12, dUH=uh-12;
  const aD=n*(dw*dLH+dw*dUH)/10000, aB=n*(dw-2)*58*4/10000, tot=aD+aB;
  const sheets=Math.ceil(tot/2.9768);
  $('cutlist').innerHTML=
    '<table><tr><th>قطعه</th><th>تعداد</th><th>طول</th><th>عرض</th><th>ضخامت</th></tr>'+
    '<tr><td>درب زمینی</td><td>'+n+'</td><td>'+dw+'</td><td>'+dLH+'</td><td>16mm</td></tr>'+
    '<tr><td>درب معلق</td><td>'+n+'</td><td>'+dw+'</td><td>'+dUH+'</td><td>16mm</td></tr>'+
    '<tr><td>جان/کف/سقف بدنه</td><td>'+n*4+'</td><td>'+(dw-2)+'</td><td>58</td><td>8mm</td></tr></table>'+
    '<table><tr><th>متراژ درب</th><th>متراژ بدنه</th><th>جمع m²</th><th>ورق ۱۲۲×۲۴۴</th></tr>'+
    '<tr><td>'+aD.toFixed(2)+'</td><td>'+aB.toFixed(2)+'</td><td><b>'+tot.toFixed(2)+'</b></td><td><b>≈ '+sheets+' ورق</b></td></tr></table>';
}

function drawRun(L,yTop,doorC,scale,ox,oy){
  const dwMax=+$('dw').value;
  const n=Math.max(1,Math.ceil(L/dwMax)), dw=L/n, h=yTop-10;
  const X=v=>ox+v*scale, Y=v=>oy-v*scale, S=v=>v*scale;
  /* بدنه با سایه داخلی */
  ctx.fillStyle='#5f523f'; ctx.fillRect(X(0)-3,Y(yTop)-3,S(L)+6,S(h)+6);
  ctx.fillStyle='#7a6a52'; ctx.fillRect(X(0),Y(yTop),S(L),S(h));
  /* پایه */
  ctx.fillStyle='#4a3f30'; ctx.fillRect(X(0),Y(10),S(L),S(10));
  /* درب‌ها */
  for(let i=0;i<n;i++){
    const x=L-(i+1)*dw;
    const dg=ctx.createLinearGradient(X(x),0,X(x+dw),0);
    dg.addColorStop(0,shade(doorC,18)); dg.addColorStop(.5,doorC); dg.addColorStop(1,shade(doorC,-12));
    ctx.fillStyle=dg; ctx.fillRect(X(x+1),Y(yTop-1),S(dw-2),S(h-2));
    /* پرچ اتصال (چهار گوشه) */
    ctx.strokeStyle='rgba(0,0,0,.3)'; ctx.lineWidth=1;
    ctx.strokeRect(X(x+1),Y(yTop-1),S(dw-2),S(h-2));
    /* دستگیره طلایی */
    ctx.fillStyle='#d4af37'; ctx.fillRect(X(x+dw/2)-S(14),Y(yTop)+8,S(28),6);
    /* برچسب اندازه */
    ctx.fillStyle='rgba(255,255,255,.85)'; ctx.font='bold 13px Vazirmatn'; ctx.textAlign='center';
    ctx.fillText(Math.round(dw)+' cm',X(x)+S(dw/2),Y(yTop/2+8));
    ctx.textAlign='start';
  }
}

function fixture(x,w,yTop,label){
  const scale=+$('scaleTmp').value||0; /* داخلی — نادیده */
}
function fixture(x,w,yTop,label){
  const L=+$('len').value;
  const scale=Math.min((cv.width-180)/L,(cv.height-140)/(+$('h').value));
  const ox=(cv.width-L*scale)/2, oy=cv.height-80;
  const X=v=>ox+v*scale, Y=v=>oy-v*scale, S=v=>v*scale;
  ctx.fillStyle='rgba(255,255,255,.28)'; ctx.fillRect(X(x),Y(yTop-1),S(w),S(yTop-11));
  ctx.strokeStyle='#d4af37'; ctx.lineWidth=3; ctx.strokeRect(X(x),Y(yTop-1),S(w),S(yTop-11));
  ctx.fillStyle='#1c1712'; ctx.font='bold 15px Vazirmatn'; ctx.textAlign='center';
  ctx.fillText(label+' '+w+'cm',X(x)+S(w/2),Y(yTop/2+7)); ctx.textAlign='start';
}

function rulerH(px,py,len,label,scale){
  ctx.strokeStyle='#8a7a63'; ctx.lineWidth=1.5;
  ctx.beginPath(); ctx.moveTo(px,py); ctx.lineTo(px+len*scale,py); ctx.stroke();
  ctx.fillStyle='#5a4632'; ctx.font='bold 15px Vazirmatn'; ctx.textAlign='center';
  ctx.fillText(label,px+len*scale/2,py+22); ctx.textAlign='start';
}
function rulerV(px,py,h,label,scale){
  ctx.strokeStyle='#8a7a63';
  ctx.beginPath(); ctx.moveTo(px,py); ctx.lineTo(px,py-h*scale); ctx.stroke();
  ctx.save(); ctx.translate(px-8,py-h*scale/2); ctx.rotate(-Math.PI/2);
  ctx.fillStyle='#5a4632'; ctx.font='13px Vazirmatn'; ctx.textAlign='center';
  ctx.fillText(label,0,0); ctx.restore();
}

function shade(hex,p){ /* روشن/تیره کردن رنگ */
  const n=parseInt(hex.slice(1),16);
  const f=c=>Math.max(0,Math.min(255,c+p));
  return '#'+[(n>>16)&255,(n>>8)&255,n&255].map(c=>f(c).toString(16).padStart(2,'0')).join('');
}

function savePNG(){ const a=document.createElement('a'); a.download='mohammad-decor.png'; a.href=cv.toDataURL(); a.click(); }

draw();
</script>
</body>
</html>
