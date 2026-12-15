# ai-hierarchy
<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Hierarchy of AI Technologies</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#EEF2FA;--card:#fff;--ink:#14213D;--mute:#56607A;--line:#D5DCEB;
--ai:#2B59C3;--ml:#1F9E89;--dl:#C98F00;--gen:#D64550;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0F1626;--card:#18223A;--ink:#E8EDF7;--mute:#9AA6C2;--line:#2A3657;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0F1626;--card:#18223A;--ink:#E8EDF7;--mute:#9AA6C2;--line:#2A3657;color-scheme:dark}
*{box-sizing:inherit}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Outfit","Segoe UI",Tahoma,sans-serif;line-height:1.7}
main{max-width:760px;margin:0 auto;padding:24px 18px 48px}
h1{font-size:clamp(1.8rem,5vw,2.5rem);line-height:1.2;margin:8px 0 8px}
h2{font-size:1.4rem;margin:40px 0 12px}
p{margin:0 0 12px}
.lead{color:var(--mute);margin-bottom:20px}
.hero{display:grid;gap:18px;align-items:center}
@media(min-width:700px){.hero{grid-template-columns:1fr 1fr}}
svg{width:100%;max-width:340px;display:block;margin:auto}
svg circle{cursor:pointer;stroke-width:3;transition:fill-opacity .2s}
svg circle:focus{outline:none;stroke-width:6}
svg text{font-family:inherit;font-weight:700;pointer-events:none}
#info{background:var(--card);border:1px solid var(--line);border-left:6px solid var(--ai);border-radius:14px;padding:16px 18px;min-height:190px}
#info h3{margin:0 0 6px;font-size:1.2rem}
#info .ex{color:var(--mute);font-size:.95rem}
.rule{background:var(--card);border-radius:14px;padding:16px 18px;font-weight:600;text-align:center;border:1px dashed var(--line)}
.wrap{overflow-x:auto;border:1px solid var(--line);border-radius:14px;background:var(--card)}
table{border-collapse:collapse;width:100%;min-width:560px;font-size:.95rem}
th,td{padding:10px 12px;border-bottom:1px solid var(--line);text-align:left;vertical-align:top}
th{background:color-mix(in srgb,var(--ai) 12%,transparent)}
tr:last-child td{border-bottom:0}
.q{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:14px 16px;margin-bottom:12px}
.q p{font-weight:600}
.q button{font:inherit;margin:4px 6px 4px 0;padding:6px 14px;border-radius:20px;border:1px solid var(--line);background:transparent;color:var(--ink);cursor:pointer}
.q button.ok{background:var(--ml);color:#fff;border-color:var(--ml)}
.q button.no{background:var(--gen);color:#fff;border-color:var(--gen)}
.fb{font-size:.9rem;color:var(--mute);margin-top:6px}
button:focus-visible{outline:3px solid var(--ai);outline-offset:2px}
footer{margin-top:40px;color:var(--mute);font-size:.85rem;text-align:center}
</style>
</head>
<body>
<main>
<h1>Hierarchy of AI Technologies</h1>
<p class="lead">Four terms we hear every day, but they are not separate things: each one sits inside the one before it. Tap any circle to learn more.</p>

<section class="hero">
<svg viewBox="0 0 320 320" role="group" aria-label="Nested circles showing how AI, ML, DL and GenAI relate">
<circle data-k="ai" cx="160" cy="160" r="150" fill="var(--ai)" fill-opacity=".14" stroke="var(--ai)" tabindex="0"/>
<circle data-k="ml" cx="160" cy="190" r="115" fill="var(--ml)" fill-opacity=".16" stroke="var(--ml)" tabindex="0"/>
<circle data-k="dl" cx="160" cy="220" r="80" fill="var(--dl)" fill-opacity=".18" stroke="var(--dl)" tabindex="0"/>
<circle data-k="gen" cx="160" cy="250" r="45" fill="var(--gen)" fill-opacity=".22" stroke="var(--gen)" tabindex="0"/>
<text x="160" y="48" text-anchor="middle" fill="var(--ai)" font-size="20">AI</text>
<text x="160" y="110" text-anchor="middle" fill="var(--ml)" font-size="19">ML</text>
<text x="160" y="175" text-anchor="middle" fill="var(--dl)" font-size="18">DL</text>
<text x="160" y="256" text-anchor="middle" fill="var(--gen)" font-size="16">GenAI</text>
</svg>
<div id="info" aria-live="polite"></div>
</section>

<h2>The Golden Rule</h2>
<p class="rule">AI includes machine learning, within machine learning is deep learning, and within deep learning there is generative AI.</p>

<h2>Neural Network</h2>
<div class="q">
<p>A system modeled after the workings of the nerve cells (neurons) of the human brain. It connects many neurons to learn from data and make complex judgments, and it is the core technology supporting recent advances in AI.</p>
<p style="font-weight:400">It is built from simple parts connected in layers: the <b>Input layer</b>, two or more <b>Hidden layers</b>, and the <b>Output layer</b>.</p>
<div class="fb">Note: AI can analyze photos of crops to tell healthy crops from diseased ones, but it needs to learn from image data showing both. It may make mistakes when it meets something unfamiliar or rarely included in its training data.</div>
</div>

<h2>Quick Comparison</h2>
<div class="wrap"><table>
<tr><th>Level</th><th>Idea</th><th>How it works</th><th>Examples</th></tr>
<tr><td>AI</td><td>A general term for technologies that reproduce intelligent human behavior</td><td>A broad field with many specialized technologies as nested categories</td><td>Speech recognition, image recognition, translation</td></tr>
<tr><td>ML</td><td>Learns patterns from data</td><td>Does not rely only on fixed, hand-written rules</td><td>Spam filters, product recommendations</td></tr>
<tr><td>DL</td><td>Advanced learning within ML</td><td>Neural networks and large-scale data</td><td>Image analysis for autonomous driving, speech synthesis</td></tr>
<tr><td>GenAI</td><td>Generates new data</td><td>Uses deep learning to produce text, images, audio and programs</td><td>ChatGPT, image-generation AI</td></tr>
</table></div>

<h2>Test Yourself</h2>
<div id="quiz"></div>

<footer>A research project for Programming and Artificial Intelligence</footer>
</main>
<script>
const D={
ai:["AI (Artificial Intelligence)","A general term for technologies that reproduce or perform intelligent human behavior on a computer, such as learning, reasoning and judgment. It is a broad field that includes many specialized technologies as a series of nested categories.","Examples: speech recognition, image recognition, translation. Today’s AI is narrow: it is expert at one task only."],
ml:["ML (Machine Learning)","One of the learning technologies that makes AI work. It learns patterns from data to make predictions and judgments, and it does not rely only on fixed, hand-written rules.","Examples: spam filters, product recommendations."],
dl:["DL (Deep Learning)","An advanced technology within machine learning that uses neural networks. It learns complex patterns using large-scale data.","Examples: image analysis for autonomous driving, speech synthesis."],
gen:["GenAI (Generative AI)","AI technology that uses deep learning to generate new data such as text, images, audio and programs (apps). You give it a prompt and it produces the result.","Examples: ChatGPT, image-generation AI."]};
const C={ai:"--ai",ml:"--ml",dl:"--dl",gen:"--gen"};
const info=document.getElementById("info");
function show(k){const[t,a,b]=D[k];info.style.borderLeftColor=`var(${C[k]})`;
info.innerHTML=`<h3 style="color:var(${C[k]})">${t}</h3><p>${a}</p><p class="ex">${b}</p>`;}
document.querySelectorAll("svg circle").forEach(c=>{
c.addEventListener("click",()=>show(c.dataset.k));
c.addEventListener("keydown",e=>{if(e.key==="Enter"||e.key===" "){e.preventDefault();show(c.dataset.k)}});});
show("ai");
const Q=[
["Which term is the broadest?",["DL","AI","GenAI"],1,"AI is the umbrella that includes all the others."],
["Which of these is an example of machine learning?",["ChatGPT","A spam filter"],1,"It learns patterns from data instead of relying only on fixed rules."],
["Today’s AI is described as:",["Narrow: expert at one task only","Able to think about everything like a human"],0,"Today’s AI is narrow, or more specialized."],
["What does generative AI produce?",["Only multiplication tables","Text, images, audio and programs"],1,"It uses deep learning to generate new data."]];
const qz=document.getElementById("quiz");
Q.forEach(([p,o,r,why])=>{const d=document.createElement("div");d.className="q";
d.innerHTML=`<p>${p}</p>`;const fb=document.createElement("div");fb.className="fb";
o.forEach((t,i)=>{const b=document.createElement("button");b.textContent=t;
b.onclick=()=>{d.querySelectorAll("button").forEach(x=>x.className="");
b.className=i===r?"ok":"no";fb.textContent=i===r?"Correct. "+why:"Try again.";};
d.appendChild(b);});d.appendChild(fb);qz.appendChild(d);});
</script>
</body>
</html>
