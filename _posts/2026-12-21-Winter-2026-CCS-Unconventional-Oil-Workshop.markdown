---
layout: post
title: "Winter 2026 CCS–Unconventional Oil Modeling Workshop"
date: 2026-12-21 20:00:00 +0900
categories: jekyll update
---

<style>
.post-hero{background:linear-gradient(135deg,#002F6C,#005BAC,#1565C0,#003E82);background-size:300% 300%;animation:gradShift 14s ease infinite;color:white;padding:52px 40px;border-radius:18px;margin-bottom:36px;box-shadow:0 20px 48px rgba(0,0,0,0.20);position:relative;overflow:hidden;}
.post-hero::before{content:"";position:absolute;top:-50px;right:-50px;width:200px;height:200px;background:rgba(255,255,255,0.06);border-radius:50%;}
@keyframes gradShift{0%{background-position:0% 50%;}50%{background-position:100% 50%;}100%{background-position:0% 50%;}}
.post-hero h2{margin:0 0 10px 0;font-size:28px;font-weight:800;position:relative;z-index:1;}
.post-hero p{margin:0;font-size:15px;line-height:1.7;opacity:0.92;max-width:800px;position:relative;z-index:1;}
.post-chips{display:flex;flex-wrap:wrap;gap:12px;margin-top:22px;position:relative;z-index:1;}
.post-chip{background:rgba(255,255,255,0.18);border:1px solid rgba(255,255,255,0.25);padding:7px 16px;border-radius:999px;font-size:13px;font-weight:600;}
.data-flow{height:2px;background:linear-gradient(90deg,transparent,#005BAC,transparent);background-size:200% 100%;animation:dataFlow 4s linear infinite;margin:32px 0;}
@keyframes dataFlow{0%{background-position:200% 0;}100%{background-position:-200% 0;}}
.photo-featured{border-radius:16px;overflow:hidden;box-shadow:0 16px 40px rgba(0,0,0,0.18);margin:28px 0;}
.photo-featured img{width:100%;display:block;transition:transform .4s ease;}
.photo-featured:hover img{transform:scale(1.02);}
.photo-caption{background:#f7f9fc;padding:14px 20px;font-size:13px;color:#555;font-style:italic;border-top:1px solid #e4eaf2;}
.sec-head{display:flex;align-items:center;gap:12px;margin:36px 0 18px 0;}
.sec-num{flex:0 0 auto;width:34px;height:34px;border-radius:9px;background:#005BAC;color:white;display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:800;}
.sec-head h3{margin:0;font-size:20px;font-weight:800;color:#111;}
/* goals */
.goal-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;margin:24px 0;}
.goal{background:#f7f9fc;border:1px solid #e4eaf2;border-radius:12px;padding:20px;}
.goal-icon{font-size:22px;line-height:1;margin-bottom:10px;}
.goal-name{font-size:14.5px;font-weight:700;color:#111;margin:0 0 7px 0;}
.goal-desc{font-size:13px;color:#555;line-height:1.7;margin:0;}
/* agenda */
.agenda{margin:24px 0;border:1px solid #e4eaf2;border-radius:14px;overflow:hidden;box-shadow:0 8px 26px rgba(0,0,0,0.07);}
.ag-block{display:grid;grid-template-columns:140px 1fr;border-top:1px solid #eef2f7;}
.ag-block:first-child{border-top:none;}
.ag-time{background:#f7f9fc;padding:18px 16px;font-size:12.5px;font-weight:800;color:#005BAC;letter-spacing:0.3px;border-right:1px solid #eef2f7;}
.ag-time small{display:block;font-weight:600;color:#8a94a6;margin-top:4px;letter-spacing:0;}
.ag-body{padding:14px 20px;}
.ag-head{font-size:12px;font-weight:800;text-transform:uppercase;letter-spacing:0.8px;color:#8a94a6;margin:4px 0 10px 0;}
.talk{display:grid;grid-template-columns:1fr auto;gap:14px;align-items:baseline;padding:9px 0;border-top:1px dashed #e4eaf2;}
.talk:first-of-type{border-top:none;}
.talk-title{font-size:14.5px;font-weight:700;color:#111;margin:0;line-height:1.45;}
.talk-kr{display:block;font-size:12.5px;font-weight:500;color:#777;margin-top:2px;}
.talk-who{font-size:12.5px;color:#005BAC;font-weight:700;white-space:nowrap;text-align:right;}
.talk-who small{display:block;color:#8a94a6;font-weight:600;}
.ag-block.break .ag-body{display:flex;align-items:center;font-size:13.5px;color:#777;font-style:italic;}
.ag-block.break .ag-time{color:#8a94a6;}
/* guests */
.guest-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin:24px 0;}
.guest{background:white;border-radius:12px;box-shadow:0 8px 22px rgba(0,0,0,0.08);padding:18px 16px;border-top:4px solid #005BAC;}
.guest-name{font-size:15px;font-weight:800;color:#111;margin:0 0 3px 0;}
.guest-aff{font-size:12.5px;color:#555;margin:0 0 8px 0;line-height:1.5;}
.guest-topic{font-size:12.5px;color:#005BAC;font-weight:600;margin:0;line-height:1.5;}
.callout{background:linear-gradient(135deg,#f4f9ff,#eaf2fc);border-left:5px solid #005BAC;border-radius:12px;padding:22px 26px;margin:26px 0;}
.callout h4{margin:0 0 10px 0;font-size:16px;font-weight:800;color:#002F6C;}
.callout p{margin:0;font-size:14px;line-height:1.75;color:#333;}
.closing{background:linear-gradient(135deg,#002F6C,#005BAC);color:white;border-radius:16px;padding:34px 32px;margin:34px 0 8px 0;text-align:center;}
.closing p{margin:0 auto;font-size:15px;line-height:1.8;opacity:0.95;max-width:720px;}
@media(max-width:860px){
  .goal-grid{grid-template-columns:1fr;}
  .guest-grid{grid-template-columns:1fr 1fr;}
}
@media(max-width:700px){
  .post-hero{padding:36px 22px;}.post-hero h2{font-size:22px;}
  .ag-block{grid-template-columns:1fr;}
  .ag-time{border-right:none;border-bottom:1px solid #eef2f7;padding:10px 16px;}
  .talk{grid-template-columns:1fr;gap:4px;}
  .talk-who{text-align:left;white-space:normal;}
  .guest-grid{grid-template-columns:1fr;}
}
@media(prefers-reduced-motion:reduce){
  .post-hero,.data-flow{animation:none;}
  .photo-featured img{transition:none;}
}
</style>


<div class="post-hero">
<h2>Winter 2026 CCS–Unconventional Oil Modeling Workshop 🧊</h2>
<p>
A full-day workshop in Seoul to close out 2026: the lab's undergraduate researchers
presented their results in the morning, and four invited guests — from the Ministry of
Trade and Industry, Yonsei, Dong-A and Chungbuk — took the afternoon, from
caprock characterization and thrust-fold seismic interpretation to the sedimentary
controls of the Ulleung Basin.
</p>
<div class="post-chips">
  <span class="post-chip">📅 December 21, 2026</span>
  <span class="post-chip">📍 Holiday Inn Express Seoul Hongdae, 8F</span>
  <span class="post-chip">🌱 CCS · Unconventional Oil · Reservoir Modeling</span>
  <span class="post-chip">👥 Inha + 4 invited speakers</span>
</div>
</div>

<div class="photo-featured">
  <img src="https://raw.githubusercontent.com/PetroInha/petroinha.github.io/main/_images/20261221_Hongdae_Workshop.jpg" alt="Participants of the Winter 2026 CCS-Unconventional Oil Modeling Workshop at Holiday Inn Express Seoul Hongdae">
  <div class="photo-caption">Participants of the Winter 2026 workshop — Holiday Inn Express Seoul Hongdae, December 21, 2026</div>
</div>

<div class="data-flow"></div>

The lab holds a workshop at the turn of each season, and the winter one is the stock-taking
edition: what did the modeling work actually produce this year, and what should it be
asked to do next? This time Prof. Hyundon Shin organized it around two reservoir problems
that look different but are solved with the same toolkit — CO₂ storage in saline
aquifers, and bitumen recovery from unconventional oil reservoirs — and invited four
outside speakers to show us the geology and the policy landscape those models live in.

<div class="sec-head">
  <div class="sec-num">01</div>
  <h3>What the workshop was for</h3>
</div>

<div class="goal-grid">
  <div class="goal">
    <div class="goal-icon">🌱</div>
    <p class="goal-name">CCS storage modeling &amp; capacity uncertainty</p>
    <p class="goal-desc">How we build storage-reservoir models, and how we put honest error bars on the capacity numbers they produce.</p>
  </div>
  <div class="goal">
    <div class="goal-icon">🛢️</div>
    <p class="goal-name">Unconventional oil models &amp; simulation results</p>
    <p class="goal-desc">Sharing this year's reservoir-model and simulation work on heavy-oil and ES-SAGD recovery.</p>
  </div>
  <div class="goal">
    <div class="goal-icon">🧭</div>
    <p class="goal-name">Modeling technique &amp; the parameters that matter</p>
    <p class="goal-desc">Which reservoir-modeling methods to reach for, and which input parameters actually drive the answer.</p>
  </div>
</div>

<div class="sec-head">
  <div class="sec-num">02</div>
  <h3>Program</h3>
</div>

<div class="agenda">

  <div class="ag-block">
    <div class="ag-time">10:00 – 12:30<small>Morning · Inha session</small></div>
    <div class="ag-body">
      <div class="ag-head">Inha University</div>
      <div class="talk">
        <p class="talk-title">Undergraduate researchers' results<span class="talk-kr">학부연구생 연구 결과 발표</span></p>
        <div class="talk-who">CURE undergraduates</div>
      </div>
      <div class="talk">
        <p class="talk-title">Analysis of ES-SAGD experiment results<span class="talk-kr">ES-SAGD 실험 결과 분석</span></p>
        <div class="talk-who">CURE Lab</div>
      </div>
      <div class="talk">
        <p class="talk-title">The revival of Venezuela's extra-heavy oil<span class="talk-kr">베네수엘라 초중질유의 부활</span></p>
        <div class="talk-who">CURE Lab</div>
      </div>
    </div>
  </div>

  <div class="ag-block break">
    <div class="ag-time">12:30 – 14:00</div>
    <div class="ag-body">Lunch</div>
  </div>

  <div class="ag-block">
    <div class="ag-time">14:00 – 16:30<small>Afternoon · Invited talks</small></div>
    <div class="ag-body">
      <div class="ag-head">Invited speakers</div>
      <div class="talk">
        <p class="talk-title">Outlook for R&amp;D in the energy and resources sector<span class="talk-kr">에너지자원분야 연구개발 전망</span></p>
        <div class="talk-who">Dr. Sangkyun Lee<small>Ministry of Trade and Industry (산업부)</small></div>
      </div>
      <div class="talk">
        <p class="talk-title">Characterization of reservoir caprocks<span class="talk-kr">저류층 덮개암 특성 분석</span></p>
        <div class="talk-who">Prof. Daesung Lee<small>Dong-A University</small></div>
      </div>
      <div class="talk">
        <p class="talk-title">Seismic structural interpretation of thrust-related folds<span class="talk-kr">충상단층 관련 습곡의 탄성파 구조 해석</span></p>
        <div class="talk-who">Prof. Sanghoon Kwon<small>Yonsei University</small></div>
      </div>
      <div class="talk">
        <p class="talk-title">Controlling factors of the depositional processes in the Ulleung Basin<span class="talk-kr">울릉분지 퇴적과정 조절인자 분석연구</span></p>
        <div class="talk-who">Prof. Hyunsuk Lee<small>Chungbuk National University</small></div>
      </div>
    </div>
  </div>

  <div class="ag-block">
    <div class="ag-time">16:30 – 17:00<small>Wrap-up</small></div>
    <div class="ag-body">
      <div class="talk">
        <p class="talk-title">Discussion of future research plans<span class="talk-kr">향후 연구 계획 협의</span></p>
        <div class="talk-who">All participants</div>
      </div>
    </div>
  </div>

</div>

<div class="sec-head">
  <div class="sec-num">03</div>
  <h3>Invited guests</h3>
</div>

<div class="guest-grid">
  <div class="guest">
    <p class="guest-name">Dr. Sangkyun Lee <span style="font-weight:600;color:#777;font-size:13px;">이상균</span></p>
    <p class="guest-aff">Ministry of Trade and Industry (산업부)</p>
    <p class="guest-topic">Where energy-resources R&amp;D funding and priorities are heading</p>
  </div>
  <div class="guest">
    <p class="guest-name">Prof. Sanghoon Kwon <span style="font-weight:600;color:#777;font-size:13px;">권상훈</span></p>
    <p class="guest-aff">Yonsei University</p>
    <p class="guest-topic">Seismic interpretation of thrust-related folds — the structural traps our models have to honour</p>
  </div>
  <div class="guest">
    <p class="guest-name">Prof. Daesung Lee <span style="font-weight:600;color:#777;font-size:13px;">이대성</span></p>
    <p class="guest-aff">Dong-A University</p>
    <p class="guest-topic">Caprock characterization — the seal that decides whether storage capacity is real</p>
  </div>
  <div class="guest">
    <p class="guest-name">Prof. Hyunsuk Lee <span style="font-weight:600;color:#777;font-size:13px;">이현석</span></p>
    <p class="guest-aff">Chungbuk National University</p>
    <p class="guest-topic">What controls deposition in the Ulleung Basin, Korea's main offshore storage prospect</p>
  </div>
</div>

<div class="callout">
<h4>🪨 Geology first, then the model</h4>
<p>
The afternoon was deliberately not about simulation. A storage model is only as good as
its caprock, its structure and its depositional architecture, and the four talks covered
exactly those three things — seal properties from Prof. Lee of Dong-A, thrust-fold
geometry from Prof. Kwon, and basin-fill controls in the Ulleung Basin from Prof. Lee of
Chungbuk — framed by Dr. Lee's view from the ministry of what the national program will
need from research groups like ours. For students who spend most of the year inside a
grid, a day of looking at the rock those grids are supposed to represent is the point.
</p>
</div>

<div class="sec-head">
  <div class="sec-num">04</div>
  <h3>The morning: students on the stage</h3>
</div>

The first session belonged to the lab. Undergraduate researchers who joined CURE this
year presented their first results, followed by the graduate students' analysis of the
year's ES-SAGD experiments and a talk on the renewed interest in Venezuela's Orinoco
extra-heavy oil — a reminder that unconventional oil remains a live question, and that
the recovery physics we study in the laboratory scale up to some of the largest
hydrocarbon accumulations on Earth. The day closed with everyone around the table
sketching the research plan for 2027.

<div class="closing">
<p>
Thank you to Dr. Sangkyun Lee, Prof. Sanghoon Kwon, Prof. Daesung Lee and
Prof. Hyunsuk Lee for giving us a full afternoon, to Prof. Hyundon Shin for organizing,
and to every student who presented. See you at the spring workshop. ❄️
</p>
</div>
