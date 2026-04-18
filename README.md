[index.html.html](https://github.com/user-attachments/files/26855924/index.html.html)
# -CrossFit-WOD-App
鐵境 CrossFit WOD App
<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no,viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="鐵境CrossFit">
<meta name="theme-color" content="#0a0a0a">
<link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'><rect width='180' height='180' rx='40' fill='%23d8ff3b'/><text x='90' y='125' font-size='100' text-anchor='middle' fill='%230a0a0a' font-family='sans-serif' font-weight='bold'>鐵</text></svg>">
<title>鐵境 IRON BOX CrossFit</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=JetBrains+Mono:wght@400;500;700&family=Noto+Sans+TC:wght@300;400;500;700;900&display=swap" rel="stylesheet">
<style>
:root{
--ink:#0a0a0a;--ink2:#111;--ink3:#1a1a1a;--bone:#f4f1e8;--bone2:#ccc8b8;
--mute:#6e6e66;--line:#2a2a26;--acid:#d8ff3b;--blood:#ff3b1f;--blue:#3b8fff;
--mono:'JetBrains Mono',monospace;--disp:'Bebas Neue',sans-serif;
--body:'Noto Sans TC',system-ui,sans-serif;
--safe-b:env(safe-area-inset-bottom,0px);
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{background:var(--ink);color:var(--bone);font-family:var(--body);
-webkit-font-smoothing:antialiased;overflow-x:hidden;height:100%;overscroll-behavior:none}
body{background-image:radial-gradient(ellipse at 20% 0%,rgba(216,255,59,.03) 0%,transparent 50%)}
::-webkit-scrollbar{display:none}
input,textarea,select,button{font-family:inherit;outline:none}
@keyframes spin{to{transform:rotate(360deg)}}
@keyframes fadeIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}

/* header */
.hdr{position:sticky;top:0;z-index:50;display:flex;justify-content:space-between;align-items:center;
padding:10px 14px;padding-top:calc(10px + env(safe-area-inset-top,0px));
border-bottom:1px solid var(--line);background:rgba(10,10,10,.92);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px)}
.brand{display:flex;align-items:center;gap:8px}
.brand-m{width:28px;height:28px;background:var(--acid);color:var(--ink);display:grid;place-items:center;
font-family:var(--disp);font-size:16px;transform:rotate(-6deg);box-shadow:2px 2px 0 var(--blood)}
.brand-n{line-height:1}
.brand-n b{font-family:var(--disp);font-size:16px;color:var(--bone);display:block}
.brand-n small{font-family:var(--mono);font-size:7px;letter-spacing:.35em;color:var(--mute)}
.hdr-date{font-family:var(--mono);font-size:9px;color:var(--mute);letter-spacing:.08em}

/* page title */
.ptitle{padding:12px 16px;border-bottom:1px solid var(--line);background:rgba(10,10,10,.5)}
.ptitle h2{font-family:var(--disp);font-size:22px;color:var(--bone);line-height:1}
.ptitle small{font-family:var(--mono);font-size:9px;color:var(--mute);letter-spacing:.12em;margin-top:3px;display:block}

/* bottom nav */
.bnav{position:fixed;bottom:0;left:50%;transform:translateX(-50%);width:100%;max-width:480px;
display:flex;background:rgba(10,10,10,.96);backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
border-top:1px solid var(--line);z-index:50;padding-bottom:var(--safe-b)}
.bnav button{flex:1;padding:8px 0 6px;display:flex;flex-direction:column;align-items:center;gap:1px;
background:0;border:0;cursor:pointer;color:var(--mute);transition:color .2s}
.bnav button.on{color:var(--acid)}
.bnav button .ico{font-size:18px}
.bnav button .lb{font-family:var(--mono);font-size:7px;letter-spacing:.06em;line-height:1.3}

