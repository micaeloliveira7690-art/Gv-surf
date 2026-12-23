<!doctype html>
<html lang="pt-BR">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>GV SURF — NO COIN</title>
<style>
:root{--bg:#081323;--panel:#10243b;--cyan:#27d9ff;--gold:#ffd34e;--muted:#9eb3c9}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at top,#163b5c,#07111f 65%);color:#fff;font-family:system-ui,Arial;min-height:100vh}
header{display:flex;align-items:center;justify-content:space-between;padding:14px 4%;border-bottom:1px solid #ffffff20;background:#07111dcc;position:sticky;top:0;z-index:3}
.logo{font-weight:1000;font-size:clamp(20px,4vw,30px);letter-spacing:1px;color:var(--cyan);text-shadow:0 0 16px #27d9ff66}.logo span{color:var(--gold)}
button,input{font:inherit}button{border:0;border-radius:12px;padding:11px 16px;font-weight:800;color:#07111f;background:var(--cyan);cursor:pointer}button:hover{filter:brightness(1.12);transform:translateY(-1px)}button.secondary{background:#28445f;color:white}button.gold{background:var(--gold)}button.danger{background:#ff6478;color:#26030a}.wrap{max-width:1050px;margin:auto;padding:22px 16px}
.hero{text-align:center;padding:26px 12px 16px}.hero h1{font-size:clamp(30px,6vw,54px);margin:0;color:white}.hero p{color:var(--muted);margin:8px 0 0}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px;margin:20px 0}.card{background:linear-gradient(145deg,#15324d,#0d1e32);border:1px solid #ffffff18;border-radius:18px;padding:18px;box-shadow:0 12px 30px #0003}.card h3{margin:0 0 8px}.card p{color:var(--muted);font-size:14px}.big{font-size:32px}.row{display:flex;gap:9px;align-items:center;flex-wrap:wrap}.space{justify-content:space-between}.hidden{display:none!important}.tag{display:inline-block;border:1px solid #ffffff25;border-radius:30px;padding:5px 10px;color:var(--gold);font-size:12px;font-weight:800}
#gameArea{max-width:680px;margin:12px auto;background:#09111e;border:2px solid #28506c;border-radius:20px;overflow:hidden;position:relative}
canvas{display:block;width:100%;height:auto;background:#122b40;touch-action:none}
.hud{position:absolute;top:10px;left:10px;right:10px;display:flex;justify-content:space-between;pointer-events:none;font-weight:900;text-shadow:0 2px 4px #000}
.overlay{position:absolute;inset:0;background:#06111ddd;display:flex;align-items:center;justify-content:center;text-align:center;padding:20px}
.overlayBox{max-width:420px}.overlay h2{font-size:30px;margin:8px}.overlay p{color:#d1e1ef}
.controls{display:flex;justify-content:center;gap:10px;margin:12px;flex-wrap:wrap}.controls button{min-width:65px}
input{background:#071523;border:1px solid #41617c;color:white;border-radius:10px;padding:11px;min-width:0;width:100%}
label{font-size:13px;color:var(--muted);display:block;margin:8px 0 4px}.notice{padding:12px;border-radius:12px;background:#17344b;color:#d9f5ff;margin:10px 0;font-size:14px}
.item{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 0;border-bottom:1px solid #ffffff16}.item:last-child{border:0}
footer{text-align:center;color:#8299af;font-size:12px;padding:25px}
</style>
</head>
<body>
<header><div class="logo">GV <span>SURF</span> ⚡</div><div class="row"><span class="tag" id="coinTag">🪙 0</span><button class="secondary" onclick="show('settings')">⚙️ Configurações</button><button class="secondary" onclick="show('lobby')">Lobby</button></div></header>
<main class="wrap">
<section id="lobby">
 <div class="hero"><div class="tag">DESAFIO NO COIN</div><h1>GV SURF</h1><p>Corra, desvie e prove que consegue ficar sem pegar nenhuma moeda.</p></div>
 <div class="grid">
  <div class="card"><div class="big">🏃</div><h3>No Coin</h3><p>Corra o máximo possível sem coletar moedas. Pegou uma? A tentativa termina.</p><button onclick="startGame('solo')">Jogar No Coin</button></div>
  <div class="card"><div class="big">⚔️</div><h3>X1</h3><p>Desafie um robô. Quem sobreviver mais tempo vence.</p><button class="gold" onclick="startGame('bot')">X1 contra robô</button></div>
  <div class="card"><div class="big">🛒</div><h3>Loja de skins</h3><p>Escolha seu visual e desbloqueie skins com moedas.</p><button class="secondary" onclick="show('shop');renderShop()">Abrir loja</button></div>
  <div class="card"><div class="big">🏆</div><h3>Ranking</h3><p>Veja os melhores resultados registrados neste navegador.</p><button class="secondary" onclick="show('ranking');renderRanking()">Ver ranking</button></div>
  <div class="card"><div class="big">🎁</div><h3>Códigos</h3><p>Resgate códigos promocionais criados pela administração.</p><button class="secondary" onclick="show('codes')">Resgatar código</button></div>
  <div class="card"><div class="big">👑</div><h3>Painel ADM</h3><p>Área restrita para o dono e administradores.</p><button class="gold" onclick="show('adminLogin')">Entrar no painel</button></div>
 </div>
 <div class="card"><h3>👥 Jogar com amigos</h3><p>Crie um convite para compartilhar. Este protótipo gera um código de sala demonstrativo; partidas online reais precisam de servidor.</p><div class="row"><button class="secondary" onclick="makeInvite()">Criar convite</button><span id="inviteText" class="tag">Nenhum convite</span><button class="secondary" onclick="copyInvite()">Copiar</button></div></div>
</section>

<section id="game" class="hidden">
 <div class="row space"><h2 id="gameTitle">No Coin</h2><button class="secondary" onclick="goLobby()">Voltar ao lobby</button></div>
 <div id="gameArea"><canvas id="cv" width="600" height="760"></canvas><div class="hud"><span id="scoreHud">⏱ 0.0s</span><span id="coinHud">🪙 0</span></div>
 <div id="gameOverlay" class="overlay"><div class="overlayBox"><h2>Preparado?</h2><p>Use ← → para trocar de faixa, ↑ para pular e ↓ para deslizar. No celular, use os botões.</p><button onclick="beginRun()">Começar</button></div></div></div>
 <div class="controls" id="touchControls"><button class="secondary" onclick="move(-1)">◀</button><button onclick="jump()">PULAR ▲</button><button class="secondary" onclick="move(1)">▶</button><button class="secondary" onclick="slide()">▼ DESLIZAR</button></div>
 <p style="text-align:center;color:var(--muted);font-size:13px">Dica: desvie dos obstáculos e nunca encoste nas moedas.</p>
</section>

<section id="settings" class="hidden"><div class="row space"><h2>⚙️ Configurações</h2><button class="secondary" onclick="show('lobby')">Voltar</button></div><div class="card"><h3>Controles Touch</h3><p>Ative para mostrar os botões na tela do celular. Desative para esconder os botões.</p><div class="row"><button id="touchToggle" onclick="toggleTouch()">Touch: ATIVADO</button><span id="touchStatus" class="tag">Botões visíveis</span></div><div class="notice">A configuração fica salva neste aparelho. Mesmo com os botões escondidos, os controles de teclado continuam funcionando.</div></div></section>
<section id="shop" class="hidden"><div class="row space"><h2>🛒 Loja</h2><button class="secondary" onclick="show('lobby')">Voltar</button></div><div class="notice">As moedas são usadas para comprar skins. Você começa com 250 moedas de demonstração.</div><div id="shopList" class="card"></div></section>
<section id="ranking" class="hidden"><div class="row space"><h2>🏆 Ranking No Coin</h2><button class="secondary" onclick="show('lobby')">Voltar</button></div><div id="rankingList" class="card"></div></section>
<section id="codes" class="hidden"><div class="row space"><h2>🎁 Resgatar código</h2><button class="secondary" onclick="show('lobby')">Voltar</button></div><div class="card"><label>Digite seu código</label><input id="redeemInput" placeholder="Ex.: GVSURF100"><br><br><button onclick="redeem()">Resgatar</button><div id="redeemMsg" class="notice hidden"></div></div></section>
<section id="adminLogin" class="hidden"><div class="row space"><h2>👑 Acesso administrativo</h2><button class="secondary" onclick="show('lobby')">Voltar</button></div><div class="card"><p>Entre com o PIN do dono para abrir o painel.</p><label>PIN administrativo</label><input id="adminPin" type="password" placeholder="PIN"><br><br><button class="gold" onclick="loginAdmin()">Entrar</button><div id="loginMsg" class="notice hidden"></div><p style="font-size:12px">Protótipo: PIN inicial <b>GV2026</b>. Altere no painel. Em uma versão online, o acesso precisa ser validado no servidor.</p></div></section>
<section id="admin" class="hidden"><div class="row space"><h2>👑 Painel do dono / ADM</h2><button class="secondary" onclick="show('lobby')">Sair</button></div>
 <div class="grid">
  <div class="card"><h3>🎁 Criar código</h3><label>Nome do código</label><input id="newCode" placeholder="GVSURF100"><label>Recompensa em moedas</label><input id="codeAmount" type="number" value="100"><br><br><button onclick="createCode()">Criar código</button></div>
  <div class="card"><h3>👕 Criar skin</h3><label>Nome da skin</label><input id="skinName" placeholder="GV Neon"><label>Preço em moedas</label><input id="skinPrice" type="number" value="300"><label>Cor (hex)</label><input id="skinColor" value="#27d9ff"><br><br><button onclick="createSkin()">Criar skin</button></div>
  <div class="card"><h3>🔐 Segurança</h3><label>Novo PIN do painel</label><input id="newPin" type="password" placeholder="Novo PIN"><br><br><button class="danger" onclick="changePin()">Alterar PIN</button><p style="font-size:12px">Somente quem conhece o PIN consegue abrir este painel neste protótipo.</p></div>
 </div><div class="card"><h3>Itens administrativos</h3><div id="adminItems"></div></div>
</section>
</main>
<footer>GV SURF — protótipo demonstrativo. Não é um produto oficial da Subway Surfers.</footer>
<script>
const $=id=>document.getElementById(id);
const defaults={coins:250,pin:'GV2026',skins:[{id:'base',name:'GV Clássico',price:0,color:'#27d9ff'},{id:'gold',name:'GV Dourado',price:150,color:'#ffd34e'},{id:'pink',name:'GV Rosa',price:200,color:'#ff65b7'}],owned:['base'],selected:'base',codes:{},used:[],scores:[]};
let data;try{data=JSON.parse(localStorage.getItem('gvsurf'))||defaults}catch(e){data=defaults}
function save(){localStorage.setItem('gvsurf',JSON.stringify(data));$('coinTag').textContent='🪙 '+data.coins;if($('touchControls'))$('touchControls').classList.toggle('hidden',data.touchEnabled===false);if($('touchToggle')){$('touchToggle').textContent='Touch: '+(data.touchEnabled===false?'DESATIVADO':'ATIVADO');$('touchToggle').className=data.touchEnabled===false?'secondary':'gold';$('touchStatus').textContent=data.touchEnabled===false?'Botões escondidos':'Botões visíveis'}}
function toggleTouch(){data.touchEnabled=data.touchEnabled===false;save()}
function show(id){['lobby','game','shop','ranking','codes','adminLogin','admin','settings'].forEach(x=>$(x).classList.toggle('hidden',x!==id));}
if(typeof data.touchEnabled==='undefined')data.touchEnabled=true;
save();
let mode='solo',running=false,elapsed=0,coins=0,lane=1,obstacles=[],last=0,raf=0,jumpUntil=0,slideUntil=0,failed=false,botScore=0;
const cv=$('cv'),ctx=cv.getContext('2d');
function startGame(m){mode=m;$('gameTitle').textContent=m==='bot'?'X1 contra robô':'Desafio No Coin';show('game');$('gameOverlay').classList.remove('hidden');$('gameOverlay').innerHTML='<div class="overlayBox"><h2>Preparado?</h2><p>Desvie dos obstáculos e não pegue moedas!</p><button onclick="beginRun()">Começar</button></div>';draw()}
function beginRun(){cancelAnimationFrame(raf);running=true;failed=false;elapsed=0;coins=0;lane=1;obstacles=[];last=performance.now();jumpUntil=slideUntil=0;$('gameOverlay').classList.add('hidden');raf=requestAnimationFrame(loop)}
function move(d){if(running)lane=Math.max(0,Math.min(2,lane+d))}
function jump(){if(running)jumpUntil=elapsed+0.75}
function slide(){if(running)slideUntil=elapsed+0.65}
window.addEventListener('keydown',e=>{if(e.key==='ArrowLeft'||e.key==='a')move(-1);if(e.key==='ArrowRight'||e.key==='d')move(1);if(e.key==='ArrowUp'||e.key===' ')jump();if(e.key==='ArrowDown'||e.key==='s')slide()});
let touchStart=null;cv.addEventListener('pointerdown',e=>{if(e.pointerType==='touch')touchStart={x:e.clientX,y:e.clientY}});cv.addEventListener('pointerup',e=>{if(!touchStart||!running)return;let dx=e.clientX-touchStart.x,dy=e.clientY-touchStart.y;if(Math.abs(dx)>25||Math.abs(dy)>25){if(Math.abs(dx)>Math.abs(dy))move(dx>0?1:-1);else if(dy<0)jump();else slide()}touchStart=null});
function spawn(){let r=Math.random(),type=r<.53?'barrier':r<.78?'coin':'overhead';obstacles.push({lane:Math.floor(Math.random()*3),y:-60,type,hit:false})}
function loop(now){if(!running)return;let dt=Math.min(.04,(now-last)/1000);last=now;elapsed+=dt;if(Math.random()<dt*1.5)spawn();obstacles.forEach(o=>o.y+=250*dt);for(let o of obstacles){if(o.hit||o.y<570||o.y>680||o.lane!==lane)continue;let safeJump=elapsed<jumpUntil,safeSlide=elapsed<slideUntil;if(o.type==='coin'){o.hit=true;coins++;endRun(true);return}else if((o.type==='barrier'&&!safeJump)||(o.type==='overhead'&&!safeSlide)){o.hit=true;endRun(false);return}else{o.hit=true}}
obstacles=obstacles.filter(o=>o.y<800);$('scoreHud').textContent='⏱ '+elapsed.toFixed(1)+'s';$('coinHud').textContent='🪙 '+coins;draw();raf=requestAnimationFrame(loop)}
function draw(){ctx.clearRect(0,0,600,760);let g=ctx.createLinearGradient(0,0,0,760);g.addColorStop(0,'#183d59');g.addColorStop(1,'#081522');ctx.fillStyle=g;ctx.fillRect(0,0,600,760);
ctx.fillStyle='#25394b';ctx.beginPath();ctx.moveTo(105,0);ctx.lineTo(495,0);ctx.lineTo(580,760);ctx.lineTo(20,760);ctx.closePath();ctx.fill();
ctx.strokeStyle='#8ba8b8';ctx.lineWidth=5;for(let x of [235,365]){ctx.beginPath();ctx.moveTo(300+(x-300)*.45,0);ctx.lineTo(x,760);ctx.stroke()}
for(let y=0;y<760;y+=70){ctx.strokeStyle='#ffffff13';ctx.beginPath();ctx.moveTo(110,y);ctx.lineTo(490,y);ctx.stroke()}
obstacles.forEach(o=>{let x=170+o.lane*130;ctx.font='42px sans-serif';ctx.textAlign='center';ctx.fillText(o.type==='coin'?'🪙':o.type==='barrier'?'🚧':'🚇',x,o.y)});
let x=170+lane*130;let skin=data.skins.find(s=>s.id===data.selected)||data.skins[0];ctx.fillStyle=skin.color;ctx.beginPath();ctx.roundRect(x-24,600-(elapsed<jumpUntil?65:0),48,65,13);ctx.fill();ctx.fillStyle='#07111f';ctx.fillRect(x-14,615-(elapsed<jumpUntil?65:0),8,8);ctx.fillRect(x+6,615-(elapsed<jumpUntil?65:0),8,8);ctx.fillStyle='#fff';ctx.font='bold 14px sans-serif';ctx.fillText('GV',x,650-(elapsed<jumpUntil?65:0));if(elapsed<slideUntil){ctx.fillStyle=skin.color;ctx.fillRect(x-35,650,70,20)}}
function endRun(hitCoin){running=false;cancelAnimationFrame(raf);let msg=hitCoin?'Você pegou uma moeda!':'Você bateu em um obstáculo!';let title=hitCoin?'NO COIN QUEBRADO':'FIM DE JOGO';if(mode==='bot')botScore=elapsed;data.scores.push({name:'Você',time:elapsed,mode:mode==='bot'?'X1':'No Coin',date:Date.now()});data.scores.sort((a,b)=>b.time-a.time);data.scores=data.scores.slice(0,20);save();$('gameOverlay').classList.remove('hidden');$('gameOverlay').innerHTML=`<div class="overlayBox"><div class="tag">${title}</div><h2>${elapsed.toFixed(1)} segundos</h2><p>${msg}</p><p>Tempo sem moeda: <b>${elapsed.toFixed(1)}s</b></p><button onclick="beginRun()">Tentar novamente</button> <button class="secondary" onclick="goLobby()">Voltar ao lobby</button></div>`}
function goLobby(){running=false;cancelAnimationFrame(raf);show('lobby')}
function renderShop(){$('shopList').innerHTML=data.skins.map(s=>`<div class="item"><div><b style="color:${s.color}">● ${s.name}</b><div style="font-size:12px;color:#9eb3c9">${s.price===0?'Grátis':s.price+' moedas'}</div></div><div>${data.selected===s.id?'<span class="tag">Equipado</span>':data.owned.includes(s.id)?`<button onclick="equip('${s.id}')">Equipar</button>`:`<button onclick="buy('${s.id}')">Comprar</button>`}</div></div>`).join('')}
function buy(id){let s=data.skins.find(x=>x.id===id);if(!s||data.owned.includes(id))return;if(data.coins<s.price){alert('Moedas insuficientes!');return}data.coins-=s.price;data.owned.push(id);data.selected=id;save();renderShop()}
function equip(id){if(data.owned.includes(id)){data.selected=id;save();renderShop()}}
function renderRanking(){let arr=data.scores.slice().sort((a,b)=>b.time-a.time);$('rankingList').innerHTML=arr.length?arr.map((s,i)=>`<div class="item"><b>#${i+1} ${s.name}</b><span>${s.time.toFixed(1)}s · ${s.mode}</span></div>`).join(''):'Ainda não há resultados. Jogue uma partida!'}
function redeem(){let c=$('redeemInput').value.trim().toUpperCase(),m=$('redeemMsg');m.classList.remove('hidden');if(!data.codes[c])m.textContent='Código inválido.';else if(data.used.includes(c))m.textContent='Esse código já foi usado.';else{data.coins+=data.codes[c];data.used.push(c);save();m.textContent='Código resgatado! Você ganhou '+data.codes[c]+' moedas.'}}
function loginAdmin(){let m=$('loginMsg');m.classList.remove('hidden');if($('adminPin').value===data.pin){show('admin');renderAdmin()}else m.textContent='PIN incorreto.'}
function createCode(){let c=$('newCode').value.trim().toUpperCase(),v=Math.max(1,Number($('codeAmount').value));if(!c)return alert('Digite um código.');data.codes[c]=v;save();renderAdmin();alert('Código criado!')}
function createSkin(){let n=$('skinName').value.trim(),p=Math.max(0,Number($('skinPrice').value)),color=$('skinColor').value;if(!n)return alert('Digite o nome da skin.');let id='skin'+Date.now();data.skins.push({id,name:n,price:p,color:/^#[0-9a-f]{6}$/i.test(color)?color:'#27d9ff'});save();renderAdmin();alert('Skin criada!')}
function changePin(){let p=$('newPin').value;if(p.length<4)return alert('Use pelo menos 4 caracteres.');data.pin=p;save();alert('PIN alterado.')}
function renderAdmin(){$('adminItems').innerHTML='<b>Códigos:</b> '+(Object.keys(data.codes).map(c=>c+' ('+data.codes[c]+' moedas)').join(', ')||'nenhum')+'<hr><b>Skins:</b> '+data.skins.map(s=>s.name).join(', ')}
let invite='';function makeInvite(){invite='GV-'+Math.random().toString(36).slice(2,8).toUpperCase();$('inviteText').textContent=invite}function copyInvite(){if(!invite)return alert('Crie um convite primeiro.');navigator.clipboard?.writeText(invite);alert('Convite: '+invite)}
</script>
</body></html>
