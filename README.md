
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>自由风格海报工作台 2.0</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#f1f2f5;color:#20212a;
 font-family:Arial,"Microsoft YaHei",sans-serif;
}
header{
 padding:22px 18px;background:#171923;color:white;
}
header h1{font-size:23px;margin:0 0 7px}
header p{font-size:13px;color:#bfc2ce;margin:0}
main{max-width:1100px;margin:auto;padding:16px}
.panel{
 background:white;border-radius:15px;padding:17px;
 margin-bottom:15px;box-shadow:0 3px 15px #00000008;
}
h2{font-size:17px;margin:0 0 14px}
label{display:block;font-size:13px;margin:12px 0 6px;color:#555}
input,textarea,select{
 width:100%;padding:11px;border:1px solid #ddd;
 border-radius:9px;font-size:14px;background:white;
 color:#222;
}
textarea{resize:vertical;min-height:75px}
button{
 border:0;border-radius:9px;padding:12px 15px;
 font-size:14px;font-weight:bold;cursor:pointer;
}
.primary{background:#242638;color:white}
.secondary{background:#eceef4;color:#252638}
.buttons{display:flex;gap:9px;flex-wrap:wrap;margin-top:14px}
.buttons button{flex:1;min-width:110px}
.preview-wrap{
 background:#e8e9ee;border-radius:12px;padding:12px;
 display:flex;justify-content:center;align-items:center;
 overflow:hidden;
}
canvas{
 display:block;width:100%;height:auto;max-width:520px;
 background:white;border-radius:5px;
}
.hint{font-size:12px;color:#888;line-height:1.7}
.two{display:grid;grid-template-columns:1fr 1fr;gap:10px}
input[type=color]{height:43px;padding:4px}
input[type=range]{padding:0}
footer{text-align:center;color:#999;font-size:12px;padding:20px}
@media(min-width:800px){
 .layout{display:grid;grid-template-columns:0.9fr 1.1fr;gap:16px;align-items:start}
 .sticky{position:sticky;top:12px}
}
</style>
</head>
<body>

<header>
 <h1>自由风格海报工作台 2.0</h1>
 <p>自由描述 · 自动设计 · 图案生成 · 高清导出</p>
</header>

<main>
<div class="layout">
<div>
 <section class="panel">
  <h2>① 内容设置</h2>
  <label>海报标题</label>
  <input id="title" value="MAKE SOMETHING GREAT">
  <label>正文内容</label>
  <textarea id="body">让想象力自由生长。
把每一个灵感，变成看得见的作品。</textarea>
  <label>底部署名</label>
  <input id="footer" value="CREATIVE STUDIO · 2026">
 </section>

 <section class="panel">
  <h2>② 描述你想要的风格</h2>
  <label>风格描述</label>
  <textarea id="style" placeholder="例如：高级杂志风，米白背景，黑色大字，少量红色几何图案">极简主义，米白背景，黑色文字，红色几何装饰</textarea>
  <p class="hint">可以自由组合多个要求，例如：赛博朋克、紫色渐变、星星、网格、未来科技感。</p>
  <label>图案和装饰要求</label>
  <input id="decor" placeholder="例如：圆形、星星、波浪、花朵、网格">
  <div class="buttons">
   <button class="primary" onclick="generate()">生成设计</button>
   <button class="secondary" onclick="randomDesign()">随机设计</button>
  </div>
 </section>

 <section class="panel">
  <h2>③ 自由调整</h2>
  <label>画面比例</label>
  <select id="ratio">
   <option value="poster">竖版海报 4:5</option>
   <option value="square">正方形 1:1</option>
   <option value="story">手机壁纸 9:16</option>
   <option value="landscape">横版 16:9</option>
  </select>

  <div class="two">
   <div>
    <label>背景颜色</label>
    <input type="color" id="bg" value="#f2eee5">
   </div>
   <div>
    <label>文字颜色</label>
    <input type="color" id="fg" value="#171717">
   </div>
  </div>
  <div class="two">
   <div>
    <label>装饰颜色</label>
    <input type="color" id="accent" value="#e34b36">
   </div>
   <div>
    <label>字体</label>
    <select id="font">
     <option value="sans">现代黑体</option>
     <option value="serif">优雅衬线体</option>
     <option value="mono">科技等宽体</option>
    </select>
   </div>
  </div>
  <label>标题大小</label>
  <input type="range" id="size" min="45" max="150" value="94">
  <label>装饰数量</label>
  <input type="range" id="amount" min="1" max="18" value="8">
  <div class="buttons">
   <button class="secondary" onclick="generate()">应用修改</button>
   <button class="primary" onclick="downloadImage()">保存高清 PNG</button>
  </div>
 </section>
</div>

<div class="sticky">
 <section class="panel">
  <h2>④ 实时海报预览</h2>
  <div class="preview-wrap">
   <canvas id="poster" width="1080" height="1350"></canvas>
  </div>
  <p class="hint">修改内容或设计要求后，点击「生成设计」更新画面。</p>
 </section>
</div>
</div>
<footer>自由风格海报工作台 2.0 · Designed with HTML Canvas</footer>
</main>

<script>
const $=id=>document.getElementById(id);
const canvas=$("poster");
const ctx=canvas.getContext("2d");

let current={w:1080,h:1350,style:"minimal",seed:1};

function hash(str){
 let h=0;
 for(let i=0;i<str.length;i++)h=(h*31+str.charCodeAt(i))|0;
 return Math.abs(h);
}
function rand(seed){
 let x=Math.sin(seed*127.1+current.seed*311.7)*43758.5453;
 return x-Math.floor(x);
}
function pickStyle(s){
 if(/赛博|朋克|科技|未来|霓虹/i.test(s))return "cyber";
 if(/水墨|国风|中国|东方|书法/i.test(s))return "ink";
 if(/复古|怀旧|旧报纸|做旧/i.test(s))return "retro";
 if(/可爱|甜美|少女|童趣/i.test(s))return "cute";
 if(/杂志|编辑|时尚|奢华|高级/i.test(s))return "editorial";
 if(/自然|植物|森林|清新/i.test(s))return "nature";
 if(/渐变|梦幻|梦境/i.test(s))return "dream";
 return "minimal";
}
function setPalette(style){
 const palettes={
  minimal:["#f2eee5","#171717","#df4938"],
  cyber:["#101126","#f4f2ff","#ff3bd4"],
  ink:["#eee8d8","#22201b","#a83b2d"],
  retro:["#e7d3ae","#493321","#b34c32"],
  cute:["#fff0f4","#623f58","#ef8eaf"],
  editorial:["#f4f1eb","#171717","#c82f29"],
  nature:["#e6eadc","#263c2b","#819c65"],
  dream:["#e8e2ff","#35265c","#a57bea"]
 };
 const p=palettes[style];
 $("bg").value=p[0];$("fg").value=p[1];$("accent").value=p[2];
}
function resizeCanvas(){
 const r=$("ratio").value;
 const sizes={
  poster:[1080,1350],square:[1080,1080],
  story:[1080,1920],landscape:[1600,900]
 };
 const s=sizes[r];
 canvas.width=s[0];canvas.height=s[1];
 current.w=s[0];current.h=s[1];
}
function roundedRect(x,y,w,h,r,color){
 ctx.fillStyle=color;ctx.beginPath();
 ctx.roundRect(x,y,w,h,r);ctx.fill();
}
function drawBackground(style){
 const w=current.w,h=current.h;
 ctx.fillStyle=$("bg").value;ctx.fillRect(0,0,w,h);
 if(style==="cyber"||style==="dream"){
  const g=ctx.createLinearGradient(0,0,w,h);
  g.addColorStop(0,$("bg").value);
  g.addColorStop(1,style==="cyber"?"#29204b":"#b9a5e9");
  ctx.fillStyle=g;ctx.fillRect(0,0,w,h);
 }
}
function drawGrid(color){
 const w=current.w,h=current.h;
 ctx.save();ctx.strokeStyle=color;ctx.globalAlpha=.13;
 ctx.lineWidth=2;
 for(let x=0;x<w;x+=55){
  ctx.beginPath();ctx.moveTo(x,0);ctx.lineTo(x,h);ctx.stroke();
 }
 for(let y=0;y<h;y+=55){
  ctx.beginPath();ctx.moveTo(0,y);ctx.lineTo(w,y);ctx.stroke();
 }
 ctx.restore();
}
function drawDecor(style){
 const w=current.w,h=current.h;
 const color=$("accent").value;
 const amount=Number($("amount").value);
 const request=($("decor").value+" "+$("style").value).toLowerCase();
 const circles=/圆|圈|泡泡/.test(request);
 const stars=/星|闪烁/.test(request);
 const waves=/波浪|曲线/.test(request);
 const flowers=/花|植物|叶/.test(request);
 const grids=/网格|科技|电路/.test(request);
 ctx.save();

 if(grids||style==="cyber")drawGrid(color);

 for(let i=0;i<amount;i++){
  const x=rand(i+2)*w;
  const y=rand(i+22)*h;
  const r=35+rand(i+42)*100;
  ctx.globalAlpha=.16+rand(i+62)*.35;
  ctx.strokeStyle=color;ctx.fillStyle=color;
  ctx.lineWidth=5;

  if(circles||(!stars&&!waves&&!flowers&&i%3===0)){
   ctx.beginPath();ctx.arc(x,y,r,0,Math.PI*2);
   if(i%2===0)ctx.stroke();else ctx.fill();
  }else if(stars){
   drawStar(x,y,r*.55,color);
  }else if(flowers){
   for(let j=0;j<6;j++){
    const a=j*Math.PI/3;
    ctx.beginPath();
    ctx.ellipse(x+Math.cos(a)*r*.4,y+Math.sin(a)*r*.4,
     r*.25,r*.13,a,0,Math.PI*2);
    ctx.fill();
   }
   ctx.beginPath();ctx.arc(x,y,r*.12,0,Math.PI*2);ctx.fill();
  }else{
   ctx.beginPath();
   ctx.moveTo(x-r,y);
   ctx.bezierCurveTo(x-r/2,y-r,x+r/2,y+r,x+r,y);
   ctx.stroke();
  }
 }
 ctx.restore();
}
function drawStar(x,y,r,color){
 ctx.save();ctx.fillStyle=color;ctx.beginPath();
 for(let i=0;i<10;i++){
  const a=-Math.PI/2+i*Math.PI/5;
  const rr=i%2===0?r:r*.43;
  const px=x+Math.cos(a)*rr,py=y+Math.sin(a)*rr;
  if(i===0)ctx.moveTo(px,py);else ctx.lineTo(px,py);
 }
 ctx.closePath();ctx.fill();ctx.restore();
}
function fontFamily(){
 const f=$("font").value;
 if(f==="serif")return '"Noto Serif SC",Georgia,serif';
 if(f==="mono")return 'monospace';
 return '"Microsoft YaHei",Arial,sans-serif';
}
function wrapText(text,x,y,maxWidth,lineHeight){
 const words=text.split("");
 let line="",yy=y;
 for(let i=0;i<words.length;i++){
  const test=line+words[i];
  if(ctx.measureText(test).width>maxWidth&&line){
   ctx.fillText(line,x,yy);line=words[i];yy+=lineHeight;
  }else line=test;
 }
 if(line)ctx.fillText(line,x,yy);
 return yy;
}
function drawText(style){
 const w=current.w,h=current.h;
 const fg=$("fg").value,accent=$("accent").value;
 const title=$("title").value||"你的标题";
 const body=$("body").value||"";
 const foot=$("footer").value||"";
 const size=Number($("size").value)*(w/1080);
 const margin=w*.105;
 const serif=style==="editorial"||style==="ink"||$("font").value==="serif";
 const family=fontFamily();
 ctx.save();ctx.fillStyle=fg;
 ctx.textAlign="left";ctx.textBaseline="alphabetic";

 if(style==="editorial"){
  ctx.fillStyle=accent;ctx.fillRect(margin,margin*.72,90,9);
  ctx.font=`bold ${22*w/1080}px ${family}`;
  ctx.fillStyle=fg;ctx.fillText("DESIGN / VISUAL JOURNAL",margin,margin*1.35);
 }else if(style==="cyber"){
  ctx.font=`bold ${20*w/1080}px monospace`;
  ctx.fillStyle=accent;ctx.fillText("SYSTEM / 02 — CREATIVE MODE",margin,margin*1.35);
 }else{
  ctx.font=`bold ${20*w/1080}px ${family}`;
  ctx.fillText("✦  CREATIVE COLLECTION",margin,margin*1.35);
 }

 let titleSize=size;
 if(title.length>18)titleSize*=.72;
 if(title.length>30)titleSize*=.55;
 ctx.font=`${serif?"bold ":"bold "}${titleSize}px ${family}`;
 ctx.fillStyle=fg;
 const titleY=h*.39;
 const endY=wrapText(title,margin,titleY,w-margin*2,titleSize*1.18);

 ctx.fillStyle=accent;
 ctx.fillRect(margin,endY+35,Math.min(w*.18,115),9);

 ctx.fillStyle=fg;
 ctx.font=`${Math.max(25,32*w/1080)}px ${family}`;
 const bodyY=endY+105;
 const finalY=wrapText(body,margin,bodyY,w-margin*2,Math.max(43,48*w/1080));

 ctx.globalAlpha=.75;
 ctx.font=`${Math.max(18,21*w/1080)}px ${family}`;
 ctx.fillText(foot,margin,h*.92);
 ctx.globalAlpha=1;

 ctx.strokeStyle=fg;ctx.globalAlpha=.35;ctx.lineWidth=2;
 ctx.beginPath();ctx.moveTo(margin,h*.945);ctx.lineTo(w-margin,h*.945);ctx.stroke();
 ctx.restore();
}
function generate(){
 resizeCanvas();
 const style=pickStyle($("style").value);
 current.style=style;
 drawBackground(style);
 drawDecor(style);
 drawText(style);
}
function randomDesign(){
 const styles=[
  "极简主义，米白背景，红色几何图案",
  "赛博朋克，未来科技，紫色霓虹，网格",
  "中国水墨风，东方美学，圆形装饰",
  "复古杂志风，怀旧排版，星星",
  "可爱甜美风，粉色，花朵",
  "高级时尚杂志风，黑白红，几何图形",
  "自然植物风，绿色，叶子"
 ];
 $("style").value=styles[Math.floor(Math.random()*styles.length)];
 $("decor").value=["圆形和线条","星星和波浪","花朵和圆形","网格和几何图案"][Math.floor(Math.random()*4)];
 current.seed=Math.random()*10000;
 setPalette(pickStyle($("style").value));
 generate();
}
function downloadImage(){
 generate();
 const a=document.createElement("a");
 a.download="我的海报.png";
 a.href=canvas.toDataURL("image/png");
 a.click();
}
["title","body","footer"].forEach(id=>{
 $(id).addEventListener("input",()=>{
  clearTimeout(window.previewTimer);
  window.previewTimer=setTimeout(generate,250);
 });
});
["ratio","bg","fg","accent","font","size","amount"].forEach(id=>{
 $(id).addEventListener("input",generate);
});
generate();
</script>
</body>
</html>