/* shared */
.page{padding-bottom:calc(80px + var(--safe-b));animation:fadeIn .3s ease}
.card{background:var(--ink2);border:1px solid var(--line);border-radius:10px;padding:14px 12px;margin-bottom:10px;position:relative}
.card-label{position:absolute;top:-9px;left:12px;background:var(--ink);padding:0 6px;font-family:var(--mono);font-size:9px;letter-spacing:.25em;color:var(--acid)}
.chip{display:inline-flex;align-items:center;gap:4px;padding:7px 13px;border-radius:20px;border:1px solid var(--line);
background:0;color:var(--bone2);font-family:var(--mono);font-size:10px;letter-spacing:.08em;cursor:pointer;white-space:nowrap}
.chip.on{background:var(--acid);color:var(--ink);border-color:var(--acid)}
.btn-main{width:100%;padding:16px;background:var(--acid);color:var(--ink);border:0;
font-family:var(--disp);font-size:20px;letter-spacing:.06em;cursor:pointer;border-radius:8px}
.btn-main:active{opacity:.85;transform:scale(.99)}
.btn-main.loading{background:#333}
.btn-main.danger{background:0;border:1px solid var(--blood);color:var(--blood);font-family:var(--mono);font-size:11px;letter-spacing:.1em}
.int-bar{display:flex;gap:2px;margin-top:4px}
.int-bar span{flex:1;height:5px;border-radius:2px;background:var(--line)}

/* strategy block */
.strat{padding:12px 14px;border-left:3px solid var(--acid);background:rgba(216,255,59,.04);border-radius:0 8px 8px 0;margin:12px 0}
.strat .sl{font-family:var(--mono);font-size:9px;letter-spacing:.25em;color:var(--acid);margin-bottom:5px}
.strat p{font-size:13px;font-weight:300;color:var(--bone2);line-height:1.6;margin:0}

/* timer */
.timer-box{background:var(--ink2);border:1px solid var(--line);border-radius:12px;padding:16px;position:relative;margin:12px 0}
.timer-modes{display:flex;border:1px solid var(--line);border-radius:8px;overflow:hidden;margin-bottom:10px}
.timer-modes button{flex:1;padding:9px 4px;text-align:center;cursor:pointer;font-family:var(--mono);font-size:10px;
letter-spacing:.08em;border:0;background:var(--ink);color:var(--mute);font-weight:400}
.timer-modes button.on{background:var(--acid);color:var(--ink);font-weight:700}
.timer-def{font-size:11px;color:var(--mute);line-height:1.5;margin-bottom:12px;padding:8px 10px;background:rgba(255,255,255,.03);border-radius:6px}
.timer-def strong{color:var(--acid)}
.timer-display{text-align:center;font-family:var(--mono);font-weight:700;font-size:56px;line-height:1;
color:var(--bone);letter-spacing:-.04em;font-variant-numeric:tabular-nums;margin:6px 0 10px}
.timer-display .ms{font-size:22px;color:var(--mute)}
.timer-targets{display:flex;align-items:center;justify-content:center;gap:6px;margin-bottom:10px}
.timer-targets span{font-family:var(--mono);font-size:10px;color:var(--mute)}
.timer-targets button{padding:4px 8px;border-radius:4px;border:1px solid var(--line);background:0;color:var(--mute);
font-family:var(--mono);font-size:10px;cursor:pointer}
.timer-targets button.on{border-color:var(--acid);background:var(--acid);color:var(--ink)}
.timer-go{width:100%;border:0;padding:14px;font-family:var(--disp);font-size:20px;letter-spacing:.05em;cursor:pointer;border-radius:6px;background:var(--acid);color:var(--ink)}
.timer-go.running{background:var(--blood);color:var(--bone)}
.timer-go:active{opacity:.85}
.timer-sub{display:flex;gap:6px;margin-top:6px}
.timer-sub button{flex:1;background:0;border:1px solid var(--line);color:var(--bone2);padding:9px;
font-family:var(--mono);font-size:9px;letter-spacing:.15em;cursor:pointer;border-radius:4px}
.timer-sub button:active{border-color:var(--acid);color:var(--acid)}
.emom-ind{text-align:center;margin-bottom:8px;font-family:var(--mono);font-size:11px}
.amrap-btn{text-align:center;margin-bottom:8px}
.amrap-btn button{padding:6px 16px;border-radius:6px;border:1px solid var(--acid);background:rgba(216,255,59,.1);
color:var(--acid);font-family:var(--mono);font-size:11px;cursor:pointer;letter-spacing:.1em}

/* movement chip */
.mv-chip{display:inline-flex;align-items:center;gap:4px;padding:4px 10px;background:var(--ink2);
border:1px solid var(--line);border-radius:6px;font-family:var(--mono);font-size:10px;color:var(--bone2);margin:0 4px 4px 0}

/* workout grid */
.wgrid{display:grid;grid-template-columns:1fr 1fr;gap:8px;padding:0 16px}
.wcard{background:var(--ink2);border:1px solid var(--line);border-radius:10px;overflow:hidden;cursor:pointer;text-align:left}
.wcard:active{opacity:.85}
.wcard .img{position:relative;height:90px;overflow:hidden;background:var(--ink3)}
.wcard .img img{width:100%;height:100%;object-fit:cover;filter:brightness(.4)}
.wcard .img .nm{position:absolute;bottom:6px;left:8px;right:8px}
.wcard .img .nm b{font-family:var(--disp);font-size:20px;line-height:.95;color:var(--bone);display:block}
.wcard .img .nm small{font-family:var(--mono);font-size:8px;color:var(--bone2);letter-spacing:.08em}
.wcard .img .int{position:absolute;top:5px;right:5px;padding:2px 6px;background:rgba(0,0,0,.65);border-radius:3px;
font-family:var(--mono);font-size:8px}
.wcard .info{padding:8px 8px 10px}
.wcard .info .row{display:flex;justify-content:space-between;font-family:var(--mono);font-size:8px;color:var(--mute)}

/* record list */
.rec-item{width:100%;display:flex;align-items:center;gap:12px;background:var(--ink2);border:1px solid var(--line);
border-radius:10px;padding:14px;margin-bottom:8px;cursor:pointer;text-align:left}
.rec-item:active{opacity:.85}
.rec-item .dot{width:44px;height:44px;border-radius:8px;display:grid;place-items:center;font-family:var(--disp);font-size:18px;flex-shrink:0}
.rec-item .body{flex:1;min-width:0}
.rec-item .body b{font-size:15px;font-weight:500;color:var(--bone);display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.rec-item .body small{font-family:var(--mono);font-size:10px;color:var(--mute);margin-top:2px;display:block}

/* form */
.field{margin-bottom:12px}
.field label{font-family:var(--mono);font-size:10px;color:var(--mute);letter-spacing:.15em;display:block;margin-bottom:4px}
.field input,.field textarea,.field select{width:100%;background:var(--ink2);border:1px solid var(--line);border-radius:8px;
padding:10px;color:var(--bone);font-size:14px;resize:vertical}
input[type=range]{accent-color:var(--acid);width:100%}
input[type=date]{color-scheme:dark}
</style>
</head>
<body>
<div id="app" style="max-width:480px;margin:0 auto;min-height:100vh;position:relative"></div>

<script crossorigin src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<script type="text/babel">
const {useState,useEffect,useRef,useCallback}=React;

/* ── storage ── */
const LS={
  get(k){try{const v=localStorage.getItem("cf_"+k);return v?JSON.parse(v):null}catch{return null}},
  set(k,v){try{localStorage.setItem("cf_"+k,JSON.stringify(v))}catch{}}
};

/* ── images ── */
const mImg={抓舉:"1541534741688-6078c6bfb5c5",上膊:"1534438327276-14e5300c3a48",硬舉:"1598575468023-85b93909b61d",
蹲舉:"1574680096145-d05b474e2155",推舉:"1532029837206-abbe2b7620e3",引體向上:"1598971639058-a513005e371e",
壺鈴:"1517344884509-a0c97ec11bcc",跑步:"1476480862126-209bfaa8edc8",划船:"1519505907962-0a6cb0167c73",
跳繩:"1434682881908-b43d0467b798",波比跳:"1599058945522-28d584b6f0ff",牆球:"1534258936925-c58bed479fcb",
跳箱:"1601422407692-ec4eeec1d9b3",體操:"1544367567-0f2fcb009e0b",綜合:"1534438327276-14e5300c3a48",恢復:"1544367567-0f2fcb009e0b",肌力:"1574680096145-d05b474e2155"};
const iUrl=k=>`https://images.unsplash.com/photo-${mImg[k]||mImg["綜合"]}?w=400&h=300&fit=crop`;
const getTag=tags=>{for(const t of tags){if(mImg[t])return t}return"綜合"};
const intColor=i=>i>=9?"#ef4444":i>=7?"#f97316":i>=4?"#facc15":"#4ade80";

/* ── library ── */
const defaultLib=[
{id:"recover1",name:"主動恢復",nameEn:"Active Recovery",cat:"恢復",intensity:2,time:"20-30",tags:["恢復"],movements:["划船 2000m","滾筒放鬆","靜態伸展"],rx:"輕鬆划船 2000m\n全身滾筒放鬆 10 分鐘\n靜態伸展 10 分鐘",tip:"心率 Zone 1-2。專注呼吸。",tm:"fortime"},
{id:"mobility",name:"關節活動度",nameEn:"Mobility Flow",cat:"恢復",intensity:1,time:"15-20",tags:["恢復"],movements:["髖關節繞環","肩繞環","深蹲靜坐"],rx:"3 回合：\n10 髖關節繞環（每側）\n10 肩繞環\n1 分鐘深蹲靜坐",tip:"不追求速度，專注完整幅度。",tm:"emom"},
{id:"annie",name:"Annie",nameEn:"Annie",cat:"代謝體能",intensity:5,time:"5-10",tags:["跳繩"],movements:["雙迴旋跳繩","AbMat仰臥起坐"],rx:"50-40-30-20-10\n雙迴旋跳繩 Double-Under\nAbMat 仰臥起坐",scaled:"單迴旋跳繩 + AbMat 仰臥起坐",tip:"節奏快、過渡短。",tm:"fortime"},
{id:"cindy",name:"Cindy",nameEn:"Cindy",cat:"體操",intensity:6,time:"20",tags:["引體向上"],movements:["引體向上 x5","伏地挺身 x10","深蹲 x15"],rx:"AMRAP 20 分鐘：\n5 引體向上\n10 伏地挺身\n15 深蹲",scaled:"5環划船+10跪姿伏地+15深蹲",tip:"目標 20+ 回合。穩定節奏。",tm:"amrap"},
{id:"karen",name:"Karen",nameEn:"Karen",cat:"代謝體能",intensity:6,time:"6-14",tags:["牆球"],movements:["牆球 x150"],rx:"計時完成：\n150 牆球 Wall-Ball\n♂20lb/10呎 ♀14lb/9呎",scaled:"100 牆球（♂14lb/♀10lb）",tip:"保持節奏比速度重要。",tm:"fortime"},
{id:"helen",name:"Helen",nameEn:"Helen",cat:"代謝體能",intensity:7,time:"8-14",tags:["跑步","壺鈴","引體向上"],movements:["跑步 400m","壺鈴擺盪 x21","引體向上 x12"],rx:"3 回合：\n400m 跑步\n21 壺鈴擺盪（♂24/♀16KG）\n12 引體向上",scaled:"3回合：400m跑+15壺鈴(♂16)+12環划船",tip:"跑步 2 分鐘內。壺鈴不間斷。",tm:"fortime"},
{id:"jackie",name:"Jackie",nameEn:"Jackie",cat:"代謝體能",intensity:7,time:"6-12",tags:["划船","推舉","引體向上"],movements:["划船 1000m","推舉 x50","引體向上 x30"],rx:"計時完成：\n1000m 划船\n50 推舉 Thruster（♂20/♀15KG）\n30 引體向上",scaled:"1000m划船+35推舉+20環划船",tip:"划船 4 分鐘內。推舉保持大組。",tm:"fortime"},
{id:"kelly",name:"Kelly",nameEn:"Kelly",cat:"代謝體能",intensity:8,time:"25-40",tags:["跑步","跳箱","牆球"],movements:["跑步 400m","跳箱 x30","牆球 x30"],rx:"5 回合：\n400m 跑步\n30 跳箱（♂24\"/♀20\"）\n30 牆球（♂20/♀14lb）",scaled:"4回合：400m+20跳箱+20牆球",tip:"穩定性是關鍵。每回合 6 分鐘內。",tm:"fortime"},
{id:"diane",name:"Diane",nameEn:"Diane",cat:"舉重",intensity:8,time:"5-12",tags:["硬舉"],movements:["硬舉 21-15-9","倒立伏地挺身 21-15-9"],rx:"21-15-9\n硬舉（♂102/♀70KG）\n倒立伏地挺身 HSPU",scaled:"硬舉(♂70/♀47KG)+墊高HSPU",tip:"硬舉大組完成。HSPU 穩定節奏。",tm:"fortime"},
{id:"grace",name:"Grace",nameEn:"Grace",cat:"舉重",intensity:8,time:"3-6",tags:["上膊"],movements:["上膊挺舉 x30"],rx:"計時完成：\n30 上膊挺舉 Clean & Jerk\n♂61/♀43KG",scaled:"30 C&J（♂43/♀30KG）",tip:"衝刺型。Touch-and-Go。",tm:"fortime"},
{id:"fran",name:"Fran",nameEn:"Fran",cat:"代謝體能",intensity:9,time:"3-8",tags:["推舉","引體向上"],movements:["推舉 21-15-9","引體向上 21-15-9"],rx:"21-15-9\n推舉 Thruster（♂43/♀30KG）\n引體向上",scaled:"推舉(♂30/♀20KG)+跳躍引體",tip:"目標 Sub-5。大組數不間斷。",tm:"fortime"},
{id:"dt",name:"DT",nameEn:"DT (Hero)",cat:"舉重",intensity:9,time:"8-15",tags:["硬舉","上膊","推舉"],movements:["硬舉 x12","懸垂上膊 x9","推舉挺舉 x6"],rx:"5 回合：\n12 硬舉 / 9 懸垂力量上膊 / 6 推舉挺舉\n♂70/♀47KG",scaled:"♂47/♀34KG",tip:"英雄課表。握力管理是重點。",tm:"fortime"},
{id:"murph",name:"Murph",nameEn:"Murph (Hero)",cat:"代謝體能",intensity:10,time:"35-60",tags:["跑步","引體向上"],movements:["跑步 1英里","引體向上 x100","伏地挺身 x200","深蹲 x300","跑步 1英里"],rx:"計時完成（可穿背心）：\n1 英里跑步\n100 引體向上 / 200 伏地挺身 / 300 深蹲\n1 英里跑步",scaled:"不穿背心。50引體+100伏地+150深蹲",tip:"經典拆分：20回合 5-10-15。",tm:"fortime"},
{id:"emom16",name:"輕鬆EMOM",nameEn:"Easy EMOM 16",cat:"代謝體能",intensity:3,time:"16",tags:["壺鈴"],movements:["壺鈴擺盪 x10","伏地挺身 x8","深蹲 x12","棒式 20s"],rx:"EMOM 16 分鐘（4分鐘循環）：\nMin1: 10 壺鈴擺盪\nMin2: 8 伏地挺身\nMin3: 12 深蹲\nMin4: 20秒棒式",tip:"輕鬆節奏。每分鐘至少休息20秒。",tm:"emom"},
{id:"str_sq",name:"背蹲肌力",nameEn:"Back Squat",cat:"肌力",intensity:7,time:"25-30",tags:["蹲舉"],movements:["背蹲舉 5-5-5-3-3-1-1"],rx:"背蹲舉 Back Squat\n5-5-5-3-3-1-1\n逐組加重至當日最大",tip:"從60% 1RM起始。組間休2-3分鐘。",tm:"fortime"},
{id:"str_dl",name:"硬舉肌力",nameEn:"Deadlift Strength",cat:"肌力",intensity:7,time:"25-30",tags:["硬舉"],movements:["硬舉 5-5-3-3-1-1-1"],rx:"硬舉 Deadlift\n5-5-3-3-1-1-1\n逐組加重至當日最大",tip:"核心穩定。單次間休3分鐘。",tm:"fortime"},
{id:"chipper",name:"長距離Chipper",nameEn:"Long Chipper",cat:"代謝體能",intensity:8,time:"25-40",tags:["綜合"],movements:["划船 50cal","跳箱 x40","壺鈴擺盪 x30","波比跳 x20","跑步 400m"],rx:"計時完成：\n50卡划船 / 40跳箱(24/20\")\n30壺鈴擺盪(24/16KG) / 20波比跳\n400m跑步",tip:"單程不回頭。快速過渡。",tm:"fortime"},
];

const cats=["全部","代謝體能","肌力","舉重","體操","技巧","恢復"];
const intLevels=[{l:"輕鬆",r:[1,3],c:"#4ade80"},{l:"中等",r:[4,6],c:"#facc15"},{l:"高強度",r:[7,8],c:"#f97316"},{l:"極限",r:[9,10],c:"#ef4444"}];

/* ── Timer definitions ── */
const tDefs={
  fortime:{name:"For Time 計時完成",desc:"用最快的時間完成指定的任務 (WOD)。"},
  amrap:{name:"AMRAP 盡可能多回合",desc:"As Many Rounds/Reps As Possible：在限定時間內，盡可能做最多輪或最多次指定的動作組合。"},
  emom:{name:"EMOM 每分鐘循環",desc:"Every Minute On the Minute：每一分鐘的開始都做指定的動作與次數，剩下的時間就是休息時間。"}
};

/* ── IntBar ── */
function IntBar({level}){
  return <div className="int-bar">{Array.from({length:10},(_,i)=><span key={i} style={{background:i<level?intColor(level):undefined}}/>)}</div>;
}

/* ═══ MULTI-MODE TIMER ═══ */
function MultiTimer({defaultMode="fortime"}){
  const [mode,setMode]=useState(defaultMode);
  const [running,setRunning]=useState(false);
  const [elapsed,setElapsed]=useState(0);
  const [target,setTarget]=useState(mode==="amrap"?20:mode==="emom"?10:15);
  const [curMin,setCurMin]=useState(0);
  const [rounds,setRounds]=useState(0);
  const sRef=useRef(0),eRef=useRef(0),rRef=useRef(null);
  const aCtx=useRef(null);

  const beep=()=>{try{if(!aCtx.current)aCtx.current=new(window.AudioContext||window.webkitAudioContext)();const o=aCtx.current.createOscillator(),g=aCtx.current.createGain();o.connect(g);g.connect(aCtx.current.destination);o.frequency.value=880;g.gain.value=.3;o.start();o.stop(aCtx.current.currentTime+.15)}catch{}};

  const tick=useCallback(()=>{
    const ms=eRef.current+(performance.now()-sRef.current);
    setElapsed(ms);
    if(mode==="emom"){const cm=Math.floor(ms/60000);setCurMin(p=>{if(cm!==p&&cm<target)beep();return cm})}
    if((mode==="amrap"||mode==="emom")&&ms>=target*60000){beep();setRunning(false);cancelAnimationFrame(rRef.current);eRef.current=target*60000;return}
    rRef.current=requestAnimationFrame(tick);
  },[mode,target]);

  const toggle=()=>{
    if(!running){sRef.current=performance.now();setRunning(true);rRef.current=requestAnimationFrame(tick)}
    else{eRef.current+=performance.now()-sRef.current;setRunning(false);cancelAnimationFrame(rRef.current)}
  };
  const reset=()=>{setRunning(false);setElapsed(0);eRef.current=0;setCurMin(0);setRounds(0);cancelAnimationFrame(rRef.current)};
  useEffect(()=>()=>cancelAnimationFrame(rRef.current),[]);
  useEffect(()=>{reset();setTarget(mode==="amrap"?20:mode==="emom"?10:15)},[mode]);

  const pad=n=>String(n).padStart(2,"0");
  const isCD=mode!=="fortime";
  const dMs=isCD?Math.max(0,target*60000-elapsed):elapsed;
  const m=Math.floor(dMs/60000),s=Math.floor((dMs%60000)/1000),cs=Math.floor((dMs%1000)/10);

  return(
    <div className="timer-box">
      <div className="timer-modes">
        {Object.keys(tDefs).map(k=><button key={k} className={mode===k?"on":""} onClick={()=>setMode(k)}>{k==="fortime"?"FOR TIME":k.toUpperCase()}</button>)}
      </div>
      <div className="timer-def"><strong>{tDefs[mode].name}</strong>：{tDefs[mode].desc}</div>

      {isCD&&<div className="timer-targets">
        <span>目標</span>
        {[5,8,10,12,15,20].map(v=><button key={v} className={target===v?"on":""} onClick={()=>{if(!running){setTarget(v);reset()}}}>{v}</button>)}
        <span>min</span>
      </div>}

      <div className="timer-display">{pad(m)}:{pad(s)}<span className="ms">.{pad(cs)}</span></div>

      {mode==="emom"&&elapsed>0&&<div className="emom-ind"><span style={{color:"#d8ff3b"}}>第 {curMin+1} 分鐘</span><span style={{color:"#6e6e66",marginLeft:8}}>剩餘 {Math.ceil(60-(elapsed%60000)/1000)}s</span></div>}
      {mode==="amrap"&&<div className="amrap-btn"><button onClick={()=>setRounds(r=>r+1)}>+ 回合 ROUND ({rounds})</button></div>}

      <button className={"timer-go"+(running?" running":"")} onClick={toggle}>
        {running?"暫停 PAUSE":elapsed>0?"繼續 RESUME":"開始 START"}
      </button>
      <div className="timer-sub">
        <button onClick={reset}>RESET</button>
        {mode==="fortime"&&<button onClick={()=>setRounds(r=>r+1)}>LAP ({rounds})</button>}
      </div>
    </div>
  );
}

/* ═══ TAB 1: WOD ═══ */
function TabWod(){
  const [wod,setWod]=useState(null);
  const [loading,setLoading]=useState(false);
  const [err,setErr]=useState(null);
  const [scale,setScale]=useState("rx");
  const [dateIn,setDateIn]=useState(()=>new Date().toISOString().slice(0,10));

  const fetchWod=async()=>{
    setLoading(true);setErr(null);setWod(null);
    try{
      const [y,mo,da]=dateIn.split("-");
      const res=await fetch("https://api.anthropic.com/v1/messages",{
        method:"POST",headers:{"Content-Type":"application/json"},
        body:JSON.stringify({model:"claude-sonnet-4-20250514",max_tokens:1200,
          tools:[{type:"web_search_20250305",name:"web_search"}],
          messages:[{role:"user",content:`搜尋 CrossFit.com WOD 日期：${y}年${parseInt(mo)}月${parseInt(da)}日。搜尋 "crossfit.com ${y}${mo}${da}" 或 "crossfit workout of the day ${parseInt(mo)}/${parseInt(da)}/${y}"。回傳純JSON（不要markdown backticks）：{"date":"${mo}/${da}","weekday":"星期X","type":"rest或time或amrap或strength或benchmark","typeLabel":"中文類型","name":"基準課表名或空","rx_desc":"RX內容繁中（動作後括號附英文）","rx_weight":"RX重量","int_desc":"中階版","int_weight":"中階重量","beg_desc":"初階版","beg_weight":"初階重量","strategy":"策略建議繁中","movements":"主要動作逗號分隔","rest_article":"休息日推薦閱讀"}`}]
        })
      });
      const data=await res.json();
      const text=data.content?.map(b=>b.type==="text"?b.text:"").filter(Boolean).join("\n")||"";
      setWod(JSON.parse(text.replace(/```json|```/g,"").trim()));
    }catch(e){setErr("同步失敗。請在 claude.ai 的 Artifact 中使用同步功能。")}
    setLoading(false);
  };

  const scales=[{key:"rx",l:"RX 標準"},{key:"int",l:"中階"},{key:"beg",l:"初階"}];
  const bc=t=>t==="rest"?"background:#1a1a1a;color:#6e6e66;border:1px solid #2a2a26":t==="strength"?"background:#3b8fff;color:#f4f1e8":t==="amrap"?"background:#ff3b1f;color:#f4f1e8":"background:#d8ff3b;color:#0a0a0a";

  return(
    <div className="page" style={{padding:"0 16px 100px"}}>
      <div style={{display:"flex",gap:8,marginBottom:10,marginTop:16}}>
        <input type="date" value={dateIn} min="2026-03-01" max={new Date().toISOString().slice(0,10)} onChange={e=>setDateIn(e.target.value)} style={{flex:1,background:"#111",border:"1px solid #2a2a26",borderRadius:8,padding:12,color:"#f4f1e8",fontFamily:"var(--mono)",fontSize:13}}/>
      </div>
      <button className={"btn-main"+(loading?" loading":"")} onClick={fetchWod} disabled={loading}>
        {loading?"⏳ 同步中...":"⚡ 同步課表 Sync WOD"}
      </button>
      {err&&<div style={{color:"#ff3b1f",fontFamily:"var(--mono)",fontSize:11,marginTop:8,textAlign:"center"}}>{err}</div>}

      {!wod&&!loading&&(
        <div style={{textAlign:"center",padding:"50px 0",color:"#6e6e66"}}>
          <div style={{fontSize:48,marginBottom:14}}>🏋️</div>
          <div style={{fontFamily:"var(--disp)",fontSize:28,color:"#f4f1e8",marginBottom:6}}>選擇日期並同步</div>
          <div style={{fontSize:13,fontWeight:300,lineHeight:1.6}}>可選 2026/03/01 起至今天<br/>即時從 CrossFit.com 抓取 WOD</div>
          <div style={{fontSize:11,color:"#6e6e66",marginTop:16,padding:12,border:"1px solid #2a2a26",borderRadius:8}}>💡 同步功能需在 claude.ai Artifact 環境中使用</div>
        </div>
      )}

      {wod&&(
        <div style={{marginTop:16,animation:"fadeIn .4s ease"}}>
          <div style={{display:"flex",justifyContent:"space-between",alignItems:"flex-start",marginBottom:16,flexWrap:"wrap",gap:8}}>
            <div><div style={{fontFamily:"var(--disp)",fontSize:44,lineHeight:.9,color:"#f4f1e8"}}>{wod.date}</div><div style={{fontFamily:"var(--mono)",fontSize:11,color:"#6e6e66",marginTop:3}}>{wod.weekday}</div></div>
            <span style={{padding:"7px 14px",fontFamily:"var(--mono)",fontSize:10,fontWeight:700,letterSpacing:".18em",borderRadius:4,...Object.fromEntries(bc(wod.type).split(";").map(s=>{const[k,v]=s.split(":");return[k.trim(),v.trim()]}))}}>{wod.typeLabel}</span>
          </div>

          {wod.type==="rest"?(
            <div style={{textAlign:"center",padding:"40px 0"}}>
              <div style={{fontSize:56,marginBottom:14}}>🧘</div>
              <div style={{fontFamily:"var(--disp)",fontSize:40,color:"#f4f1e8",marginBottom:6}}>休息日 Rest Day</div>
              <div style={{fontSize:14,fontWeight:300,color:"#ccc8b8",lineHeight:1.6}}>好好恢復！想加練請到 Workout Choices 📚</div>
              {wod.rest_article&&<div className="card" style={{marginTop:20,textAlign:"left",maxWidth:360,marginLeft:"auto",marginRight:"auto"}}><div className="card-label">◆ 推薦閱讀</div><div style={{fontSize:13,color:"#f4f1e8",marginTop:4}}>{wod.rest_article}</div></div>}
            </div>
          ):(
            <>
              {wod.name&&<div style={{fontFamily:"var(--disp)",fontSize:32,color:"#d8ff3b",marginBottom:10}}>"{wod.name}"</div>}
              {wod.movements&&<div style={{marginBottom:12,display:"flex",flexWrap:"wrap"}}>{wod.movements.split(/[,，、]/).map((m,i)=><span key={i} className="mv-chip">{m.trim()}</span>)}</div>}
              <div style={{display:"flex",border:"1px solid #2a2a26",borderRadius:8,overflow:"hidden",marginBottom:4}}>
                {scales.map(({key,l})=><button key={key} onClick={()=>setScale(key)} style={{flex:1,padding:10,textAlign:"center",cursor:"pointer",fontFamily:"var(--mono)",fontSize:10,border:"none",background:scale===key?"#d8ff3b":"#0a0a0a",color:scale===key?"#0a0a0a":"#6e6e66",fontWeight:scale===key?700:400}}>{l}</button>)}
              </div>
              <div className="card" style={{whiteSpace:"pre-line",fontSize:14,lineHeight:1.7,marginTop:10}}>
                <div className="card-label">{scale==="rx"?"RX 標準":scale==="int"?"中階":"初階"}</div>
                <div style={{marginTop:4}}>{wod[scale+"_desc"]}</div>
                <div style={{marginTop:8,paddingTop:8,borderTop:"1px dashed #2a2a26",fontFamily:"var(--mono)",fontSize:11,color:"#ccc8b8"}}>{wod[scale+"_weight"]}</div>
              </div>
              {wod.strategy&&<div className="strat"><div className="sl">◆ 策略建議 Strategy</div><p>{wod.strategy}</p></div>}
              <MultiTimer defaultMode={wod.type==="amrap"?"amrap":"fortime"}/>
            </>
          )}
        </div>
      )}
    </div>
  );
}

/* ═══ TAB 2: LIBRARY ═══ */
function TabLib(){
  const [customs,setCustoms]=useState(()=>LS.get("customs")||[]);
  const [catF,setCatF]=useState("全部");
  const [intF,setIntF]=useState(null);
  const [sel,setSel]=useState(null);
  const [showAdd,setShowAdd]=useState(false);
  const [ceMap,setCeMap]=useState({});
  const [done,setDone]=useState(null);

  const saveC=c=>{setCustoms(c);LS.set("customs",c)};
  const all=[...defaultLib,...customs];
  const filtered=all.filter(w=>{if(catF!=="全部"&&w.cat!==catF)return false;if(intF){if(w.intensity<intF[0]||w.intensity>intF[1])return false}return true});

  const complete=w=>{
    const rec={id:Date.now(),date:new Date().toISOString(),name:w.name,nameEn:w.nameEn||"",cat:w.cat,intensity:w.intensity,time:w.time,rx:w.rx,customNotes:ceMap[w.id]||"",movements:w.movements};
    const prev=LS.get("records")||[];
    LS.set("records",[rec,...prev]);
    setDone(w.id);setTimeout(()=>setDone(null),2000);
  };

  /* Add form */
  if(showAdd){
    const [f,sF]=useState({name:"",nameEn:"",cat:"代謝體能",intensity:5,time:"10-15",movements:[""],rx:"",scaled:"",tip:"",tm:"fortime",tags:["綜合"]});
    const save=()=>{if(!f.name)return;saveC([...customs,{...f,id:"c_"+Date.now()}]);setShowAdd(false)};
    return(
      <div className="page" style={{padding:"16px"}}>
        <button onClick={()=>setShowAdd(false)} style={{background:"none",border:"none",color:"#d8ff3b",fontFamily:"var(--mono)",fontSize:11,cursor:"pointer",marginBottom:14}}>← 返回 Back</button>
        <div style={{fontFamily:"var(--disp)",fontSize:28,color:"#f4f1e8",marginBottom:16}}>新增課表 Add Workout</div>
        {[{k:"name",l:"課表名稱 Name *",p:"我的WOD"},{k:"nameEn",l:"英文名 English",p:"My WOD"},{k:"time",l:"預估時間 Time (min)",p:"10-15"},
          {k:"rx",l:"RX 內容 Prescription *",p:"動作與次數...",m:1},{k:"scaled",l:"中階/初階 Scaled",p:"降低重量...",m:1},{k:"tip",l:"策略 Tips",p:"節奏建議...",m:1}
        ].map(({k,l,p,m})=>(
          <div key={k} className="field"><label>{l}</label>
            {m?<textarea value={f[k]} onChange={e=>sF({...f,[k]:e.target.value})} placeholder={p} rows={3}/>
            :<input value={f[k]} onChange={e=>sF({...f,[k]:e.target.value})} placeholder={p}/>}
          </div>
        ))}
        <div className="field"><label>類型 Category</label>
          <div style={{display:"flex",flexWrap:"wrap",gap:6}}>{cats.filter(c=>c!=="全部").map(c=><button key={c} className={"chip"+(f.cat===c?" on":"")} onClick={()=>sF({...f,cat:c})}>{c}</button>)}</div>
        </div>
        <div className="field"><label>強度 Intensity: {f.intensity}/10</label>
          <input type="range" min={1} max={10} value={f.intensity} onChange={e=>sF({...f,intensity:+e.target.value})}/>
          <IntBar level={f.intensity}/>
        </div>
        <div className="field"><label>動作 Movements（每行一個）</label>
          <textarea value={f.movements.join("\n")} onChange={e=>sF({...f,movements:e.target.value.split("\n")})} rows={3} placeholder={"硬舉 x12\n引體向上 x10"}/>
        </div>
        <button className="btn-main" onClick={save}>儲存課表 Save</button>
      </div>
    );
  }

  /* Detail */
  if(sel){
    const w=sel;const ce=ceMap[w.id]||"";
    return(
      <div className="page" style={{padding:"0 16px 100px"}}>
        <button onClick={()=>setSel(null)} style={{display:"block",width:"100%",background:"none",border:"none",borderBottom:"1px solid #2a2a26",color:"#d8ff3b",fontFamily:"var(--mono)",fontSize:11,cursor:"pointer",padding:"12px 0",textAlign:"left",letterSpacing:".1em"}}>← 返回課表庫 Back</button>
        <div style={{position:"relative",borderRadius:12,overflow:"hidden",margin:"14px 0",height:160}}>
          <img src={iUrl(getTag(w.tags||["綜合"]))} style={{width:"100%",height:"100%",objectFit:"cover",filter:"brightness(.4)"}} onError={e=>e.target.style.background="#222"}/>
          <div style={{position:"absolute",bottom:14,left:14}}><div style={{fontFamily:"var(--disp)",fontSize:36,lineHeight:.9,color:"#f4f1e8"}}>{w.name}</div><div style={{fontFamily:"var(--mono)",fontSize:10,color:"#ccc8b8",marginTop:3}}>{w.nameEn}</div></div>
          <div style={{position:"absolute",top:10,right:10,display:"flex",gap:5}}>
            <span style={{padding:"3px 8px",background:"rgba(0,0,0,.6)",borderRadius:4,fontFamily:"var(--mono)",fontSize:9,color:"#f4f1e8"}}>{w.cat}</span>
            <span style={{padding:"3px 8px",background:"rgba(0,0,0,.6)",borderRadius:4,fontFamily:"var(--mono)",fontSize:9,color:intColor(w.intensity)}}>{w.intensity}/10</span>
          </div>
        </div>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr",gap:6,marginBottom:12}}>
          {[{l:"時長 Time",v:w.time,u:"MIN"},{l:"類型 Type",v:w.cat},{l:"強度",v:w.intensity,u:"/10"}].map(({l,v,u},i)=>(
            <div key={i} style={{background:"#111",border:"1px solid #2a2a26",borderRadius:8,padding:10,textAlign:"center"}}>
              <div style={{fontFamily:"var(--mono)",fontSize:8,color:"#6e6e66",letterSpacing:".2em",marginBottom:3}}>{l}</div>
              <div style={{fontFamily:"var(--disp)",fontSize:20,color:"#f4f1e8"}}>{v}{u&&<span style={{fontFamily:"var(--mono)",fontSize:9,color:"#6e6e66",marginLeft:2}}>{u}</span>}</div>
              {l==="強度"&&<IntBar level={v}/>}
            </div>
          ))}
        </div>
        <div style={{display:"flex",flexWrap:"wrap",marginBottom:12}}>{(w.movements||[]).map((m,i)=><span key={i} className="mv-chip">{m}</span>)}</div>
        <div className="card"><div className="card-label">RX 標準</div><div style={{whiteSpace:"pre-line",fontSize:14,lineHeight:1.7,marginTop:4}}>{w.rx}</div></div>
        {w.scaled&&<div className="card"><div className="card-label" style={{color:"#facc15"}}>中階/初階 Scaled</div><div style={{whiteSpace:"pre-line",fontSize:13,lineHeight:1.7,color:"#ccc8b8",marginTop:4}}>{w.scaled}</div></div>}

        {/* Custom weight/reps */}
        <div style={{background:"#111",border:"1px solid rgba(216,255,59,.2)",borderRadius:8,padding:"14px 12px",marginBottom:12,position:"relative"}}>
          <div style={{position:"absolute",top:-9,left:12,background:"#0a0a0a",padding:"0 6px",fontFamily:"var(--mono)",fontSize:9,letterSpacing:".2em",color:"#d8ff3b"}}>✏️ 自訂重量/次數 Customize</div>
          <textarea value={ce} onChange={e=>setCeMap({...ceMap,[w.id]:e.target.value})} placeholder={"在此輸入自訂重量與次數...\n例：硬舉改 80KG / 引體改 8 下"} rows={3} style={{width:"100%",background:"transparent",border:"none",color:"#f4f1e8",fontSize:13,resize:"vertical",outline:"none",lineHeight:1.6,marginTop:4}}/>
        </div>

        {w.tip&&<div className="strat"><div className="sl">◆ 策略建議 Strategy</div><p>{w.tip}</p></div>}
        <MultiTimer defaultMode={w.tm||"fortime"}/>
        <button className="btn-main" style={{marginTop:14,background:done===w.id?"#22c55e":"#d8ff3b"}} onClick={()=>complete(w)}>
          {done===w.id?"✓ 已記錄 Saved!":"✅ 訓練完成 Complete Workout"}
        </button>
      </div>
    );
  }

  /* List */
  return(
    <div className="page">
      <div style={{padding:"14px 16px 8px"}}><div style={{fontFamily:"var(--disp)",fontSize:28,color:"#f4f1e8"}}>Workout Choices</div><div style={{fontSize:12,fontWeight:300,color:"#ccc8b8",marginTop:3}}>依類型與強度選擇，或新增自訂課表</div></div>
      <div style={{padding:"0 16px 8px"}}><button onClick={()=>setShowAdd(true)} style={{width:"100%",padding:12,border:"1px dashed #d8ff3b",borderRadius:8,background:"rgba(216,255,59,.05)",color:"#d8ff3b",fontFamily:"var(--mono)",fontSize:11,cursor:"pointer"}}>+ 新增課表 Add Custom Workout</button></div>
      <div style={{padding:"0 16px 6px",display:"flex",gap:5,overflowX:"auto",WebkitOverflowScrolling:"touch"}}>{cats.map(c=><button key={c} className={"chip"+(catF===c?" on":"")} onClick={()=>setCatF(c)}>{c}</button>)}</div>
      <div style={{padding:"0 16px 10px",display:"flex",gap:5,flexWrap:"wrap"}}>
        <button className={"chip"+(!intF?" on":"")} onClick={()=>setIntF(null)}>全部強度</button>
        {intLevels.map(({l,r,c})=><button key={l} className={"chip"+(intF&&intF[0]===r[0]?" on":"")} style={intF&&intF[0]===r[0]?{borderColor:c,background:c+"22",color:c}:{}} onClick={()=>setIntF(r)}><span style={{width:5,height:5,borderRadius:3,background:c,display:"inline-block"}}/>{l}</button>)}
      </div>
      <div style={{padding:"0 16px 8px",fontFamily:"var(--mono)",fontSize:10,color:"#6e6e66"}}>{filtered.length} 個課表</div>
      <div className="wgrid">
        {filtered.map(w=>(
          <div key={w.id} className="wcard" onClick={()=>setSel(w)}>
            <div className="img">
              <img src={iUrl(getTag(w.tags||["綜合"]))} onError={e=>e.target.style.display="none"}/>
              <div className="nm"><b>{w.name}</b><small>{w.nameEn}</small></div>
              <div className="int" style={{color:intColor(w.intensity)}}>{w.intensity}/10</div>
            </div>
            <div className="info"><div className="row"><span>{w.cat}</span><span>{w.time}m</span></div><IntBar level={w.intensity}/></div>
          </div>
        ))}
      </div>
      {filtered.length===0&&<div style={{textAlign:"center",padding:40,color:"#6e6e66"}}>🔍 沒有符合的課表</div>}
    </div>
  );
}

/* ═══ TAB 3: TIMER ═══ */
function TabTimer(){
  return(
    <div className="page" style={{padding:"16px",paddingBottom:100}}>
      <MultiTimer defaultMode="fortime"/>
      <div style={{marginTop:20}}>
        <div style={{fontFamily:"var(--mono)",fontSize:10,letterSpacing:".25em",color:"#d8ff3b",marginBottom:12}}>◆ 計時模式說明 Timer Modes</div>
        {Object.entries(tDefs).map(([k,v])=>(
          <div key={k} className="card"><div style={{fontFamily:"var(--disp)",fontSize:18,color:"#f4f1e8",marginBottom:4}}>{v.name}</div><div style={{fontSize:13,fontWeight:300,color:"#ccc8b8",lineHeight:1.6}}>{v.desc}</div></div>
        ))}
      </div>
    </div>
  );
}

/* ═══ TAB 4: RECORDS ═══ */
function TabRec(){
  const [records,setRecords]=useState(()=>LS.get("records")||[]);
  const [det,setDet]=useState(null);
  const cvRef=useRef(null);

  const delRec=id=>{const nr=records.filter(r=>r.id!==id);setRecords(nr);LS.set("records",nr);setDet(null)};

  const genImg=rec=>{
    const c=cvRef.current;if(!c)return;const x=c.getContext("2d");c.width=1080;c.height=1920;
    x.fillStyle="#0a0a0a";x.fillRect(0,0,1080,1920);
    const g=x.createRadialGradient(200,200,0,200,200,600);g.addColorStop(0,"rgba(216,255,59,.08)");g.addColorStop(1,"transparent");x.fillStyle=g;x.fillRect(0,0,1080,1920);
    x.fillStyle="#d8ff3b";x.fillRect(60,80,80,80);x.fillStyle="#0a0a0a";x.font="bold 52px sans-serif";x.fillText("鐵",74,142);
    x.fillStyle="#f4f1e8";x.font="48px sans-serif";x.fillText("鐵境 IRON BOX CROSSFIT",160,140);
    x.strokeStyle="#2a2a26";x.lineWidth=1;x.beginPath();x.moveTo(60,200);x.lineTo(1020,200);x.stroke();
    const d=new Date(rec.date);const ds=`${d.getFullYear()}.${String(d.getMonth()+1).padStart(2,"0")}.${String(d.getDate()).padStart(2,"0")}`;
    x.fillStyle="#6e6e66";x.font="28px monospace";x.fillText(ds,60,260);
    x.fillStyle="#d8ff3b";x.font="bold 72px sans-serif";x.fillText(rec.name||"自訂課表",60,370);
    x.fillStyle="#ccc8b8";x.font="32px monospace";x.fillText(rec.nameEn||"",60,420);
    [{l:"類型",v:rec.cat},{l:"強度",v:`${rec.intensity}/10`},{l:"預估時長",v:`${rec.time} min`}].forEach(({l,v},i)=>{
      const bx=60+i*320,by=480;x.fillStyle="#111";x.fillRect(bx,by,300,120);x.strokeStyle="#2a2a26";x.strokeRect(bx,by,300,120);
      x.fillStyle="#6e6e66";x.font="20px monospace";x.fillText(l,bx+16,by+35);x.fillStyle="#f4f1e8";x.font="bold 36px sans-serif";x.fillText(v,bx+16,by+90);
    });
    for(let i=0;i<10;i++){x.fillStyle=i<rec.intensity?(i>=8?"#d8ff3b":i>=6?"#f97316":"#ef4444"):"#2a2a26";x.fillRect(60+i*96,640,90,14)}
    x.fillStyle="#d8ff3b";x.font="24px monospace";x.fillText("◆ RX 課表內容",60,720);
    x.fillStyle="#f4f1e8";x.font="28px sans-serif";
    (rec.rx||"").split("\n").forEach((l,i)=>{if(i<12)x.fillText(l,60,770+i*38)});
    if(rec.customNotes){const ny=770+Math.min((rec.rx||"").split("\n").length,12)*38+40;x.fillStyle="#d8ff3b";x.font="24px monospace";x.fillText("◆ 自訂調整",60,ny);x.fillStyle="#ccc8b8";x.font="26px sans-serif";rec.customNotes.split("\n").forEach((l,i)=>{if(i<6)x.fillText(l,60,ny+40+i*34)})}
    const my=1500;x.fillStyle="#d8ff3b";x.font="24px monospace";x.fillText("◆ 動作 Movements",60,my);
    x.fillStyle="#ccc8b8";x.font="24px sans-serif";(rec.movements||[]).forEach((m,i)=>{if(i<8)x.fillText(m,60,my+38+i*32)});
    x.strokeStyle="#2a2a26";x.beginPath();x.moveTo(60,1820);x.lineTo(1020,1820);x.stroke();
    x.fillStyle="#6e6e66";x.font="22px monospace";x.fillText("FORGE YOUR LIMITS · 鐵境 IRON BOX",60,1870);
    x.fillStyle="#d8ff3b";x.font="bold 22px monospace";x.fillText("#IRONBOX #CrossFit #WOD",600,1870);
    const link=document.createElement("a");link.download=`workout_${ds}.png`;link.href=c.toDataURL("image/png");link.click();
  };

  if(det){
    const r=det;const d=new Date(r.date);
    return(
      <div className="page" style={{padding:"16px",paddingBottom:100}}>
        <canvas ref={cvRef} style={{display:"none"}}/>
        <button onClick={()=>setDet(null)} style={{background:"none",border:"none",color:"#d8ff3b",fontFamily:"var(--mono)",fontSize:11,cursor:"pointer",marginBottom:14}}>← 返回 Back</button>
        <div style={{fontFamily:"var(--disp)",fontSize:36,color:"#f4f1e8",marginBottom:4}}>{r.name}</div>
        <div style={{fontFamily:"var(--mono)",fontSize:11,color:"#6e6e66",marginBottom:16}}>{d.toLocaleDateString("zh-TW")} · {r.nameEn}</div>
        <div style={{display:"grid",gridTemplateColumns:"1fr 1fr 1fr",gap:6,marginBottom:12}}>
          {[{l:"類型",v:r.cat},{l:"強度",v:`${r.intensity}/10`},{l:"時長",v:`${r.time}m`}].map(({l,v},i)=>(<div key={i} style={{background:"#111",border:"1px solid #2a2a26",borderRadius:8,padding:10,textAlign:"center"}}><div style={{fontFamily:"var(--mono)",fontSize:8,color:"#6e6e66",marginBottom:3}}>{l}</div><div style={{fontFamily:"var(--disp)",fontSize:20,color:"#f4f1e8"}}>{v}</div></div>))}
        </div>
        <div className="card" style={{whiteSpace:"pre-line",fontSize:13,lineHeight:1.7}}>{r.rx}</div>
        {r.customNotes&&<div style={{background:"#111",border:"1px solid rgba(216,255,59,.2)",borderRadius:8,padding:12,marginBottom:10}}><div style={{fontFamily:"var(--mono)",fontSize:9,color:"#d8ff3b",marginBottom:4}}>✏️ 自訂調整</div><div style={{whiteSpace:"pre-line",fontSize:13,color:"#ccc8b8"}}>{r.customNotes}</div></div>}
        <div style={{display:"flex",flexWrap:"wrap",gap:4,marginBottom:16}}>{(r.movements||[]).map((m,i)=><span key={i} className="mv-chip">{m}</span>)}</div>
        <button className="btn-main" onClick={()=>genImg(r)} style={{marginBottom:8}}>📸 產生分享圖片 Generate & Download</button>
        <button className="btn-main danger" onClick={()=>delRec(r.id)}>刪除紀錄 Delete</button>
      </div>
    );
  }

  return(
    <div className="page" style={{padding:"16px",paddingBottom:100}}>
      <canvas ref={cvRef} style={{display:"none"}}/>
      {records.length===0?(
        <div style={{textAlign:"center",padding:"50px 0",color:"#6e6e66"}}>
          <div style={{fontSize:48,marginBottom:12}}>📋</div>
          <div style={{fontFamily:"var(--disp)",fontSize:24,color:"#f4f1e8",marginBottom:6}}>尚無訓練紀錄</div>
          <div style={{fontSize:13,fontWeight:300,lineHeight:1.6}}>在 Workout Choices 完成訓練後<br/>點擊「訓練完成」即可記錄</div>
        </div>
      ):(
        <>
        <div style={{fontFamily:"var(--mono)",fontSize:10,color:"#6e6e66",marginBottom:10}}>共 {records.length} 筆紀錄</div>
        {records.map(r=>{const d=new Date(r.date);return(
          <div key={r.id} className="rec-item" onClick={()=>setDet(r)}>
            <div className="dot" style={{background:`linear-gradient(135deg,${intColor(r.intensity)}33,#1a1a1a)`,color:intColor(r.intensity)}}>{r.intensity}</div>
            <div className="body"><b>{r.name}</b><small>{d.toLocaleDateString("zh-TW")} · {r.cat} · {r.time}min</small></div>
            <span style={{fontFamily:"var(--mono)",fontSize:10,color:"#6e6e66"}}>→</span>
          </div>
        )})}
        </>
      )}
    </div>
  );
}

/* ═══ APP ═══ */
function App(){
  const [tab,setTab]=useState("wod");
  const now=new Date();const wd=["日","一","二","三","四","五","六"];
  const ds=`${now.getFullYear()}.${String(now.getMonth()+1).padStart(2,"0")}.${String(now.getDate()).padStart(2,"0")} 星期${wd[now.getDay()]}`;

  const tabs=[{k:"wod",i:"⚡",l:"推薦課表",s:"WOD"},{k:"lib",i:"📚",l:"Workout",s:"Choices"},{k:"timer",i:"⏱",l:"計時器",s:"Timer"},{k:"rec",i:"📋",l:"訓練紀錄",s:"Record"}];
  const titles={wod:["今日推薦課表 WOD","Work Out of the Day · 每日課表同步 CrossFit.com"],lib:["Workout Choices 課表庫","依強度選擇或新增自訂課表"],timer:["訓練計時器 Timer","AMRAP · EMOM · FOR TIME"],rec:["訓練紀錄 My Workout Record","記錄每次訓練 · 產生分享圖片"]};

  return(
    <>
      <header className="hdr">
        <div className="brand"><div className="brand-m">鐵</div><div className="brand-n"><b>鐵境</b><small>IRON BOX CROSSFIT</small></div></div>
        <div className="hdr-date">{ds}</div>
      </header>
      <div className="ptitle"><h2>{titles[tab][0]}</h2><small>{titles[tab][1]}</small></div>
      <main key={tab}>
        {tab==="wod"&&<TabWod/>}
        {tab==="lib"&&<TabLib/>}
        {tab==="timer"&&<TabTimer/>}
        {tab==="rec"&&<TabRec/>}
      </main>
      <nav className="bnav">
        {tabs.map(({k,i,l,s})=>(
          <button key={k} className={tab===k?"on":""} onClick={()=>setTab(k)}>
            <span className="ico">{i}</span>
            <span className="lb">{l}</span>
            <span className="lb" style={{opacity:.7}}>{s}</span>
          </button>
        ))}
      </nav>
    </>
  );
}

ReactDOM.createRoot(document.getElementById("app")).render(<App/>);
</script>
</body>
</html>
