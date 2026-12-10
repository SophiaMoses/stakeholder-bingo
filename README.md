# stakeholder-bingo
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Stakeholder Bingo</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Space+Grotesk:wght@600;700&display=swap" rel="stylesheet">
<style>
:root{--g:#0B3D2E;--g2:#145A43;--cream:#FFF8E7;--gold:#F2C14E;--red:#C8102E;--ink:#0B3D2E}
*{box-sizing:border-box}
html,body{margin:0}
body{background:var(--g);color:var(--cream);font-family:Inter,system-ui,sans-serif;min-height:100vh;position:relative;overflow-x:hidden}
h1,.hd{font-family:'Space Grotesk',system-ui,sans-serif}
button{font-family:inherit;cursor:pointer}
button:focus-visible{outline:3px solid var(--cream);outline-offset:3px}
#sky{position:fixed;inset:0;z-index:0;pointer-events:none;overflow:hidden}
#sky .f{position:absolute}
#sky .tw{animation:tw 2.6s ease-in-out infinite}
@keyframes tw{0%,100%{opacity:.25}50%{opacity:.9}}
#sky .dr{animation:drift 9s ease-in-out infinite alternate}
@keyframes drift{from{transform:translateY(-6px)}to{transform:translateY(10px)}}
main{position:relative;z-index:1;margin:0 auto;padding:16px}
.scene{width:100%;border-radius:12px;overflow:hidden;background:linear-gradient(to bottom,transparent 88%,var(--cream) 88%)}
.scene svg{display:block;width:100%;height:auto}
@keyframes fly{from{transform:translateX(-600px)}to{transform:translateX(1250px)}}
@keyframes bob{0%,100%{transform:translateY(0)}50%{transform:translateY(-9px)}}
@keyframes hop{0%,100%{transform:translateY(0)}50%{transform:translateY(-3px)}}
@keyframes wave{0%,100%{transform:rotate(-15deg)}50%{transform:rotate(28deg)}}
@keyframes twk{0%,100%{opacity:.25}50%{opacity:1}}
@keyframes fall{from{transform:translateY(-8px)}to{transform:translateY(205px)}}
.fly{animation:fly 14s linear infinite}.bob{animation:bob 1.1s ease-in-out infinite}.hop{animation:hop .45s ease-in-out infinite}.wave{animation:wave .6s ease-in-out infinite}.tw{animation:twk 2.4s ease-in-out infinite}.fall{animation:fall 7s linear infinite}
@media (prefers-reduced-motion:reduce){.anim,#sky .tw,#sky .dr{animation:none!important}.fly{transform:translateX(300px)}}


/* player */
#player{max-width:460px;margin:0 auto}
#player h1{font-size:28px;letter-spacing:-.5px;margin:14px 0 4px}
.sub{font-size:14px;color:#CFE5D8;margin:0 0 12px}
.yc{font-weight:600;font-size:16px;margin:0 0 10px}
.letters,.grid{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:4px}
.letters div{text-align:center;font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:24px}
.cell{min-height:64px;padding:4px;border-radius:10px;border:2px solid var(--gold);background:#fff;color:var(--ink);font-size:clamp(9.5px,2.7vw,11.5px);line-height:1.15;font-weight:600;text-align:center;display:flex;align-items:center;justify-content:center}
.cell.free{background:#D9D3C3}
.cell.on{background:var(--red);color:var(--cream)}
.status{margin-top:14px;border-radius:12px;padding:14px;text-align:center;font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:18px;background:var(--g2)}
.status.win{background:var(--red)}
.clear{margin-top:12px;width:100%;min-height:44px;border:2px solid var(--cream);border-radius:12px;background:transparent;color:var(--cream);font-size:16px;font-weight:600}
.note{font-size:12px;color:#CFE5D8;margin-top:10px;min-height:16px}


/* host */
#host{max-width:1200px;margin:0 auto}
#host h1{font-size:clamp(24px,4vw,34px);margin:0}
#host header{display:flex;flex-wrap:wrap;gap:8px 24px;align-items:baseline;justify-content:space-between;margin:8px 0 20px}
#host h1 span{color:var(--gold)}
.join{font-size:16px;color:#CFE5D8;margin:0;word-break:break-all}
.hg{display:flex;flex-wrap:wrap;gap:32px;align-items:flex-start}
.wc{flex:0 0 auto;width:min(500px,100%);display:flex;flex-direction:column;align-items:center;gap:20px}
.ww{position:relative;width:min(480px,86vw);aspect-ratio:1;margin-top:34px}
.pointer{position:absolute;top:-32px;left:50%;transform:translateX(-50%);border-left:20px solid transparent;border-right:20px solid transparent;border-top:44px solid var(--cream);z-index:2}
#wheel{position:absolute;inset:0;border-radius:50%;border:8px solid var(--cream);transition:transform 4.6s cubic-bezier(.12,.6,.1,1)}
.hub{position:absolute;top:50%;left:50%;width:24%;aspect-ratio:1;transform:translate(-50%,-50%);border-radius:50%;background:var(--g);border:6px solid var(--cream);display:grid;place-items:center;text-align:center;font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:clamp(14px,2.4vw,18px);line-height:1.1}
.btns{display:flex;gap:12px;flex-wrap:wrap;justify-content:center}
.spin{min-height:56px;padding:0 36px;border:0;border-radius:999px;background:var(--gold);color:var(--ink);font-size:20px;font-weight:700}
.spin[disabled]{opacity:.7;cursor:default}
.ng{min-height:56px;padding:0 24px;border:2px solid var(--cream);border-radius:999px;background:transparent;color:var(--cream);font-size:16px;font-weight:600}
.info{flex:1 1 360px;min-width:0;display:flex;flex-direction:column;gap:18px}
.panel{background:var(--cream);color:var(--ink);border-radius:20px;padding:28px;min-height:200px;display:flex;flex-direction:column;justify-content:center;gap:10px}
.lab{font-size:13px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;color:#4A5F55}
#phrase{font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:clamp(26px,4vw,44px);line-height:1.1}
#phrase.idle{color:#4A5F55;font-size:clamp(22px,3vw,32px)}
.cnt{font-size:16px;color:#CFE5D8;margin:0}
.cnt b{color:var(--gold)}
#called{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:8px;max-height:300px;overflow:auto}
#called li{display:flex;gap:14px;align-items:baseline;padding:10px 16px;border-radius:10px;background:var(--g2);font-size:17px}
#called li b{font-family:'Space Grotesk',sans-serif;color:var(--gold);min-width:28px}
</style>
</head>
<body>
<div id="sky" aria-hidden="true"></div>
<main>


<section id="player" hidden>
<div class="scene"><svg viewBox="0 0 1168 200" preserveAspectRatio="xMidYMax meet" role="img" aria-label="Santa on a sledge pulled by elves, flying past Christmas trees in the snow" style="display:block"><circle class="tw anim" cx="533" cy="102" r="1.4" fill="#FFF8E7" style="animation-delay:-2.1s"/><circle class="tw anim" cx="1095" cy="11" r="2.0" fill="#FFF8E7" style="animation-delay:-2.3s"/><circle class="tw anim" cx="520" cy="91" r="1.1" fill="#FFF8E7" style="animation-delay:-0.5s"/><circle class="tw anim" cx="771" cy="68" r="2.0" fill="#FFF8E7" style="animation-delay:-1.1s"/><circle class="tw anim" cx="218" cy="81" r="1.3" fill="#FFF8E7" style="animation-delay:-2.2s"/><circle class="tw anim" cx="845" cy="43" r="1.2" fill="#FFF8E7" style="animation-delay:-2.6s"/><circle class="tw anim" cx="807" cy="28" r="1.9" fill="#FFF8E7" style="animation-delay:-0.2s"/><circle class="tw anim" cx="921" cy="24" r="1.2" fill="#FFF8E7" style="animation-delay:-2.9s"/><circle class="tw anim" cx="20" cy="34" r="1.9" fill="#FFF8E7" style="animation-delay:-2.9s"/><circle class="tw anim" cx="349" cy="29" r="1.3" fill="#FFF8E7" style="animation-delay:-2.9s"/><circle class="tw anim" cx="1114" cy="94" r="1.8" fill="#FFF8E7" style="animation-delay:-0.5s"/><circle class="tw anim" cx="413" cy="57" r="1.4" fill="#FFF8E7" style="animation-delay:-1.1s"/><circle class="tw anim" cx="349" cy="26" r="1.3" fill="#FFF8E7" style="animation-delay:-1.0s"/><circle class="tw anim" cx="16" cy="84" r="1.8" fill="#FFF8E7" style="animation-delay:-1.0s"/><circle class="tw anim" cx="644" cy="53" r="2.0" fill="#FFF8E7" style="animation-delay:-1.4s"/><circle class="tw anim" cx="656" cy="31" r="1.6" fill="#FFF8E7" style="animation-delay:-2.1s"/><circle class="tw anim" cx="126" cy="40" r="2.2" fill="#FFF8E7" style="animation-delay:-0.1s"/><circle class="tw anim" cx="742" cy="59" r="1.0" fill="#FFF8E7" style="animation-delay:-2.4s"/><circle class="tw anim" cx="759" cy="56" r="1.7" fill="#FFF8E7" style="animation-delay:-0.0s"/><circle class="tw anim" cx="105" cy="98" r="1.2" fill="#FFF8E7" style="animation-delay:-2.9s"/><circle class="tw anim" cx="412" cy="23" r="1.9" fill="#FFF8E7" style="animation-delay:-2.8s"/><circle class="tw anim" cx="956" cy="52" r="1.6" fill="#FFF8E7" style="animation-delay:-2.7s"/><circle class="tw anim" cx="523" cy="107" r="1.6" fill="#FFF8E7" style="animation-delay:-1.8s"/><circle class="tw anim" cx="762" cy="45" r="1.0" fill="#FFF8E7" style="animation-delay:-2.8s"/><circle class="tw anim" cx="196" cy="34" r="1.4" fill="#FFF8E7" style="animation-delay:-1.8s"/><circle class="tw anim" cx="313" cy="51" r="1.3" fill="#FFF8E7" style="animation-delay:-2.1s"/><circle class="tw anim" cx="198" cy="47" r="1.8" fill="#FFF8E7" style="animation-delay:-0.9s"/><circle class="tw anim" cx="170" cy="88" r="1.2" fill="#FFF8E7" style="animation-delay:-2.1s"/><circle cx="1050" cy="36" r="15" fill="#F2C14E"/><circle cx="1058" cy="31" r="13" fill="#0B3D2E"/><path d="M0 178 Q146 160 292 178 T584 178 T876 178 T1168 174 V200 H0Z" fill="#FFF8E7"/><g transform="translate(90 182) scale(1.3) translate(-335 -90)"><polygon points="335,30 347,50 323,50" fill="#1E7A4C"/><polygon points="335,42 350,64 320,64" fill="#1E7A4C"/><polygon points="335,56 353,84 317,84" fill="#1E7A4C"/><rect x="332" y="84" width="6" height="6" fill="#8B5A2B"/><circle cx="335" cy="28" r="3.2" fill="#F2C14E"/></g><g transform="translate(480 182) scale(1.1) translate(-335 -90)"><polygon points="335,30 347,50 323,50" fill="#1E7A4C"/><polygon points="335,42 350,64 320,64" fill="#1E7A4C"/><polygon points="335,56 353,84 317,84" fill="#1E7A4C"/><rect x="332" y="84" width="6" height="6" fill="#8B5A2B"/><circle cx="335" cy="28" r="3.2" fill="#F2C14E"/></g><g transform="translate(800 182) scale(1.4) translate(-335 -90)"><polygon points="335,30 347,50 323,50" fill="#1E7A4C"/><polygon points="335,42 350,64 320,64" fill="#1E7A4C"/><polygon points="335,56 353,84 317,84" fill="#1E7A4C"/><rect x="332" y="84" width="6" height="6" fill="#8B5A2B"/><circle cx="335" cy="28" r="3.2" fill="#F2C14E"/></g><g transform="translate(1100 182) scale(1.2) translate(-335 -90)"><polygon points="335,30 347,50 323,50" fill="#1E7A4C"/><polygon points="335,42 350,64 320,64" fill="#1E7A4C"/><polygon points="335,56 353,84 317,84" fill="#1E7A4C"/><rect x="332" y="84" width="6" height="6" fill="#8B5A2B"/><circle cx="335" cy="28" r="3.2" fill="#F2C14E"/></g><g class="fly anim"><g class="bob anim"><g transform="translate(0 6) scale(2)"><path d="M218 62 Q160 66 108 70 M70 72 L108 70" stroke="#F2C14E" stroke-width="1.2" fill="none"/><g class="hop anim"><rect x="89" y="66" width="12" height="14" rx="4" fill="#1E7A4C"/><rect x="89" y="74" width="12" height="2.5" fill="#C8102E"/><path d="M92 80L88 88M98 80L104 86" stroke="#8E0A1F" stroke-width="3" stroke-linecap="round"/><path d="M101 70L108 70" stroke="#1E7A4C" stroke-width="3" stroke-linecap="round"/><circle cx="95" cy="60" r="5.5" fill="#F4C7A1"/><circle cx="93.2" cy="59.5" r="0.8" fill="#0B3D2E"/><circle cx="97" cy="59.5" r="0.8" fill="#0B3D2E"/><polygon points="89,57 101,57 109,45" fill="#C8102E"/><circle cx="109" cy="45" r="2.2" fill="#F2C14E"/></g><g transform="translate(-38 2)"><g class="hop anim" style="animation-delay:.25s"><rect x="89" y="66" width="12" height="14" rx="4" fill="#1E7A4C"/><rect x="89" y="74" width="12" height="2.5" fill="#C8102E"/><path d="M92 80L88 88M98 80L104 86" stroke="#8E0A1F" stroke-width="3" stroke-linecap="round"/><path d="M101 70L108 70" stroke="#1E7A4C" stroke-width="3" stroke-linecap="round"/><circle cx="95" cy="60" r="5.5" fill="#F4C7A1"/><circle cx="93.2" cy="59.5" r="0.8" fill="#0B3D2E"/><circle cx="97" cy="59.5" r="0.8" fill="#0B3D2E"/><polygon points="89,57 101,57 109,45" fill="#C8102E"/><circle cx="109" cy="45" r="2.2" fill="#F2C14E"/></g></g><rect x="152" y="50" width="16" height="14" fill="#F2C14E"/><rect x="159" y="50" width="2.5" height="14" fill="#C8102E"/><rect x="168" y="54" width="13" height="10" fill="#1E7A4C"/><rect x="173" y="54" width="2.5" height="10" fill="#F2C14E"/><ellipse cx="190" cy="62" rx="9" ry="10" fill="#1E7A4C"/><circle cx="190" cy="50" r="5.5" fill="#F4C7A1"/><circle cx="188.3" cy="49.5" r="0.8" fill="#0B3D2E"/><circle cx="192" cy="49.5" r="0.8" fill="#0B3D2E"/><polygon points="184,47 196,47 201,33" fill="#1E7A4C"/><circle cx="201" cy="33" r="2.2" fill="#F2C14E"/><ellipse cx="232" cy="60" rx="14" ry="13" fill="#D81E3A"/><circle cx="232" cy="42" r="7" fill="#F4C7A1"/><ellipse cx="232" cy="47" rx="7.5" ry="6" fill="#FFF8E7"/><circle cx="229.5" cy="41" r="0.9" fill="#0B3D2E"/><circle cx="234.5" cy="41" r="0.9" fill="#0B3D2E"/><polygon points="224,38 240,38 245,26" fill="#D81E3A"/><rect x="223" y="36" width="18" height="4" rx="2" fill="#FFF8E7"/><circle cx="245" cy="26" r="3" fill="#FFF8E7"/><g class="wave anim" style="transform-origin:244px 56px"><path d="M244 56 L254 42" stroke="#D81E3A" stroke-width="5" stroke-linecap="round"/><circle cx="254.5" cy="41" r="3" fill="#FFF8E7"/></g><path d="M150 64 H255 Q266 64 270 52 L275 52 Q275 74 255 80 H158 Q144 80 150 64Z" fill="#8E0A1F"/><path d="M152 70 H262" stroke="#F2C14E" stroke-width="2"/><path d="M142 88 H262 Q276 88 276 74" stroke="#F2C14E" stroke-width="3" fill="none" stroke-linecap="round"/><path d="M170 80V88M245 80V88" stroke="#F2C14E" stroke-width="2"/></g></g></g><circle class="fall anim" cx="995" cy="0" r="1.5" fill="#FFF8E7" style="animation-duration:5.2s;animation-delay:-9.9s"/><circle class="fall anim" cx="1097" cy="0" r="2.7" fill="#FFF8E7" style="animation-duration:5.2s;animation-delay:-7.4s"/><circle class="fall anim" cx="709" cy="0" r="2.5" fill="#FFF8E7" style="animation-duration:7.3s;animation-delay:-4.2s"/><circle class="fall anim" cx="119" cy="0" r="2.8" fill="#FFF8E7" style="animation-duration:8.2s;animation-delay:-8.0s"/><circle class="fall anim" cx="689" cy="0" r="2.5" fill="#FFF8E7" style="animation-duration:5.7s;animation-delay:-7.3s"/><circle class="fall anim" cx="276" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:8.9s;animation-delay:-1.1s"/><circle class="fall anim" cx="894" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:5.3s;animation-delay:-4.2s"/><circle class="fall anim" cx="294" cy="0" r="1.9" fill="#FFF8E7" style="animation-duration:10.0s;animation-delay:-8.5s"/><circle class="fall anim" cx="1074" cy="0" r="1.9" fill="#FFF8E7" style="animation-duration:7.4s;animation-delay:-7.3s"/><circle class="fall anim" cx="986" cy="0" r="1.6" fill="#FFF8E7" style="animation-duration:7.4s;animation-delay:-9.0s"/><circle class="fall anim" cx="235" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:9.9s;animation-delay:-9.6s"/><circle class="fall anim" cx="1027" cy="0" r="2.6" fill="#FFF8E7" style="animation-duration:5.9s;animation-delay:-4.9s"/><circle class="fall anim" cx="1060" cy="0" r="2.5" fill="#FFF8E7" style="animation-duration:9.3s;animation-delay:-3.6s"/><circle class="fall anim" cx="733" cy="0" r="2.3" fill="#FFF8E7" style="animation-duration:8.3s;animation-delay:-7.6s"/><circle class="fall anim" cx="749" cy="0" r="2.1" fill="#FFF8E7" style="animation-duration:8.3s;animation-delay:-8.4s"/><circle class="fall anim" cx="547" cy="0" r="2.4" fill="#FFF8E7" style="animation-duration:8.5s;animation-delay:-2.9s"/><circle class="fall anim" cx="701" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:7.9s;animation-delay:-0.1s"/><circle class="fall anim" cx="1125" cy="0" r="2.4" fill="#FFF8E7" style="animation-duration:6.6s;animation-delay:-2.7s"/><circle class="fall anim" cx="596" cy="0" r="2.5" fill="#FFF8E7" style="animation-duration:8.2s;animation-delay:-8.0s"/><circle class="fall anim" cx="717" cy="0" r="1.6" fill="#FFF8E7" style="animation-duration:6.7s;animation-delay:-9.4s"/><circle class="fall anim" cx="841" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:9.2s;animation-delay:-8.7s"/><circle class="fall anim" cx="926" cy="0" r="2.8" fill="#FFF8E7" style="animation-duration:9.8s;animation-delay:-5.2s"/><circle class="fall anim" cx="1089" cy="0" r="2.8" fill="#FFF8E7" style="animation-duration:6.0s;animation-delay:-3.6s"/><circle class="fall anim" cx="982" cy="0" r="1.7" fill="#FFF8E7" style="animation-duration:5.4s;animation-delay:-6.7s"/><circle class="fall anim" cx="858" cy="0" r="1.5" fill="#FFF8E7" style="animation-duration:8.9s;animation-delay:-5.8s"/><circle class="fall anim" cx="866" cy="0" r="1.7" fill="#FFF8E7" style="animation-duration:7.8s;animation-delay:-8.7s"/><circle class="fall anim" cx="559" cy="0" r="2.4" fill="#FFF8E7" style="animation-duration:5.1s;animation-delay:-1.6s"/><circle class="fall anim" cx="908" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:5.9s;animation-delay:-7.6s"/><circle class="fall anim" cx="374" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:5.2s;animation-delay:-4.7s"/><circle class="fall anim" cx="468" cy="0" r="1.5" fill="#FFF8E7" style="animation-duration:9.5s;animation-delay:-1.1s"/><circle class="fall anim" cx="376" cy="0" r="2.0" fill="#FFF8E7" style="animation-duration:7.7s;animation-delay:-4.2s"/><circle class="fall anim" cx="724" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:8.1s;animation-delay:-5.9s"/><circle class="fall anim" cx="492" cy="0" r="2.3" fill="#FFF8E7" style="animation-duration:6.9s;animation-delay:-3.5s"/><circle class="fall anim" cx="575" cy="0" r="2.6" fill="#FFF8E7" style="animation-duration:9.3s;animation-delay:-6.9s"/><circle class="fall anim" cx="1125" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:5.2s;animation-delay:-6.1s"/><circle class="fall anim" cx="199" cy="0" r="1.7" fill="#FFF8E7" style="animation-duration:7.6s;animation-delay:-9.5s"/><circle class="fall anim" cx="605" cy="0" r="2.7" fill="#FFF8E7" style="animation-duration:9.1s;animation-delay:-4.2s"/><circle class="fall anim" cx="1159" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:6.8s;animation-delay:-1.4s"/><circle class="fall anim" cx="788" cy="0" r="2.1" fill="#FFF8E7" style="animation-duration:9.8s;animation-delay:-9.7s"/><circle class="fall anim" cx="191" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:9.5s;animation-delay:-0.0s"/><circle class="fall anim" cx="226" cy="0" r="1.7" fill="#FFF8E7" style="animation-duration:9.6s;animation-delay:-5.4s"/><circle class="fall anim" cx="671" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:9.5s;animation-delay:-3.8s"/><circle class="fall anim" cx="889" cy="0" r="2.8" fill="#FFF8E7" style="animation-duration:7.5s;animation-delay:-4.8s"/><circle class="fall anim" cx="782" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:9.3s;animation-delay:-1.6s"/></svg></div>
<h1>Stakeholder Bingo</h1>
<p class="sub">Tap a phrase when you hear it called.</p>
<p class="yc">Your card: No. <span id="cardno">1</span></p>
<div class="letters" aria-hidden="true"><div>B</div><div>I</div><div>N</div><div>G</div><div>O</div></div>
<div class="grid" id="grid"></div>
<div class="status" id="status" role="status">1 of 25 marked</div>
<button class="clear" id="clear" type="button">Clear my card</button>
<div class="note" id="note"></div>
</section>


<section id="host" hidden>
<header>
<h1>Stakeholder Bingo <span>· Live wheel</span></h1>
</header>
<div class="hg">
<div class="wc">
<div class="ww">
<div class="pointer"></div>
<div id="wheel"></div>
<div class="hub"><div><span id="left">48</span><br>left</div></div>
</div>
<div class="btns">
<button class="spin" id="spin" type="button">Spin the wheel</button>
<button class="ng" id="newgame" type="button">New game</button>
</div>
</div>
<div class="info">
<div class="panel">
<div class="lab">Stakeholder just said…</div>
<div id="phrase" class="idle">Press spin to call the first phrase.</div>
</div>
<p class="cnt" id="count"></p>
<div class="lab" style="color:#CFE5D8">Called so far (mark these on your card)</div>
<ol id="called"></ol>
</div>
</div>
<div class="scene" style="margin-top:28px"><svg viewBox="0 0 1168 200" preserveAspectRatio="xMidYMax meet" role="img" aria-label="Santa on a sledge pulled by elves, flying past Christmas trees in the snow" style="display:block"><circle class="tw anim" cx="533" cy="102" r="1.4" fill="#FFF8E7" style="animation-delay:-2.1s"/><circle class="tw anim" cx="1095" cy="11" r="2.0" fill="#FFF8E7" style="animation-delay:-2.3s"/><circle class="tw anim" cx="520" cy="91" r="1.1" fill="#FFF8E7" style="animation-delay:-0.5s"/><circle class="tw anim" cx="771" cy="68" r="2.0" fill="#FFF8E7" style="animation-delay:-1.1s"/><circle class="tw anim" cx="218" cy="81" r="1.3" fill="#FFF8E7" style="animation-delay:-2.2s"/><circle class="tw anim" cx="845" cy="43" r="1.2" fill="#FFF8E7" style="animation-delay:-2.6s"/><circle class="tw anim" cx="807" cy="28" r="1.9" fill="#FFF8E7" style="animation-delay:-0.2s"/><circle class="tw anim" cx="921" cy="24" r="1.2" fill="#FFF8E7" style="animation-delay:-2.9s"/><circle class="tw anim" cx="20" cy="34" r="1.9" fill="#FFF8E7" style="animation-delay:-2.9s"/><circle class="tw anim" cx="349" cy="29" r="1.3" fill="#FFF8E7" style="animation-delay:-2.9s"/><circle class="tw anim" cx="1114" cy="94" r="1.8" fill="#FFF8E7" style="animation-delay:-0.5s"/><circle class="tw anim" cx="413" cy="57" r="1.4" fill="#FFF8E7" style="animation-delay:-1.1s"/><circle class="tw anim" cx="349" cy="26" r="1.3" fill="#FFF8E7" style="animation-delay:-1.0s"/><circle class="tw anim" cx="16" cy="84" r="1.8" fill="#FFF8E7" style="animation-delay:-1.0s"/><circle class="tw anim" cx="644" cy="53" r="2.0" fill="#FFF8E7" style="animation-delay:-1.4s"/><circle class="tw anim" cx="656" cy="31" r="1.6" fill="#FFF8E7" style="animation-delay:-2.1s"/><circle class="tw anim" cx="126" cy="40" r="2.2" fill="#FFF8E7" style="animation-delay:-0.1s"/><circle class="tw anim" cx="742" cy="59" r="1.0" fill="#FFF8E7" style="animation-delay:-2.4s"/><circle class="tw anim" cx="759" cy="56" r="1.7" fill="#FFF8E7" style="animation-delay:-0.0s"/><circle class="tw anim" cx="105" cy="98" r="1.2" fill="#FFF8E7" style="animation-delay:-2.9s"/><circle class="tw anim" cx="412" cy="23" r="1.9" fill="#FFF8E7" style="animation-delay:-2.8s"/><circle class="tw anim" cx="956" cy="52" r="1.6" fill="#FFF8E7" style="animation-delay:-2.7s"/><circle class="tw anim" cx="523" cy="107" r="1.6" fill="#FFF8E7" style="animation-delay:-1.8s"/><circle class="tw anim" cx="762" cy="45" r="1.0" fill="#FFF8E7" style="animation-delay:-2.8s"/><circle class="tw anim" cx="196" cy="34" r="1.4" fill="#FFF8E7" style="animation-delay:-1.8s"/><circle class="tw anim" cx="313" cy="51" r="1.3" fill="#FFF8E7" style="animation-delay:-2.1s"/><circle class="tw anim" cx="198" cy="47" r="1.8" fill="#FFF8E7" style="animation-delay:-0.9s"/><circle class="tw anim" cx="170" cy="88" r="1.2" fill="#FFF8E7" style="animation-delay:-2.1s"/><circle cx="1050" cy="36" r="15" fill="#F2C14E"/><circle cx="1058" cy="31" r="13" fill="#0B3D2E"/><path d="M0 178 Q146 160 292 178 T584 178 T876 178 T1168 174 V200 H0Z" fill="#FFF8E7"/><g transform="translate(90 182) scale(1.3) translate(-335 -90)"><polygon points="335,30 347,50 323,50" fill="#1E7A4C"/><polygon points="335,42 350,64 320,64" fill="#1E7A4C"/><polygon points="335,56 353,84 317,84" fill="#1E7A4C"/><rect x="332" y="84" width="6" height="6" fill="#8B5A2B"/><circle cx="335" cy="28" r="3.2" fill="#F2C14E"/></g><g transform="translate(480 182) scale(1.1) translate(-335 -90)"><polygon points="335,30 347,50 323,50" fill="#1E7A4C"/><polygon points="335,42 350,64 320,64" fill="#1E7A4C"/><polygon points="335,56 353,84 317,84" fill="#1E7A4C"/><rect x="332" y="84" width="6" height="6" fill="#8B5A2B"/><circle cx="335" cy="28" r="3.2" fill="#F2C14E"/></g><g transform="translate(800 182) scale(1.4) translate(-335 -90)"><polygon points="335,30 347,50 323,50" fill="#1E7A4C"/><polygon points="335,42 350,64 320,64" fill="#1E7A4C"/><polygon points="335,56 353,84 317,84" fill="#1E7A4C"/><rect x="332" y="84" width="6" height="6" fill="#8B5A2B"/><circle cx="335" cy="28" r="3.2" fill="#F2C14E"/></g><g transform="translate(1100 182) scale(1.2) translate(-335 -90)"><polygon points="335,30 347,50 323,50" fill="#1E7A4C"/><polygon points="335,42 350,64 320,64" fill="#1E7A4C"/><polygon points="335,56 353,84 317,84" fill="#1E7A4C"/><rect x="332" y="84" width="6" height="6" fill="#8B5A2B"/><circle cx="335" cy="28" r="3.2" fill="#F2C14E"/></g><g class="fly anim"><g class="bob anim"><g transform="translate(0 6) scale(2)"><path d="M218 62 Q160 66 108 70 M70 72 L108 70" stroke="#F2C14E" stroke-width="1.2" fill="none"/><g class="hop anim"><rect x="89" y="66" width="12" height="14" rx="4" fill="#1E7A4C"/><rect x="89" y="74" width="12" height="2.5" fill="#C8102E"/><path d="M92 80L88 88M98 80L104 86" stroke="#8E0A1F" stroke-width="3" stroke-linecap="round"/><path d="M101 70L108 70" stroke="#1E7A4C" stroke-width="3" stroke-linecap="round"/><circle cx="95" cy="60" r="5.5" fill="#F4C7A1"/><circle cx="93.2" cy="59.5" r="0.8" fill="#0B3D2E"/><circle cx="97" cy="59.5" r="0.8" fill="#0B3D2E"/><polygon points="89,57 101,57 109,45" fill="#C8102E"/><circle cx="109" cy="45" r="2.2" fill="#F2C14E"/></g><g transform="translate(-38 2)"><g class="hop anim" style="animation-delay:.25s"><rect x="89" y="66" width="12" height="14" rx="4" fill="#1E7A4C"/><rect x="89" y="74" width="12" height="2.5" fill="#C8102E"/><path d="M92 80L88 88M98 80L104 86" stroke="#8E0A1F" stroke-width="3" stroke-linecap="round"/><path d="M101 70L108 70" stroke="#1E7A4C" stroke-width="3" stroke-linecap="round"/><circle cx="95" cy="60" r="5.5" fill="#F4C7A1"/><circle cx="93.2" cy="59.5" r="0.8" fill="#0B3D2E"/><circle cx="97" cy="59.5" r="0.8" fill="#0B3D2E"/><polygon points="89,57 101,57 109,45" fill="#C8102E"/><circle cx="109" cy="45" r="2.2" fill="#F2C14E"/></g></g><rect x="152" y="50" width="16" height="14" fill="#F2C14E"/><rect x="159" y="50" width="2.5" height="14" fill="#C8102E"/><rect x="168" y="54" width="13" height="10" fill="#1E7A4C"/><rect x="173" y="54" width="2.5" height="10" fill="#F2C14E"/><ellipse cx="190" cy="62" rx="9" ry="10" fill="#1E7A4C"/><circle cx="190" cy="50" r="5.5" fill="#F4C7A1"/><circle cx="188.3" cy="49.5" r="0.8" fill="#0B3D2E"/><circle cx="192" cy="49.5" r="0.8" fill="#0B3D2E"/><polygon points="184,47 196,47 201,33" fill="#1E7A4C"/><circle cx="201" cy="33" r="2.2" fill="#F2C14E"/><ellipse cx="232" cy="60" rx="14" ry="13" fill="#D81E3A"/><circle cx="232" cy="42" r="7" fill="#F4C7A1"/><ellipse cx="232" cy="47" rx="7.5" ry="6" fill="#FFF8E7"/><circle cx="229.5" cy="41" r="0.9" fill="#0B3D2E"/><circle cx="234.5" cy="41" r="0.9" fill="#0B3D2E"/><polygon points="224,38 240,38 245,26" fill="#D81E3A"/><rect x="223" y="36" width="18" height="4" rx="2" fill="#FFF8E7"/><circle cx="245" cy="26" r="3" fill="#FFF8E7"/><g class="wave anim" style="transform-origin:244px 56px"><path d="M244 56 L254 42" stroke="#D81E3A" stroke-width="5" stroke-linecap="round"/><circle cx="254.5" cy="41" r="3" fill="#FFF8E7"/></g><path d="M150 64 H255 Q266 64 270 52 L275 52 Q275 74 255 80 H158 Q144 80 150 64Z" fill="#8E0A1F"/><path d="M152 70 H262" stroke="#F2C14E" stroke-width="2"/><path d="M142 88 H262 Q276 88 276 74" stroke="#F2C14E" stroke-width="3" fill="none" stroke-linecap="round"/><path d="M170 80V88M245 80V88" stroke="#F2C14E" stroke-width="2"/></g></g></g><circle class="fall anim" cx="995" cy="0" r="1.5" fill="#FFF8E7" style="animation-duration:5.2s;animation-delay:-9.9s"/><circle class="fall anim" cx="1097" cy="0" r="2.7" fill="#FFF8E7" style="animation-duration:5.2s;animation-delay:-7.4s"/><circle class="fall anim" cx="709" cy="0" r="2.5" fill="#FFF8E7" style="animation-duration:7.3s;animation-delay:-4.2s"/><circle class="fall anim" cx="119" cy="0" r="2.8" fill="#FFF8E7" style="animation-duration:8.2s;animation-delay:-8.0s"/><circle class="fall anim" cx="689" cy="0" r="2.5" fill="#FFF8E7" style="animation-duration:5.7s;animation-delay:-7.3s"/><circle class="fall anim" cx="276" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:8.9s;animation-delay:-1.1s"/><circle class="fall anim" cx="894" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:5.3s;animation-delay:-4.2s"/><circle class="fall anim" cx="294" cy="0" r="1.9" fill="#FFF8E7" style="animation-duration:10.0s;animation-delay:-8.5s"/><circle class="fall anim" cx="1074" cy="0" r="1.9" fill="#FFF8E7" style="animation-duration:7.4s;animation-delay:-7.3s"/><circle class="fall anim" cx="986" cy="0" r="1.6" fill="#FFF8E7" style="animation-duration:7.4s;animation-delay:-9.0s"/><circle class="fall anim" cx="235" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:9.9s;animation-delay:-9.6s"/><circle class="fall anim" cx="1027" cy="0" r="2.6" fill="#FFF8E7" style="animation-duration:5.9s;animation-delay:-4.9s"/><circle class="fall anim" cx="1060" cy="0" r="2.5" fill="#FFF8E7" style="animation-duration:9.3s;animation-delay:-3.6s"/><circle class="fall anim" cx="733" cy="0" r="2.3" fill="#FFF8E7" style="animation-duration:8.3s;animation-delay:-7.6s"/><circle class="fall anim" cx="749" cy="0" r="2.1" fill="#FFF8E7" style="animation-duration:8.3s;animation-delay:-8.4s"/><circle class="fall anim" cx="547" cy="0" r="2.4" fill="#FFF8E7" style="animation-duration:8.5s;animation-delay:-2.9s"/><circle class="fall anim" cx="701" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:7.9s;animation-delay:-0.1s"/><circle class="fall anim" cx="1125" cy="0" r="2.4" fill="#FFF8E7" style="animation-duration:6.6s;animation-delay:-2.7s"/><circle class="fall anim" cx="596" cy="0" r="2.5" fill="#FFF8E7" style="animation-duration:8.2s;animation-delay:-8.0s"/><circle class="fall anim" cx="717" cy="0" r="1.6" fill="#FFF8E7" style="animation-duration:6.7s;animation-delay:-9.4s"/><circle class="fall anim" cx="841" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:9.2s;animation-delay:-8.7s"/><circle class="fall anim" cx="926" cy="0" r="2.8" fill="#FFF8E7" style="animation-duration:9.8s;animation-delay:-5.2s"/><circle class="fall anim" cx="1089" cy="0" r="2.8" fill="#FFF8E7" style="animation-duration:6.0s;animation-delay:-3.6s"/><circle class="fall anim" cx="982" cy="0" r="1.7" fill="#FFF8E7" style="animation-duration:5.4s;animation-delay:-6.7s"/><circle class="fall anim" cx="858" cy="0" r="1.5" fill="#FFF8E7" style="animation-duration:8.9s;animation-delay:-5.8s"/><circle class="fall anim" cx="866" cy="0" r="1.7" fill="#FFF8E7" style="animation-duration:7.8s;animation-delay:-8.7s"/><circle class="fall anim" cx="559" cy="0" r="2.4" fill="#FFF8E7" style="animation-duration:5.1s;animation-delay:-1.6s"/><circle class="fall anim" cx="908" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:5.9s;animation-delay:-7.6s"/><circle class="fall anim" cx="374" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:5.2s;animation-delay:-4.7s"/><circle class="fall anim" cx="468" cy="0" r="1.5" fill="#FFF8E7" style="animation-duration:9.5s;animation-delay:-1.1s"/><circle class="fall anim" cx="376" cy="0" r="2.0" fill="#FFF8E7" style="animation-duration:7.7s;animation-delay:-4.2s"/><circle class="fall anim" cx="724" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:8.1s;animation-delay:-5.9s"/><circle class="fall anim" cx="492" cy="0" r="2.3" fill="#FFF8E7" style="animation-duration:6.9s;animation-delay:-3.5s"/><circle class="fall anim" cx="575" cy="0" r="2.6" fill="#FFF8E7" style="animation-duration:9.3s;animation-delay:-6.9s"/><circle class="fall anim" cx="1125" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:5.2s;animation-delay:-6.1s"/><circle class="fall anim" cx="199" cy="0" r="1.7" fill="#FFF8E7" style="animation-duration:7.6s;animation-delay:-9.5s"/><circle class="fall anim" cx="605" cy="0" r="2.7" fill="#FFF8E7" style="animation-duration:9.1s;animation-delay:-4.2s"/><circle class="fall anim" cx="1159" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:6.8s;animation-delay:-1.4s"/><circle class="fall anim" cx="788" cy="0" r="2.1" fill="#FFF8E7" style="animation-duration:9.8s;animation-delay:-9.7s"/><circle class="fall anim" cx="191" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:9.5s;animation-delay:-0.0s"/><circle class="fall anim" cx="226" cy="0" r="1.7" fill="#FFF8E7" style="animation-duration:9.6s;animation-delay:-5.4s"/><circle class="fall anim" cx="671" cy="0" r="2.2" fill="#FFF8E7" style="animation-duration:9.5s;animation-delay:-3.8s"/><circle class="fall anim" cx="889" cy="0" r="2.8" fill="#FFF8E7" style="animation-duration:7.5s;animation-delay:-4.8s"/><circle class="fall anim" cx="782" cy="0" r="1.8" fill="#FFF8E7" style="animation-duration:9.3s;animation-delay:-1.6s"/></svg></div>
</section>


</main>
<script>
(function () {
"use strict";
var CARDS = 100;
var SPIN_TARGET = 15;
var PHRASES = ["The requirements are in my head","Can we just make it pop?","It's just a small change","Quick question…","One more tiny thing…","We need it by Friday","Why is this taking so long?","I'll know it when I see it","Like Uber, but for…","Make the logo bigger","I thought that was included","Let's circle back","Slightly out of scope, but…","Let's take this offline","My nephew could build this","Just copy the competitor","Everything is P1","The CEO wants it","Make it more intuitive","Do we need discovery?","I didn't see that email","Can you see my screen?","Who's the product owner?","We'll finalise scope later","Make the website like Apple","Rough estimate, no pressure","That's not what I meant","iOS, Android and a watch app","Can we add AI?","It's just a button","We've always done it this way","Let's park that","I'll send the doc tomorrow","Can we skip the backend?","Why does it need a login?","Not sure who owns that","Move the date, keep the scope","The designs changed again","Is it done yet?","Legal hasn't seen it yet","Make it work offline too","Per my last email","Get everyone in a room","It's in a spreadsheet somewhere","Users will just figure it out","Can we demo to the board?","Let's pick this up in January","Live before Christmas, right?"];
var LINES = [[0,1,2,3,4],[5,6,7,8,9],[10,11,12,13,14],[15,16,17,18,19],[20,21,22,23,24],[0,5,10,15,20],[1,6,11,16,21],[2,7,12,17,22],[3,8,13,18,23],[4,9,14,19,24],[0,6,12,18,24],[4,8,12,16,20]];


function $(id) { return document.getElementById(id); }
function rng(seed) { return function () { seed |= 0; seed = seed + 0x6D2B79F5 | 0; var t = Math.imul(seed ^ seed >>> 15, 1 | seed); t = t + Math.imul(t ^ t >>> 7, 61 | t) ^ t; return ((t ^ t >>> 14) >>> 0) / 4294967296; }; }
function cardCells(n) {
var r = rng(n * 7919 + 13), a = PHRASES.slice(), i, j, x;
for (i = a.length - 1; i > 0; i--) { j = Math.floor(r() * (i + 1)); x = a[i]; a[i] = a[j]; a[j] = x; }
var c = a.slice(0, 24); c.splice(12, 0, "FREE: Santa's on mute"); return c;
}


// --- storage that never crashes: browser memory first, link second ---
var store = null;
try { localStorage.setItem("bingo_t", "1"); localStorage.removeItem("bingo_t"); store = localStorage; } catch (e) { store = null; }
function sget(k) { try { return store ? store.getItem(k) : null; } catch (e) { return null; } }
function sset(k, v) { try { if (store) store.setItem(k, v); } catch (e) {} }


// --- background stars and snowflakes ---
(function sky() {
var el = $("sky"), html = "", i, r = rng(7);
for (i = 0; i < 34; i++) {
var x = (r() * 100).toFixed(1), y = (r() * 100).toFixed(1), k = i % 3, s = 10 + Math.floor(r() * 12), d = (r() * 3).toFixed(1);
if (k === 0) html += '<svg class="f dr" style="left:' + x + '%;top:' + y + '%;animation-delay:-' + d + 's;opacity:.4" width="' + s + '" height="' + s + '" viewBox="-9 -9 18 18"><path d="M0-8V8M-7-4L7 4M-7 4L7-4" stroke="#FFF8E7" stroke-width="1.6" stroke-linecap="round" fill="none"/></svg>';
else if (k === 1) html += '<svg class="f tw" style="left:' + x + '%;top:' + y + '%;animation-delay:-' + d + 's" width="' + s + '" height="' + s + '" viewBox="-9 -9 18 18"><polygon points="0,-8 2,-2 8,0 2,2 0,8 -2,2 -8,0 -2,-2" fill="#F2C14E"/></svg>';
else html += '<i class="f tw" style="left:' + x + '%;top:' + y + '%;width:4px;height:4px;border-radius:50%;background:#FFF8E7;animation-delay:-' + d + 's"></i>';
}
el.innerHTML = html;
})();


var isHost = false;
try { isHost = new URLSearchParams(location.search).has("host"); } catch (e) {}


if (isHost) startHost(); else startPlayer();


// ================= PLAYER =================
function startPlayer() {
$("player").hidden = false;
var card = null, marks = null;
function readHash() {
var o = {}; (location.hash || "").replace(/^#/, "").split("&").forEach(function (p) { var kv = p.split("="); if (kv[0]) o[kv[0]] = kv[1]; }); return o;
}
function fresh() { var m = []; for (var i = 0; i < 25; i++) m.push(i === 12); return m; }
function fromBits(b) { if (!b || b.length !== 25) return null; var m = []; for (var i = 0; i < 25; i++) m.push(b.charAt(i) === "1" || i === 12); return m; }
function toBits(m) { return m.map(function (x) { return x ? "1" : "0"; }).join(""); }


var h = readHash(), q = {};
try { new URLSearchParams(location.search).forEach(function (v, k) { q[k] = v; }); } catch (e) {}
var wanted = parseInt(q.card || h.c, 10);
var saved = null; try { saved = JSON.parse(sget("bingo_state") || "null"); } catch (e) {}
if (wanted >= 1 && wanted <= CARDS) card = wanted;
else if (saved && saved.c >= 1 && saved.c <= CARDS) card = saved.c;
else card = 1 + Math.floor(Math.random() * CARDS);
marks = fromBits(h.m) || (saved && saved.c === card ? fromBits(saved.m) : null) || fresh();


function save() {
sset("bingo_state", JSON.stringify({ c: card, m: toBits(marks) }));
try { history.replaceState(null, "", location.pathname + location.search + "#c=" + card + "&m=" + toBits(marks)); } catch (e) {}
}
var texts = cardCells(card);
$("cardno").textContent = card;
var grid = $("grid"), cells = [];
texts.forEach(function (t, i) {
var b = document.createElement("button");
b.type = "button"; b.className = "cell" + (i === 12 ? " free" : ""); b.textContent = t;
b.addEventListener("click", function () { if (i === 12) return; marks[i] = !marks[i]; save(); paint(); });
grid.appendChild(b); cells.push(b);
});
function paint() {
var n = 0;
cells.forEach(function (b, i) { var on = !!marks[i]; if (on) n++; b.classList.toggle("on", on && i !== 12); b.setAttribute("aria-pressed", on ? "true" : "false"); });
var win = LINES.some(function (l) { return l.every(function (i) { return marks[i]; }); });
var st = $("status"); st.textContent = win ? "BINGO! Shout it out or type it in chat" : n + " of 25 marked"; st.classList.toggle("win", win);
}
$("clear").addEventListener("click", function () { marks = fresh(); save(); paint(); });
$("note").textContent = store ? "" : "Tip: keep this page open. Your card is saved in the page link.";
save(); paint();
}


// ================= HOST =================
function startHost() {
$("host").hidden = false;
var N = PHRASES.length, W = 360 / N, COLORS = ["#C8102E", "#1E7A4C", "#F2C14E", "#FFF8E7"], USED = "#5E8C7A";
var rot = 0, spinning = false, called = [];
function paint(current) {
var stops = [], i;
for (i = 0; i < N; i++) stops.push((called.indexOf(i) >= 0 ? USED : COLORS[i % 4]) + " " + (i * W) + "deg " + ((i + 1) * W) + "deg");
$("wheel").style.background = "conic-gradient(" + stops.join(",") + ")";
$("left").textContent = N - called.length;
$("count").innerHTML = "Spin <b>" + called.length + "</b> of " + SPIN_TARGET + " planned";
var ol = $("called"); ol.innerHTML = "";
called.slice().reverse().forEach(function (idx, k) {
var li = document.createElement("li"), b = document.createElement("b"), s = document.createElement("span");
b.textContent = called.length - k; s.textContent = PHRASES[idx]; li.appendChild(b); li.appendChild(s); ol.appendChild(li);
});
var p = $("phrase");
if (current === null || current === undefined) { p.className = "idle"; p.textContent = called.length ? "Spinning…" : "Press spin to call the first phrase."; }
else { p.className = ""; p.textContent = "“" + PHRASES[current] + "”"; }
$("spin").textContent = called.length >= N ? "All called!" : (spinning ? "Spinning…" : "Spin the wheel");
$("spin").disabled = spinning || called.length >= N;
}
$("spin").addEventListener("click", function () {
if (spinning) return;
var rem = []; for (var i = 0; i < N; i++) if (called.indexOf(i) < 0) rem.push(i);
if (!rem.length) return;
var pick = rem[Math.floor(Math.random() * rem.length)];
var base = Math.ceil(rot / 360) * 360;
rot = base + 1800 + ((360 - (pick + 0.5) * W) % 360);
spinning = true; $("wheel").style.transform = "rotate(" + rot + "deg)"; paint(null);
setTimeout(function () { spinning = false; called.push(pick); paint(pick); }, 4700);
});
$("newgame").addEventListener("click", function () { if (spinning) return; called = []; paint(null); });
paint(null);
}
})();
</script>
</body>
</html>



