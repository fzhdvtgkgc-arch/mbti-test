<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#07080f">
<title>你是谁 · 30 题人格测试</title>
<link rel="stylesheet" href="https://miaoda.feishu.cn/fonts/css2?family=Noto+Sans+SC:wght@300;400;500;700&display=swap">
<style>
/* ==========================================================
   1. 变量
   ========================================================== */
:root{
  --ink:#f4f5ff;
  --muted:rgba(244,245,255,.55);
  --line:rgba(255,255,255,.11);
  --card:rgba(255,255,255,.05);
  --v:#7c5cff;
  --c:#22d3ee;
  --p:#ff5c8a;
  --ease:cubic-bezier(.22,.9,.24,1);
  --pad-y:clamp(24px,6vh,64px);
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{margin:0;min-height:100%;overscroll-behavior-y:none;}
body{
  background:#07080f;color:var(--ink);
  font-family:"Noto Sans SC",-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
  line-height:1.6;-webkit-font-smoothing:antialiased;
  min-height:100vh;
  padding:var(--pad-y) clamp(16px,4.5vw,40px);
  padding-bottom:calc(var(--pad-y) + env(safe-area-inset-bottom));
  overflow-x:hidden;
}

/* ==========================================================
   2. 极光背景
   ========================================================== */
.aurora{position:fixed;inset:0;z-index:-1;overflow:hidden;pointer-events:none;
  background:radial-gradient(120% 100% at 50% 0%,#131a33 0%,#07080f 62%)}
.aurora .blob{position:absolute;border-radius:50%;filter:blur(72px);
  mix-blend-mode:screen;opacity:.5;will-change:transform;
  animation:breathe 20s ease-in-out infinite}
.b1{width:62vmax;height:62vmax;left:-24vmax;top:-28vmax;
  background:radial-gradient(circle,#6d4bff 0%,rgba(109,75,255,0) 68%);animation-duration:23s}
.b2{width:56vmax;height:56vmax;right:-22vmax;top:-14vmax;
  background:radial-gradient(circle,#1fb6d6 0%,rgba(31,182,214,0) 66%);animation-duration:29s;animation-delay:-6s}
.b3{width:58vmax;height:58vmax;left:-14vmax;bottom:-28vmax;
  background:radial-gradient(circle,#ff4f88 0%,rgba(255,79,136,0) 66%);animation-duration:26s;animation-delay:-12s}
.b4{width:44vmax;height:44vmax;right:-12vmax;bottom:-18vmax;
  background:radial-gradient(circle,#4a3aff 0%,rgba(74,58,255,0) 66%);animation-duration:33s;animation-delay:-4s}
@keyframes breathe{
  0%{transform:translate3d(0,0,0) scale(1)}
  50%{transform:translate3d(3vmax,-2.5vmax,0) scale(1.14)}
  100%{transform:translate3d(0,0,0) scale(1)}
}

/* ==========================================================
   3. 屏幕
   ========================================================== */
.wrap{width:100%;max-width:660px;margin:0 auto;position:relative}
.screen{display:none}
.screen.on{display:block;animation:screenIn .6s var(--ease) both}
@keyframes screenIn{from{opacity:0;transform:translateY(16px) scale(.995)}to{opacity:1;transform:none}}

.eyebrow{font-size:11px;letter-spacing:.22em;color:var(--muted);text-transform:uppercase;margin:0 0 18px;font-weight:500}

/* ==========================================================
   4. 首页
   ========================================================== */
.intro{padding-top:clamp(20px,10vh,110px)}
.intro h1{font-size:clamp(42px,12vw,72px);line-height:1.02;margin:0 0 22px;font-weight:700;letter-spacing:-.02em}
.grad{background:linear-gradient(120deg,#fff 0%,#b8a6ff 42%,#63e8ff 100%);
  -webkit-background-clip:text;background-clip:text;color:transparent}
.lead{color:var(--muted);font-size:clamp(14px,3.8vw,16px);margin:0 0 36px;line-height:1.85}

.cta{appearance:none;border:0;cursor:pointer;display:block;width:100%;
  padding:18px 24px;border-radius:999px;font-family:inherit;font-size:16px;font-weight:500;
  color:#0a0a12;background:linear-gradient(115deg,#ffffff,#cfc3ff 45%,#8ff2ff);
  box-shadow:0 14px 40px -12px rgba(140,120,255,.75);
  transition:transform .25s var(--ease),box-shadow .25s var(--ease)}
.cta:hover{transform:translateY(-2px);box-shadow:0 20px 48px -14px rgba(140,120,255,.9)}
.cta:active{transform:scale(.98)}
.cta.small{padding:15px 20px;font-size:15px}
.hint{color:rgba(244,245,255,.34);font-size:12px;text-align:center;margin:16px 0 0}

.ghost{appearance:none;cursor:pointer;font-family:inherit;display:block;width:100%;
  padding:15px 20px;border-radius:999px;font-size:15px;color:var(--ink);
  background:transparent;border:1px solid var(--line);
  transition:background .25s,border-color .25s,transform .25s var(--ease)}
.ghost:hover{background:rgba(255,255,255,.06);border-color:rgba(255,255,255,.24)}
.ghost:active{transform:scale(.985)}

/* ==========================================================
   5. 答题页
   ========================================================== */
#s-quiz.on{display:flex;flex-direction:column;
  min-height:calc(100vh - var(--pad-y) * 2);min-height:calc(100dvh - var(--pad-y) * 2)}

.top{margin-bottom:clamp(18px,3.5vw,28px)}
.bar{height:3px;border-radius:99px;background:rgba(255,255,255,.09);overflow:hidden}
.bar>i{display:block;height:100%;width:3.33%;border-radius:99px;
  background:linear-gradient(90deg,var(--v),var(--c));
  box-shadow:0 0 14px rgba(124,92,255,.85);
  transition:width .6s var(--ease)}

/* 计数 + 百分比 */
.meta{display:flex;align-items:baseline;justify-content:space-between;
  margin-top:12px;font-size:12px;letter-spacing:.04em;color:rgba(244,245,255,.42);
  font-variant-numeric:tabular-nums}
/* 情绪文案 */
#cheer{margin:6px 0 0;font-size:12.5px;color:rgba(244,245,255,.72);
  letter-spacing:.01em;transition:opacity .35s}

.q-body{flex:1;display:flex;flex-direction:column;justify-content:center;
  padding-bottom:3vh;transition:opacity .22s ease,transform .22s ease}
.q-body.out{opacity:0;transform:translateY(-12px)}
.q-body.out-back{opacity:0;transform:translateY(12px)}
@keyframes qIn{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}
@keyframes qInBack{from{opacity:0;transform:translateY(-16px)}to{opacity:1;transform:none}}

.q-index{margin:0 0 10px;font-size:12px;letter-spacing:.18em;color:rgba(124,92,255,.9);font-weight:500}
.q-text{margin:0 0 clamp(18px,4vw,26px);font-size:clamp(20px,5vw,28px);
  line-height:1.48;font-weight:500;letter-spacing:.005em;text-wrap:pretty}

/* 选项：点击后放大 + 变色 */
.opts{display:grid;gap:10px}
.opt{appearance:none;width:100%;text-align:left;cursor:pointer;
  display:flex;align-items:flex-start;gap:13px;
  padding:14px 16px;border-radius:18px;
  font-family:inherit;font-size:clamp(14.5px,3.8vw,16.5px);line-height:1.58;color:var(--ink);
  background:var(--card);border:1px solid var(--line);
  -webkit-user-select:none;user-select:none;touch-action:manipulation;
  backdrop-filter:blur(14px);-webkit-backdrop-filter:blur(14px);
  transition:transform .3s var(--ease),background .3s,border-color .3s,box-shadow .3s,opacity .3s}
.opt:hover{transform:translateY(-2px);border-color:rgba(255,255,255,.24);background:rgba(255,255,255,.08)}
.opt .key{flex:none;width:24px;height:24px;margin-top:2px;border-radius:50%;
  display:flex;align-items:center;justify-content:center;
  font-size:12px;font-weight:700;color:rgba(244,245,255,.6);
  border:1px solid rgba(255,255,255,.22);transition:all .3s}
.opt .txt{display:block}
.opt.picked{transform:scale(1.035);border-color:rgba(150,120,255,.95);
  background:linear-gradient(120deg,rgba(124,92,255,.28),rgba(34,211,238,.16));
  box-shadow:0 16px 50px -14px rgba(124,92,255,.85),0 0 0 1px rgba(150,120,255,.4) inset}
.opt.picked .key{color:#fff;border-color:transparent;background:linear-gradient(120deg,var(--v),var(--c))}
.opt.dim{opacity:.3;transform:none}

/* 上一题 / 下一题 */
.nav{display:flex;align-items:center;justify-content:space-between;
  margin-top:clamp(18px,3.5vw,26px);min-height:28px}
.link{appearance:none;border:0;background:none;cursor:pointer;font-family:inherit;
  font-size:13px;color:rgba(244,245,255,.45);padding:6px 2px;letter-spacing:.02em;
  transition:color .25s,opacity .25s}
.link:hover{color:rgba(244,245,255,.85)}
.link[hidden]{display:none}
.link:disabled{opacity:.22;cursor:default}

/* ==========================================================
   6. 测算中
   ========================================================== */
#s-loading.on{display:flex;align-items:center;justify-content:center;
  min-height:calc(100vh - var(--pad-y) * 2);min-height:calc(100dvh - var(--pad-y) * 2)}
.loading{text-align:center}
.ring{width:64px;height:64px;margin:0 auto 30px;border-radius:50%;
  background:conic-gradient(from 0deg,rgba(124,92,255,0),var(--v),var(--c),rgba(34,211,238,0));
  -webkit-mask:radial-gradient(circle,transparent 55%,#000 57%);
  mask:radial-gradient(circle,transparent 55%,#000 57%);
  animation:spin 1s linear infinite}
@keyframes spin{to{transform:rotate(360deg)}}
#loadtxt{font-size:clamp(15px,4vw,17px);margin:0 0 8px}
.tiny{font-size:12px;color:rgba(244,245,255,.32);margin:0;letter-spacing:.08em}

/* ==========================================================
   7. 结果页
   ========================================================== */
.res{animation:rise .85s var(--ease) both}
@keyframes rise{from{opacity:0;transform:translateY(48px)}to{opacity:1;transform:none}}
.type{font-size:clamp(54px,16vw,92px);font-weight:700;line-height:1.06;
  letter-spacing:.04em;margin:0 0 14px;color:#fff}
.type span{display:inline-block;-webkit-background-clip:text;background-clip:text;
  color:transparent;animation:pop .6s cubic-bezier(.2,.9,.28,1.5) both}
@keyframes pop{0%{opacity:0;transform:translateY(26px) scale(.86)}100%{opacity:1;transform:none}}
.title{font-size:clamp(20px,5.4vw,26px);font-weight:500;margin:0 0 8px}
.tagline{margin:0 0 clamp(24px,5vw,32px);color:rgba(244,245,255,.6);
  font-size:clamp(14px,3.9vw,16px);line-height:1.7}
.dims{display:grid;gap:15px;margin-bottom:clamp(28px,5.5vw,38px)}
.dim-top{display:flex;justify-content:space-between;font-size:12px;
  color:rgba(244,245,255,.5);margin-bottom:7px}
.dim-bar{height:3px;border-radius:99px;background:rgba(255,255,255,.09);overflow:hidden}
.dim-bar>i{display:block;height:100%;width:0;border-radius:99px;
  background:linear-gradient(90deg,var(--v),var(--c));transition:width 1s var(--ease)}
.block{margin-bottom:clamp(22px,4.5vw,30px)}
.block h3{margin:0 0 10px;font-size:11px;font-weight:500;letter-spacing:.2em;
  color:rgba(124,92,255,.95)}
.block p{margin:0;font-size:clamp(14.5px,3.9vw,16px);line-height:1.85;color:rgba(244,245,255,.8)}
.block ul{margin:0;padding:0;list-style:none;display:grid;gap:9px}
.block li{position:relative;padding-left:18px;font-size:clamp(14.5px,3.9vw,16px);
  line-height:1.7;color:rgba(244,245,255,.8)}
.block li::before{content:"";position:absolute;left:2px;top:.72em;width:5px;height:5px;
  border-radius:50%;background:linear-gradient(120deg,var(--v),var(--c))}
.chips{display:flex;flex-wrap:wrap;gap:8px}
.chips span{font-size:13px;padding:7px 13px;border-radius:99px;border:1px solid var(--line);
  color:rgba(244,245,255,.8);background:rgba(255,255,255,.035)}
.actions{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-top:clamp(28px,5.5vw,38px)}

/* ==========================================================
   8. 分享弹层
   ========================================================== */
.modal{position:fixed;inset:0;z-index:50;display:flex;align-items:center;justify-content:center;
  padding:20px;background:rgba(4,5,10,.82);
  backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);
  opacity:0;pointer-events:none;transition:opacity .3s ease}
.modal.on{opacity:1;pointer-events:auto}
.modal-inner{width:100%;max-width:400px;text-align:center}
.modal-inner #shot img{display:block;width:100%;max-height:66vh;object-fit:contain;
  border-radius:20px;box-shadow:0 30px 80px -20px rgba(0,0,0,.9)}
.modal .ghost{margin-top:6px}

@media (max-width:420px){
  .actions{grid-template-columns:1fr}
  .opt{padding:13px 15px;border-radius:16px}
}
@media (prefers-reduced-motion:reduce){
  *{animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}
}
</style>
</head>
<body>

<div class="aurora" aria-hidden="true">
  <span class="blob b1"></span><span class="blob b2"></span>
  <span class="blob b3"></span><span class="blob b4"></span>
</div>

<main class="wrap">

  <!-- ================= 首页 ================= -->
  <section class="screen" id="s-intro">
    <div class="intro">
      <p class="eyebrow">MBTI · 30 题 · 约 3 分钟</p>
      <h1>你到底<br><span class="grad">是谁</span>？</h1>
      <p class="lead">30 个生活场景，每题四个选项，没有对错。<br>凭第一反应选，比想清楚更准。</p>
      <button class="cta" id="btn-start" type="button"><span>开始测试</span></button>
      <p class="hint">进度实时保存 · 随时可以退出再回来</p>
    </div>
  </section>

  <!-- ================= 答题 ================= -->
  <section class="screen" id="s-quiz">
    <header class="top">
      <div class="bar"><i id="bar"></i></div>
      <div class="meta">
        <span id="counter">1 / 30</span>
        <span id="pct">3%</span>
      </div>
      <p id="cheer">探索自我之旅，凭第一直觉选哦~</p>
    </header>

    <div class="q-body" id="qbody">
      <p class="q-index" id="qno">Q1</p>
      <h2 class="q-text" id="qtext"></h2>
      <div class="opts" id="opts"></div>
      <div class="nav">
        <button class="link" id="btn-prev" type="button">‹ 上一题</button>
        <button class="link" id="btn-next" type="button" hidden>下一题 ›</button>
      </div>
    </div>
  </section>

  <!-- ================= 测算中 ================= -->
  <section class="screen" id="s-loading">
    <div class="loading">
      <div class="ring" aria-hidden="true"></div>
      <p id="loadtxt">正在比对 16 种人格模型…</p>
      <p class="tiny">马上就好</p>
    </div>
  </section>

  <!-- ================= 结果 ================= -->
  <section class="screen" id="s-result">
    <div class="res">
      <p class="eyebrow">你的隐藏人格</p>
      <div class="type" id="rtype"></div>
      <h2 class="title" id="rtitle"></h2>
      <p class="tagline" id="rtag"></p>
      <div class="dims" id="rdims"></div>
      <div class="block"><h3>性格特征</h3><p id="rdesc"></p></div>
      <div class="block"><h3>核心优势</h3><ul id="rpros"></ul></div>
      <div class="block"><h3>潜在盲点</h3><ul id="rcons"></ul></div>
      <div class="block"><h3>适合的方向</h3><div class="chips" id="rjobs"></div></div>
      <div class="actions">
        <button class="ghost" id="btn-retry" type="button"><span>重新测试</span></button>
        <button class="cta small" id="btn-share" type="button"><span>分享结果</span></button>
      </div>
      <p class="hint">MBTI 是理解自己的一个角度，不是判决书</p>
    </div>
  </section>

</main>

<!-- 分享卡片 -->
<div class="modal" id="modal" role="dialog" aria-modal="true">
  <div class="modal-inner">
    <div id="shot"></div>
    <p class="hint">长按图片保存，或直接截图分享</p>
    <button class="ghost" id="btn-close" type="button"><span>关闭</span></button>
  </div>
</div>

<script>
/* ============================================================
   一、题库：30 题，四个选项
   ============================================================ */
const QUESTIONS = [
  {d:"EI", q:"周五下班，朋友突然问你「今晚有空吗」——", o:["立刻答应，还顺手张罗下一场","问清有谁、去哪儿，多半会去","先问清楚，然后找个理由推掉","直接说今天想一个人待着"]},
  {d:"EI", q:"公司团建散场，回家的路上你——", o:["在群里接着聊，还约了续摊","和同路的人聊几句，挺开心","戴上耳机，不太想说话","只想快点到家，谁也别来消息"]},
  {d:"EI", q:"碰到一个很棘手的问题，你的第一个动作是——", o:["立刻找人聊，边聊边理思路","先问问有经验的人怎么看","自己先想一遍，再决定要不要问","关起门来自己想，谁也别来打扰"]},
  {d:"EI", q:"第一次参加全是陌生人的聚会，半小时后你——", o:["已经认识三四个人，还加了微信","找一两个人，聊得挺开","待在人少的角落，先观察","已经在盘算什么时候能走"]},
  {d:"EI", q:"整整一天没和人说话，你会——", o:["憋得难受，必须找人聊两句","有点闷，会主动约个饭","还行，晚上跟家人说几句就够","非常舒服，希望明天也这样"]},
  {d:"EI", q:"开会讨论时，你更常——", o:["第一时间把想法抛出来，边说边改","想到什么讲什么，先贡献几个点","想清楚了再讲，一般讲得准","全程听，被点名才开口"]},
  {d:"EI", q:"陌生号码来电，你通常——", o:["马上接，先聊了再说","接起来，问清是谁","犹豫一下，让它响完","不接，事后想办法确认"]},
  {d:"EI", q:"你更喜欢的工作方式——", o:["开放工位，随时能拉人讨论","半开放，需要时找得到人","有独立空间，偶尔讨论","完全独立，最好别来打断"]},

  {d:"SN", q:"看完一部电影，你更容易记住——", o:["每个具体的画面和台词","有几个细节印象特别深","它到底想表达什么","看完冒出来的一堆联想和隐喻"]},
  {d:"SN", q:"出门旅行前，你的准备是——", o:["每天行程、交通、餐厅都排好","大致列个清单，重点先订好","定个大方向，具体到了再看","订张票就走，越随机越好"]},
  {d:"SN", q:"别人描述一个新项目，你先关心——", o:["具体怎么做，第一步谁做什么","需要多少资源和时间","它能带来什么变化","它最终能长成什么样、还有哪些玩法"]},
  {d:"SN", q:"做判断时，你更相信——", o:["自己亲自验证过的经验","大家公认的常识","自己的直觉，说不清但很准","突然冒出来的灵感"]},
  {d:"SN", q:"房间里的东西，通常是——", o:["每样都有固定位置，用完归位","大致分区，常用的放顺手处","随手放，能找着就行","乱中有序，别人看不懂但我一摸就准"]},
  {d:"SN", q:"聊天时，别人更常这样评价你——", o:["讲得具体，细节特别清楚","说话实在，不绕","脑洞挺大，想法跳","聊着聊着就跑到很远的地方去了"]},
  {d:"SN", q:"学一个新软件，你会——", o:["从帮助文档第一页开始","先看教程，跟着做一遍","直接上手试，卡住再查","先乱点一通，看它到底能干什么"]},
  {d:"SN", q:"看到一份写得非常具体的方案，你的第一反应——", o:["很好，照着就能落地","细节到位，可以推进","有点被框住，能不能再打开点","为什么不换个思路"]},

  {d:"TF", q:"朋友哭着说刚被领导骂了，你更可能先——", o:["先抱住他，让他把情绪发完","站在他这边，跟着一起气","帮他捋一捋，问题出在哪","直接给方案，不然下次还会被骂"]},
  {d:"TF", q:"团队里有人拖了进度，你更在意——", o:["他最近是不是很难，先问一句","先了解情况，再决定怎么办","这会不会影响整体交付","该换人就换人，该定规矩就定规矩"]},
  {d:"TF", q:"做一个重要决定时，你更容易被什么说服——", o:["这件事让我心里过得去","大家是不是都能接受","逻辑上说得通","数据算下来最优"]},
  {d:"TF", q:"别人给你提意见，你——", o:["先感到有点难受，再慢慢消化","先在意他说话的语气","先判断这条意见对不对","只关心有没有依据，语气无所谓"]},
  {d:"TF", q:"你更怕被人说——", o:["冷漠、不近人情","不好相处、太拧","没原则、和稀泥","软弱、不敢做决定"]},
  {d:"TF", q:"电影里主角做了个「正确但伤人」的选择，你——", o:["心里过不去，一定还有别的办法","能理解，但会替被伤的人难受","认同，代价是必须付的","就该这么干，犹豫才误事"]},
  {d:"TF", q:"同事穿了件明显不适合他的衣服来上班，你——", o:["先夸他今天很精神","不提，别让人尴尬","他问就说，不问就算了","直接告诉他这样穿不合适"]},

  {d:"JP", q:"出门旅行，你的行李通常是——", o:["提前两天收好，还列了清单","前一晚收拾，重要东西清点一遍","出发当天早上塞，缺了再买","临出门抓几件，到了再说"]},
  {d:"JP", q:"你的待办事项——", o:["写下来，标好优先级和时间","记在备忘录，做完打勾","大概记在脑子里，做完自然知道","从不列，事情自己会找上门"]},
  {d:"JP", q:"周末如果完全没安排，你会——", o:["有点焦虑，必须提前排满","会想约点什么，但也不勉强","太好了，终于可以随便过","最好一点计划都没有"]},
  {d:"JP", q:"任务的截止日期是周五，你通常——", o:["上周就开始做，周三前就交","周三做完，留一天缓冲","周四开始冲刺","周四晚上才真正进入状态"]},
  {d:"JP", q:"计划突然被打乱，你——", o:["心里一紧，马上重新排一遍","有点烦，但会尽快调整","无所谓，反正都能应付","反而有点兴奋，随机才有意思"]},
  {d:"JP", q:"你更喜欢哪一种状态——", o:["一切都有明确结论和收尾","大方向定了，细节留点空间","保留几种可能，别太早定死","最好一直开放，随时能改"]},
  {d:"JP", q:"别人吐槽你，更常是这两个里的哪一个——", o:["太较真，什么都按计划来","规矩太多，太爱安排","太随意，说变就变","根本没计划，走哪算哪"]}
];

const DIMS = {EI:["E","I"], SN:["S","N"], TF:["T","F"], JP:["J","P"]};
const WEIGHTS = [3,1,1,3];
const DIM_NAME = {EI:["外向","内向"], SN:["实感","直觉"], TF:["思考","情感"], JP:["判断","知觉"]};

/* ============================================================
   二、16 型人格完整数据
   ============================================================ */
const TYPES = {
  INTJ:{title:"建筑师", tag:"先想清楚终局，再决定第一步。", desc:"你习惯把世界看成一盘可以推演的长局：先定目标，再倒推路径。表面冷静甚至有点疏离，内里却有一套强烈而私人的标准——你不太在乎别人怎么评价，更在乎自己这套逻辑是否自洽。", pros:["长期规划能力，能看见三年后的事","独立判断，不靠共识做决定","把复杂问题拆成清晰结构"], cons:["容易低估「人的情绪」在事情里的重量","对低效和不专业的容忍度极低，容易显得刻薄","想得太远，反而迟迟不肯动手"], jobs:["战略规划","产品架构","研究分析","投资","独立创业"]},
  INTP:{title:"逻辑学家", tag:"这个问题有意思，先别打断我。", desc:"你对「为什么」的兴趣远大于「怎么办」。脑子里常年开着十几个并行窗口，擅长在看似无关的东西之间找到那条线。你不追求说服别人，只想把事想通。", pros:["抽象建模与逻辑推演","怀疑前提，能发现别人默认的错误","学新领域极快"], cons:["想得多做得少，收尾能力弱","表达跳跃，别人常跟不上你的思路","对流程和截止日期天然抵触"], jobs:["算法研发","数据科学","系统设计","写作","技术顾问"]},
  ENTJ:{title:"指挥官", tag:"目标在那儿，剩下只是路径问题。", desc:"你天然把「把事情推进」当成默认动作。看得见瓶颈，也敢当场拍板；不介意承担压力，甚至享受把一盘散沙拧成一股绳的过程。", pros:["决断力与推进力","资源整合、组织协调","混乱中快速定义优先级"], cons:["强度太高，容易压过别人的声音","把效率当成唯一标准，忽略人的感受","不擅长停下来复盘"], jobs:["团队管理","创业","商务拓展","投资","运营负责人"]},
  ENTP:{title:"辩论家", tag:"等等，如果反过来想呢？", desc:"你对既有答案有种本能的不信任，喜欢把话题翻个面看看。点子多、反应快，能在讨论中把别人的框架拆开重组。新鲜感是你的燃料。", pros:["快速生成多种可能","辩论与说服","在变化中找到机会"], cons:["开局兴奋、收尾乏力","为了辩而辩，容易伤人","讨厌重复琐碎，细节常掉链子"], jobs:["创意策划","增长运营","产品经理","咨询","内容创作"]},
  INFJ:{title:"提倡者", tag:"我看得出你在硬撑。", desc:"你对人的情绪有近乎雷达般的敏感，常在别人开口前就知道他怎么了。外表温和，内里却有一套很强的价值判断——不轻易表态，但一旦认定，很难被撼动。", pros:["洞察他人动机","把抽象理念讲成别人听得懂的话","愿意为长期的东西坚持"], cons:["过度承担别人的情绪，容易耗尽自己","理想标准太高，现实里常失望","不擅长开口要东西"], jobs:["心理咨询","教育","内容写作","公益","用户研究"]},
  INFP:{title:"调停者", tag:"我只想做一件真正属于我的事。", desc:"你的内在世界比外在生活丰富得多。在意「这件事对不对、真不真」，远胜过「划不划算」。看起来随和，其实底线很清楚，只是不爱争。", pros:["强烈的价值感与真诚","共情，以及文字与审美表达","对细微情绪的捕捉"], cons:["想得多、行动慢，容易卡在「还不够好」","回避冲突，问题拖到最后","对现实规则不耐受"], jobs:["写作编辑","设计","心理咨询","公益","独立创作"]},
  ENFJ:{title:"主人公", tag:"你先别放弃，我陪你走完。", desc:"你天生会看人，也愿意为人花力气。团队里那个把大家情绪接住、把方向讲清楚的人，往往是你。你从「别人变好了」里获得真实的满足。", pros:["激励与凝聚人心","表达有感染力","对人的潜力有准确直觉"], cons:["太在意别人怎么看，容易牺牲自己","过度介入他人的人生","被辜负时受伤很深"], jobs:["教育培训","组织发展","市场公关","团队管理","讲师主持"]},
  ENFP:{title:"竞选者", tag:"这事儿能有多好玩？", desc:"热情来得快，去得也快，但每一次都是真的。你对人和可能性都充满好奇，擅长把沉闷的场合点亮，也擅长在陌生领域里迅速找到入口。", pros:["感染力与创意","快速建立关系","在不确定里保持乐观"], cons:["三分钟热度，项目烂尾率高","情绪起伏大","讨厌被流程和规则框住"], jobs:["市场品牌","内容创作","活动策划","销售","早期创业"]},
  ISTJ:{title:"物流师", tag:"说了的事，就得做到。", desc:"你靠得住，这一点不需要证明。事情到你手里会被拆成清楚的步骤，按部就班地完成。你不喜欢惊喜，因为惊喜通常意味着有人没做好准备。", pros:["执行力与责任心","细节把控","稳定可靠，值得托付"], cons:["对变化和模糊地带适应慢","标准太硬，容易显得不近人情","不擅长表达情绪与需求"], jobs:["财务审计","法务合规","行政管理","运维","质量管理"]},
  ISFJ:{title:"守卫者", tag:"我记得你上次说过喜欢这个。", desc:"你的关心都落在具体的小事上——记得别人的口味、习惯、忌口。不张扬，但一旦你需要人，你总在。你用「把事情照顾好」来表达感情。", pros:["细致与体贴","高度的责任感","对他人的需求敏感"], cons:["不会拒绝，容易被消耗","习惯性把自己放在最后","变化来临时容易焦虑"], jobs:["医护","教育","行政后勤","客户服务","人力资源"]},
  ESTJ:{title:"总经理", tag:"别讨论了，先按这个执行。", desc:"你相信秩序能解决大部分问题。目标清楚、分工明确、按时交付——这套东西在你手里运转得最好。你对「含糊」有生理性的不适。", pros:["组织与落地能力","判断果断","能立起标准，并让人遵守"], cons:["过于刚性，听不进不同意见","把效率凌驾于人的感受之上","对「慢」和「绕路」缺乏耐心"], jobs:["运营管理","项目总控","销售管理","供应链","公共事务"]},
  ESFJ:{title:"执政官", tag:"大家都还好吗？", desc:"你在人群里像胶水，把关系维持得妥帖。记得每个人的生日，察觉气氛的微妙变化，并第一时间去补。你需要被需要，也需要被认可。", pros:["人际维护与协调","执行细致，说到做到","营造归属感"], cons:["太在意评价，容易委屈自己","对批评敏感","在冲突中倾向和稀泥"], jobs:["人力资源","客户成功","教育","社群运营","医护"]},
  ISTP:{title:"鉴赏家", tag:"别解释了，我先拆开看看。", desc:"你信手，不信嘴。遇到问题第一反应是动手试，而不是开会讨论。话不多，但关键时刻往往是最冷静、最有用的那个。", pros:["动手与排障能力","临场极度冷静","对工具和机制有直觉"], cons:["不爱沟通，别人不知道你在想什么","对长期承诺和规划兴趣低","情绪外露极少，容易被误解为冷漠"], jobs:["工程技术","硬件机械","应急救援","维修改装","极限运动"]},
  ISFP:{title:"探险家", tag:"好看、好听、好闻，这些很重要。", desc:"你用感官和审美理解世界。不喜欢被安排，也不喜欢说服别人，只想按自己的节奏过舒服的日子，顺手做出点好看的东西。", pros:["审美与手感","对当下的敏锐体验","温和，不强加于人"], cons:["回避冲突与承诺","长期规划偏弱","被批评时容易内耗"], jobs:["设计","摄影影像","手工艺","餐饮花艺","艺术治疗"]},
  ESTP:{title:"企业家", tag:"先干起来，路上再修。", desc:"你对「现在」的敏感度极高——现场的机会、气氛的变化、对方的底牌，你几乎一眼能读到。风险对你不构成阻力，反而像燃料。", pros:["临场应变与行动力","谈判与察言观色","压力下依然果断"], cons:["冲动，长期后果考虑不足","对规则和细节不耐烦","容易把关系当成资源"], jobs:["销售商务","创业","投资交易","体育演艺","危机处理"]},
  ESFP:{title:"表演者", tag:"人生这么短，当然要开心。", desc:"你活在现场。人群因为你在而热起来，尴尬因为你在而化开。你不擅长长期规划，但极擅长让此刻变得值得。", pros:["感染力与临场表现","对他人情绪的即时回应","把氛围变好的能力"], cons:["回避沉重话题和长期责任","容易被即时快乐带走","财务与计划管理偏弱"], jobs:["演艺主持","销售","活动执行","餐饮服务","内容直播"]}
};

const KEY = "mbti_state_v3";
const state = { index: 0, answers: [] };
let locked = false;

const $ = (s) => document.querySelector(s);
const SCREENS = {intro:$("#s-intro"), quiz:$("#s-quiz"), loading:$("#s-loading"), result:$("#s-result")};
const qbody = $("#qbody");
let RESULT = null;

function show(name){
  Object.keys(SCREENS).forEach((k) => SCREENS[k].classList.toggle("on", k === name));
  window.scrollTo({top:0, behavior:"instant"});
}

function save(){
  try{ localStorage.setItem(KEY, JSON.stringify({index: state.index, answers: state.answers})); }catch(e){}
}

function load(){
  try{
    const raw = localStorage.getItem(KEY);
    if(!raw) return false;
    const obj = JSON.parse(raw);
    if(!obj || !Array.isArray(obj.answers)) return false;
    const clean = [];
    for(let i = 0; i < QUESTIONS.length; i++){
      const v = obj.answers[i];
      clean[i] = (v === 0 || v === 1 || v === 2 || v === 3) ? v : undefined;
    }
    state.answers = clean;
    let idx = Number(obj.index);
    if(!Number.isFinite(idx)) idx = 0;
    state.index = Math.max(0, Math.min(QUESTIONS.length - 1, Math.floor(idx)));
    return state.answers.some((v) => v !== undefined);
  }catch(e){ return false; }
}

function cheerText(n){
  if(n <= 5)  return "探索自我之旅，凭第一直觉选哦~";
  if(n <= 15) return "已经渐入佳境啦，继续加油！";
  if(n <= 25) return "马上就到了！坚持一下~";
  return "最后几题，正在为你生成专属人格…";
}

function renderQuestion(dir){
  const i = state.index;
  const q = QUESTIONS[i];
  const picked = state.answers[i];

  $("#qno").textContent = "Q" + (i + 1);
  $("#qtext").textContent = q.q;
  $("#counter").textContent = (i + 1) + " / " + QUESTIONS.length;
  $("#pct").textContent = Math.round(((i + 1) / QUESTIONS.length) * 100) + "%";
  $("#bar").style.width = (((i + 1) / QUESTIONS.length) * 100) + "%";
  $("#cheer").textContent = cheerText(i + 1);

  const box = $("#opts");
  box.innerHTML = "";
  q.o.forEach((text, idx) => {
    const btn = document.createElement("button");
    btn.type = "button"; btn.className = "opt";
    if(picked !== undefined){
      if(idx === picked) btn.classList.add("picked");
      else btn.classList.add("dim");
    }
    const k = document.createElement("span");
    k.className = "key"; k.textContent = "ABCD"[idx];
    const t = document.createElement("span");
    t.className = "txt"; t.textContent = text;
    btn.appendChild(k); btn.appendChild(t);
    btn.addEventListener("click", () => pick(btn, idx));
    box.appendChild(btn);
  });

  $("#btn-prev").hidden = (i === 0);
  $("#btn-next").hidden = (picked === undefined);

  qbody.classList.remove("out", "out-back");
  qbody.style.animation = "none";
  void qbody.offsetWidth;
  qbody.style.animation = (dir === "back" ? "qInBack" : "qIn") + " .42s cubic-bezier(.22,.9,.24,1) both";
}

function pick(btn, idx){
  if(locked) return;
  locked = true;

  document.querySelectorAll(".opt").forEach((o) => {
    if(o !== btn){ o.classList.add("dim"); o.classList.remove("picked"); }
  });
  btn.classList.remove("dim", "picked");
  void btn.offsetWidth;
  btn.classList.add("picked");

  state.answers[state.index] = idx; 
  save();

  // 优化：把 320ms 缩短为 220ms，手感更清脆
  setTimeout(() => {
    if(state.index >= QUESTIONS.length - 1){
      startLoading();
    }else{
      state.index += 1;
      save();
      qbody.classList.add("out");
      setTimeout(() => {
        renderQuestion("next");
        qbody.classList.remove("out");
        locked = false; 
      }, 200);
    }
  }, 220);
}

function goPrev(){
  if(locked || state.index === 0) return;
  state.index -= 1;
  save();
  qbody.classList.add("out-back");
  setTimeout(() => {
    renderQuestion("back");
    qbody.classList.remove("out-back");
  }, 180);
}

function goNext(){
  if(locked) return;
  if(state.answers[state.index] === undefined) return;
  if(state.index >= QUESTIONS.length - 1){ startLoading(); return; }
  state.index += 1;
  save();
  qbody.classList.add("out");
  setTimeout(() => {
    renderQuestion("next");
    qbody.classList.remove("out");
  }, 180);
}

const LOAD_MSGS = ["正在比对 16 种人格模型…","正在分析你的 30 个选择…","正在校准四个维度…","正在生成专属画像…"];
let loadingTimer = null, safetyTimer = null;

function startLoading(){
  show("loading");
  $("#loadtxt").textContent = LOAD_MSGS[0];
  let idx = 0;
  clearInterval(loadingTimer);
  loadingTimer = setInterval(() => {
    idx++;
    if(idx < LOAD_MSGS.length) $("#loadtxt").textContent = LOAD_MSGS[idx];
  }, 380);

  setTimeout(() => {
    clearInterval(loadingTimer);
    showResult();
  }, 1500);

  clearTimeout(safetyTimer);
  safetyTimer = setTimeout(() => {
    clearInterval(loadingTimer);
    if(!SCREENS.result.classList.contains("on")) showResult();
  }, 1900);
}

function compute(){
  const sc = {E:0,I:0,S:0,N:0,T:0,F:0,J:0,P:0};
  state.answers.forEach((v, i) => {
    if(v === undefined || v === null) return;
    const [L, R] = DIMS[QUESTIONS[i].d];
    sc[v < 2 ? L : R] += WEIGHTS[v]; 
  });

  let type = "";
  ["EI","SN","TF","JP"].forEach((d) => {
    const [L, R] = DIMS[d];
    type += sc[L] >= sc[R] ? L : R;
  });
  return {type, sc};
}

const TYPE_STOPS = [[255,255,255],[182,164,255],[95,231,255]];
function sampleCol(t){
  t = Math.max(0, Math.min(1, t));
  const seg = t < 0.5 ? 0 : 1;
  const p = t < 0.5 ? t / 0.5 : (t - 0.5) / 0.5;
  const a = TYPE_STOPS[seg], b = TYPE_STOPS[seg + 1];
  return [0,1,2].map((k) => Math.round(a[k] + (b[k] - a[k]) * p));
}

function showResult(){
  const {type, sc} = compute();
  const info = TYPES[type];
  if(!info) return;
  RESULT = {type, sc};

  const rtype = $("#rtype");
  rtype.innerHTML = "";
  type.split("").forEach((ch, i) => {
    const s = document.createElement("span");
    s.textContent = ch;
    s.style.animationDelay = (0.1 + i * 0.08) + "s";
    const t0 = type.length > 1 ? i / (type.length - 0.2) : 0;
    const c1 = sampleCol(t0), c2 = sampleCol(t0 + 0.34);
    s.style.backgroundImage = "linear-gradient(135deg,rgb(" + c1.join(",") + "),rgb(" + c2.join(",") + "))";
    rtype.appendChild(s);
  });

  $("#rtitle").textContent = type + " · " + info.title;
  $("#rtag").textContent = "「" + info.tag + "」";

  const rdims = $("#rdims");
  rdims.innerHTML = "";
  ["EI","SN","TF","JP"].forEach((d, i) => {
    const [L, R] = DIMS[d];
    const total = sc[L] + sc[R] || 1;
    const lp = Math.round((sc[L] / total) * 100);
    const row = document.createElement("div");
    row.className = "dim";
    const top = document.createElement("div");
    top.className = "dim-top";
    const s1 = document.createElement("span");
    s1.textContent = DIM_NAME[d][0] + " " + L + " · " + lp + "%";
    const s2 = document.createElement("span");
    s2.textContent = DIM_NAME[d][1] + " " + R + " · " + (100 - lp) + "%";
    top.appendChild(s1); top.appendChild(s2);
    const bar = document.createElement("div");
    bar.className = "dim-bar";
    const fill = document.createElement("i");
    bar.appendChild(fill);
    row.appendChild(top); row.appendChild(bar);
    rdims.appendChild(row);
    setTimeout(() => { fill.style.width = lp + "%"; }, 200 + i * 100);
  });

  $("#rdesc").textContent = info.desc;
  fillList("#rpros", info.pros);
  fillList("#rcons", info.cons);
  const jobs = $("#rjobs");
  jobs.innerHTML = "";
  info.jobs.forEach((j) => {
    const s = document.createElement("span");
    s.textContent = j;
    jobs.appendChild(s);
  });

  show("result");
}

function fillList(sel, arr){
  const ul = $(sel);
  ul.innerHTML = "";
  arr.forEach((txt) => {
    const li = document.createElement("li");
    li.textContent = txt;
    ul.appendChild(li);
  });
}

function buildCard(){
  const {type, sc} = RESULT;
  const info = TYPES[type];
  const W = 450, H = 600;
  const dpr = Math.min(2, window.devicePixelRatio || 2);
  const cv = document.createElement("canvas");
  cv.width = W * dpr; cv.height = H * dpr;
  const c = cv.getContext("2d");
  c.scale(dpr, dpr);

  const bg = c.createLinearGradient(0, 0, W, H);
  bg.addColorStop(0, "#0a0c16"); bg.addColorStop(1, "#161b30");
  c.fillStyle = bg; c.fillRect(0, 0, W, H);

  const glow = (cx, cy, r, color) => {
    const g = c.createRadialGradient(cx, cy, 0, cx, cy, r);
    g.addColorStop(0, color); g.addColorStop(1, "rgba(0,0,0,0)");
    c.fillStyle = g; c.fillRect(0, 0, W, H);
  };
  glow(70, 40, 330, "rgba(124,92,255,.55)");
  glow(W - 30, H - 20, 340, "rgba(34,211,238,.35)");
  glow(W - 70, 110, 230, "rgba(255,92,138,.24)");

  c.textAlign = "center";
  c.fillStyle = "rgba(244,245,255,.45)";
  c.font = '500 10px "Noto Sans SC",-apple-system,sans-serif';
  c.fillText("M B T I   人 格 测 试", W / 2, 58);

  c.font = '700 104px "Noto Sans SC",-apple-system,sans-serif';
  const tw = c.measureText(type).width;
  const tg = c.createLinearGradient(W / 2 - tw / 2, 140, W / 2 + tw / 2, 240);
  tg.addColorStop(0, "#ffffff"); tg.addColorStop(0.55, "#b6a4ff"); tg.addColorStop(1, "#5fe7ff");
  c.fillStyle = tg;
  c.fillText(type, W / 2, 232);

  c.fillStyle = "#f4f5ff";
  c.font = '700 21px "Noto Sans SC",-apple-system,sans-serif';
  c.fillText("「" + info.title + "」", W / 2, 272);

  c.fillStyle = "rgba(244,245,255,.62)";
  c.font = '400 12.5px "Noto Sans SC",-apple-system,sans-serif';
  wrapText(c, info.tag, W / 2, 302, W - 88, 20, 2);

  let y = 356;
  ["EI","SN","TF","JP"].forEach((d) => {
    const [L, R] = DIMS[d];
    const total = sc[L] + sc[R] || 1;
    const lp = Math.round((sc[L] / total) * 100);
    c.font = '400 11px "Noto Sans SC",-apple-system,sans-serif';
    c.fillStyle = "rgba(244,245,255,.55)";
    c.textAlign = "left";
    c.fillText(DIM_NAME[d][0] + " " + lp + "%", 36, y - 4);
    c.textAlign = "right";
    c.fillText((100 - lp) + "% " + DIM_NAME[d][1], W - 36, y - 4);

    roundRect(c, 36, y + 4, W - 72, 4, 2);
    c.fillStyle = "rgba(255,255,255,.12)"; c.fill();

    const bw = Math.max(6, (W - 72) * (lp / 100));
    roundRect(c, 36, y + 4, bw, 4, 2);
    const fg = c.createLinearGradient(36, 0, W - 36, 0);
    fg.addColorStop(0, "#7c5cff"); fg.addColorStop(1, "#22d3ee");
    c.fillStyle = fg; c.fill();
    y += 40;
  });

  c.textAlign = "center";
  c.fillStyle = "rgba(244,245,255,.3)";
  c.font = '400 10px "Noto Sans SC",-apple-system,sans-serif';
  c.fillText("30题自我认知测试 · 扫码或访问链接测测你的隐藏人格", W / 2, H - 28);

  return cv.toDataURL("image/png");
}

function roundRect(c, x, y, w, h, r){
  c.beginPath();
  c.moveTo(x + r, y);
  c.arcTo(x + w, y, x + w, y + h, r);
  c.arcTo(x + w, y + h, x, y + h, r);
  c.arcTo(x, y + h, x, y, r);
  c.arcTo(x, y, x + w, y, r);
  c.closePath();
}

function wrapText(c, text, cx, startY, maxW, lineH, maxLines){
  const chars = Array.from(text);
  let line = "", lines = [];
  for(let i = 0; i < chars.length; i++){
    const test = line + chars[i];
    if(c.measureText(test).width > maxW && line){
      lines.push(line);
      line = chars[i];
      if(lines.length === maxLines - 1){ line += chars.slice(i + 1).join(""); break; }
    }else{
      line = test;
    }
  }
  lines.push(line);
  lines.slice(0, maxLines).forEach((l, i) => c.fillText(l, cx, startY + i * lineH));
}

$("#btn-start").addEventListener("click", () => {
  show("quiz");
  renderQuestion("next");
});
$("#btn-prev").addEventListener("click", goPrev);
$("#btn-next").addEventListener("click", goNext);

$("#btn-retry").addEventListener("click", () => {
  try{ localStorage.removeItem(KEY); }catch(e){}
  state.index = 0;
  state.answers = [];
  locked = false;
  RESULT = null;
  $("#opts").innerHTML = "";
  show("intro");
});

$("#btn-share").addEventListener("click", () => {
  if(!RESULT) return;
  const shot = $("#shot");
  shot.innerHTML = "";
  const img = document.createElement("img");
  img.alt = RESULT.type + " 人格结果卡片";
  img.src = buildCard();
  shot.appendChild(img);
  $("#modal").classList.add("on");
});

$("#btn-close").addEventListener("click", () => $("#modal").classList.remove("on"));
$("#modal").addEventListener("click", (e) => {
  if(e.target.id === "modal") $("#modal").classList.remove("on");
});

document.addEventListener("keydown", (e) => {
  if(!SCREENS.quiz.classList.contains("on")) return;
  if(e.key === "ArrowLeft") goPrev();
  if(e.key === "ArrowRight") goNext();
});

(function init(){
  const hasProgress = load();
  if(hasProgress){
    const allDone = state.answers.every((v) => v !== undefined);
    if(allDone){
      showResult();
    }else{
      show("quiz");
      renderQuestion("next");
    }
  }else{
    show("intro");
  }
})();
</script>
</body>
</html>
