# EB-DOS-ALEM-O-
Alemão tá na área.
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>EB Manager</title>
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>⏫</text></svg>">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#12062b;--side:#4a14c8;--side2:#3a0fa0;--card:rgba(255,255,255,.12);--sub:#cdbcff;--gold:#ffd84a;--gold2:#f0a800;--line:rgba(255,255,255,.3);box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
:root[data-theme="light"]{--bg:#efe9ff}
@media (prefers-color-scheme: dark){:root:not([data-theme="light"]){--bg:#12062b}}
*{box-sizing:border-box}
html,body{height:100%;margin:0}
body{background:var(--bg);color:#fff;font-family:Fredoka,system-ui,sans-serif;overflow-x:hidden}
button{font-family:inherit}
.btn.g{background:rgba(255,255,255,.18);color:#fff;border-bottom-color:rgba(0,0,0,.3)}
aside{position:fixed;left:0;top:0;bottom:0;width:300px;background:linear-gradient(180deg,var(--side),var(--side2));display:flex;flex-direction:column;z-index:20;transition:transform .25s;padding-top:env(safe-area-inset-top,0px)}
.scroll{flex:1;overflow-y:auto;padding:16px 16px 8px}
.head{display:flex;align-items:center;gap:12px;padding-bottom:14px;border-bottom:2px dashed var(--line);margin-bottom:14px}
.logo{width:48px;height:48px;border-radius:14px;background:rgba(0,0,0,.3);display:grid;place-items:center;font-size:26px;color:var(--gold)}
.head h2{margin:0;font-size:22px;flex:1}
.x{background:none;border:0;color:var(--sub);font-size:26px;display:none;cursor:pointer}
.prof{border:2px solid rgba(255,255,255,.25);background:rgba(0,0,0,.25);border-radius:20px;padding:14px}
.who{display:flex;gap:12px;align-items:center;margin-bottom:12px}
.av{width:46px;height:46px;border-radius:12px;border:2px solid var(--gold);background:#4a5a2a;display:grid;place-items:center;font-size:24px}
.who b{display:block;font-size:17px}.who small{color:var(--sub);font-size:13px}
.up{width:100%;text-align:left;background:linear-gradient(#ffe36b,#f4b000);border:0;border-bottom:4px solid #b57c00;border-radius:14px;padding:10px 12px;color:#3a2800;display:flex;gap:10px;align-items:center;cursor:pointer;font-size:14px}
.up span:first-child{font-size:24px}.up b{display:block;font-size:16px}
.search{margin:14px 0;display:flex;gap:10px;align-items:center;background:rgba(0,0,0,.28);border:2px solid rgba(255,255,255,.2);border-radius:16px;padding:10px 14px}
.search input{background:none;border:0;outline:0;color:#fff;font:inherit;width:100%;font-size:16px}
.search input::placeholder{color:var(--sub)}
.sec-t{display:flex;justify-content:space-between;align-items:center;color:var(--gold);font-weight:700;font-size:15px;margin:12px 4px 8px;cursor:pointer;user-select:none;gap:6px}
.sec-t span{flex:1}
.sec-t i{font-style:normal;transition:transform .2s;color:var(--sub)}
.sec.closed .sec-t i{transform:rotate(-90deg)}.sec.closed .grid{display:none}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}
.grid.s{grid-template-columns:repeat(4,1fr)}
.it{background:var(--card);border:0;border-radius:14px;color:#fff;font-size:13px;padding:12px 4px;min-height:78px;display:flex;flex-direction:column;align-items:center;gap:6px;text-align:center;cursor:pointer;position:relative;line-height:1.15}
.it:hover,.it.on{background:rgba(255,255,255,.25)}
.it em{font-style:normal;font-size:22px}
.s .it{min-height:64px;font-size:12px;background:rgba(0,0,0,.2);border:2px solid rgba(255,255,255,.2)}
.new{position:absolute;top:4px;right:4px;background:#2ecc71;color:#fff;font-size:9px;font-weight:700;padding:1px 6px;border-radius:8px}
.ctl{position:absolute;top:2px;left:2px;display:none;gap:2px}
.ed .ctl{display:flex}
.ctl b{background:#000a;border-radius:6px;font-size:11px;width:20px;height:20px;display:grid;place-items:center}
.add{border:2px dashed var(--line);background:none;opacity:.9}
.mini{background:rgba(0,0,0,.35);border:0;color:#fff;border-radius:8px;padding:2px 7px;font-size:12px;cursor:pointer;display:none}
.ed .mini{display:inline-block}
.home{display:flex;gap:12px;align-items:center;width:100%;margin-top:12px;background:rgba(0,0,0,.25);border:2px solid rgba(255,255,255,.25);border-radius:14px;color:#fff;font-size:18px;font-weight:600;padding:12px;cursor:pointer}
.home span:first-child{color:var(--gold)}
.crown{display:none;margin-top:12px;background:linear-gradient(#ffe36b,#f4b000);color:#3a2800;border-radius:14px;padding:8px 12px;font-weight:700;font-size:14px;text-align:center}
.ed .crown{display:block}
.foot{border-top:2px dashed var(--line);padding:12px 12px;display:flex;justify-content:space-between;align-items:center}
.foot button{width:38px;height:38px;border-radius:50%;border:0;background:rgba(0,0,0,.3);color:#fff;font-size:17px;cursor:pointer}
.foot button.act{background:var(--gold);color:#3a2800}
.sep{width:1px;height:26px;background:var(--line)}
.fab{display:none!important;position:fixed;right:16px;bottom:calc(16px + env(safe-area-inset-bottom,0px));background:var(--side);color:#fff;border:0;border-radius:18px;padding:10px 18px;font-size:16px;z-index:10;cursor:pointer}
.toast{position:fixed;left:50%;bottom:90px;transform:translateX(-50%);background:#222;color:#fff;padding:10px 16px;border-radius:12px;opacity:0;transition:.3s;pointer-events:none;z-index:60}
.toast.show{opacity:1}
.mo{position:fixed;inset:0;background:#000a;z-index:50;display:none;align-items:center;justify-content:center;padding:16px}
.mo.show{display:flex}
.md{background:#2a0b6e;border:2px solid var(--gold2);border-radius:20px;padding:20px;width:100%;max-width:380px;max-height:90%;overflow:auto;color:#fff}
.md h3{margin:0 0 12px;color:var(--gold)}
.md label{display:block;font-size:13px;color:var(--sub);margin:10px 0 4px}
.md input{width:100%;padding:10px;border-radius:10px;border:2px solid rgba(255,255,255,.25);background:rgba(0,0,0,.3);color:#fff;font:inherit;font-size:16px}
.md input[type=color]{height:44px;padding:2px}
.row{display:flex;gap:8px;margin-top:16px;flex-wrap:wrap}

.btn{display:flex;align-items:center;justify-content:center;gap:10px;width:100%;background:linear-gradient(#ffe36b,#f4b000);color:#3a2800;border:0;border-bottom:5px solid #b57c00;border-radius:18px;padding:14px;font-size:19px;font-weight:700;cursor:pointer}
.btn.p{background:linear-gradient(#7c3aed,#5b21d6);color:#fff;border-bottom:0;box-shadow:0 4px 0 rgba(0,0,0,.25)}
body{background:#12062b radial-gradient(circle at 20% 10%,#2a0b6e55,transparent 60%);padding-top:calc(64px + env(safe-area-inset-top,0px));padding-bottom:calc(92px + env(safe-area-inset-bottom,0px))}
.bar{position:fixed;top:0;left:0;right:0;z-index:15;background:linear-gradient(90deg,#3d12b0,#240a66);padding:calc(12px + env(safe-area-inset-top,0px)) 16px 12px;display:flex;align-items:center;gap:18px;border-bottom:1px solid rgba(255,255,255,.12)}
.bar h1{margin:0;font-size:24px;flex:1}
.bar button{background:none;border:0;color:#fff;font-size:28px;cursor:pointer;position:relative;padding:0}
.bar b{position:absolute;top:-6px;right:-8px;background:#e53935;font-size:12px;width:20px;height:20px;border-radius:50%;display:grid;place-items:center}
.wrap{max-width:560px;margin:0 auto;padding:0 14px}
.hero{border:3px solid var(--gold2);border-radius:22px;background:#1b0752;padding:28px 20px 22px;margin:10px 0 16px;display:flex;flex-direction:column;gap:12px}
.tag{align-self:flex-start;border:2px dashed var(--gold);background:#4a1fc4;color:var(--gold);font-weight:700;border-radius:12px;padding:4px 14px;font-size:20px}
.hero h2{margin:8px 0 0;font-size:38px;line-height:1.1}
.hero p{margin:0;font-size:19px;line-height:1.6;color:#e5dcff}
.upd{border:1px solid rgba(255,255,255,.25);border-radius:16px;padding:14px;color:#d9ccff;font-size:16px;line-height:1.5}
.upd b{color:var(--gold)}
.box{border:2px solid rgba(255,255,255,.18);border-radius:26px;background:rgba(40,12,110,.7);padding:18px 16px;margin-bottom:18px}
.bh{display:flex;gap:14px;align-items:center;margin-bottom:16px}
.coin{flex:none;width:92px;height:92px;border-radius:50%;background:radial-gradient(#ffe36b,#f4b000);border:4px solid #d99a00;display:grid;place-items:center;font-size:42px;color:#2a0b6e}
.bh h3{margin:0 0 4px;font-size:30px}.bh p{margin:0;font-size:17px;color:var(--sub);line-height:1.4}
.tl{position:relative;margin-left:2px}
.tr{display:flex;gap:16px;padding-bottom:22px;position:relative}
.tr:not(:last-child)::before{content:"";position:absolute;left:45px;top:80px;bottom:-4px;width:5px;background:var(--c,#f4b000);opacity:.8}
.ti{flex:none;width:92px;height:92px;border-radius:22px;display:grid;place-items:center;font-size:38px;background:var(--c,#f4b000);border:2px solid rgba(255,255,255,.35)}
.tr h4{margin:2px 0 6px;font-size:21px;font-family:Inter,system-ui,sans-serif}
.tr h4 small{color:var(--sub);font-size:16px;margin-left:6px}
.tr p{margin:0;font-size:18px;line-height:1.45;color:#cdbcff;font-family:Inter,system-ui,sans-serif}
.us{border:2px solid rgba(255,255,255,.15);border-radius:22px;background:rgba(0,0,0,.15);padding:16px;margin-bottom:14px;display:flex;gap:14px}
.us>span{flex:none;width:76px;height:76px;border-radius:18px;background:#32108a;display:grid;place-items:center;font-size:32px}
.us h4{margin:0 0 8px;font-size:26px;line-height:1.15}
.us p{margin:0;font-size:19px;line-height:1.55;color:#cdbcff;font-family:Inter,system-ui,sans-serif}
.dir{background:linear-gradient(#fff,#ece6ff);color:#2a0b6e;border:3px solid var(--gold2);border-radius:28px;padding:26px 20px;margin-bottom:18px}
.dir .coin{margin:0 auto 14px;width:110px;height:110px}
.dir h3{text-align:center;font-size:38px;margin:0 0 14px;color:#3a0fa0}
.art{display:flex;gap:16px;align-items:flex-start;padding:16px 0;border-top:2px solid #ddd3fb;font-size:22px;line-height:1.5;font-family:Inter,system-ui,sans-serif}
.dir hr{border:0;border-top:3px dashed #cfc3f5;margin:0 0 4px}
.art b{flex:none;background:#4a1fc4;color:var(--gold);border:2px dashed var(--gold);border-radius:12px;padding:4px 10px;font-family:Fredoka,sans-serif}
.nav{position:fixed;left:0;right:0;bottom:0;z-index:15;background:#240a66;border-top:2px solid rgba(255,255,255,.2);display:flex;justify-content:space-around;align-items:flex-end;padding:10px 6px calc(10px + env(safe-area-inset-bottom,0px))}
.nav button{background:none;border:0;color:#e5dcff;display:flex;flex-direction:column;align-items:center;gap:4px;font-size:16px;font-weight:600;cursor:pointer;min-width:64px;position:relative}
.nav button em{font-style:normal;font-size:30px;line-height:1}
.nav button.on{color:var(--gold)}
.nav button.on::before{content:"";position:absolute;top:-12px;left:10%;right:10%;height:4px;background:var(--gold);border-radius:4px}
.nav .chat em{background:#6d3de0;border:2px solid #b79bff;border-radius:14px;padding:6px 12px;font-size:24px}
.nav .chat{font-size:14px;letter-spacing:1px}
.nav .shop{margin-top:-34px;font-size:14px;letter-spacing:1px}
.nav .shop em{width:100px;height:100px;border-radius:50%;background:radial-gradient(#ffe36b,#f4b000);border:5px solid #2a0b6e;box-shadow:0 0 0 3px #7a4d00;display:grid;place-items:center;font-size:44px;color:#2a0b6e}
.other{padding:30px 10px;text-align:center;color:var(--sub);font-size:20px}
aside{width:min(80vw,330px);transform:translateX(-100%)}
aside.open{transform:none;box-shadow:0 0 0 100vmax rgba(0,0,0,.55)}
.x{display:block}
.hero{gap:20px}.hero .btn+.btn{margin-top:4px}.upd{margin-top:8px}
.grid{gap:14px}.grid.s{gap:12px}.sec{margin-bottom:10px}.home{margin-top:18px}
.nav{gap:6px;padding-left:12px;padding-right:12px}.nav button{min-width:62px;margin:0 4px}
.foot{gap:6px;padding:14px 14px}.foot button{margin:0 2px}
.chs{display:flex;gap:8px;overflow-x:auto;padding:6px 0 12px}
.chb{flex:none;background:rgba(255,255,255,.12);border:2px solid transparent;color:#fff;border-radius:14px;padding:10px 16px;font-size:17px;cursor:pointer}
.chb.on{background:#6d3de0;border-color:#b79bff}
.msgs{background:rgba(0,0,0,.25);border:2px solid rgba(255,255,255,.15);border-radius:20px;padding:12px;height:calc(100vh - 330px);min-height:240px;overflow-y:auto;display:flex;flex-direction:column;gap:10px}
.msg{background:rgba(255,255,255,.1);border-radius:14px;padding:8px 12px;font-family:Inter,system-ui,sans-serif;font-size:16px;line-height:1.4;word-break:break-word}
.msg b{color:var(--gold);font-size:14px;display:block}.msg small{color:var(--sub);margin-left:6px;font-weight:400}
.send{display:flex;gap:8px;margin-top:10px}
.send input{flex:1;padding:12px;border-radius:14px;border:2px solid rgba(255,255,255,.25);background:rgba(0,0,0,.3);color:#fff;font:inherit;font-size:16px}
.empty{color:var(--sub);text-align:center;margin:auto;font-size:17px}
.in{width:100%;padding:12px;border-radius:12px;border:2px solid rgba(255,255,255,.25);background:rgba(0,0,0,.3);color:#fff;font:inherit;font-size:16px;font-family:Inter,system-ui,sans-serif}
.in option{color:#000}
.lb{display:block;font-size:14px;color:var(--sub);margin:14px 0 6px}
.li{display:flex;justify-content:space-between;align-items:center;gap:10px;background:rgba(255,255,255,.08);border-radius:14px;padding:12px 14px;margin-bottom:8px;font-family:Inter,system-ui,sans-serif;font-size:17px}
.li small{display:block;color:var(--sub);font-size:14px;margin-top:2px}
.li .mini{font-size:14px;padding:8px 12px;background:#6d3de0}
</style>
</head>
<body>
<aside id="side">
 <div class="scroll">
  <div class="head"><div class="logo" id="logo">⏫</div><h2 id="sname">EB Manager</h2><button class="x" onclick="tg(false)" aria-label="Fechar">✕</button></div>
  <div class="prof">
   <div class="who"><div class="av" id="av">🪖</div><div><b id="uname"></b><small id="urank"></small></div></div>
   <button class="up" onclick="toast('Subir de patente')"><span>💲</span><span><b>Subir de patente</b><small id="unext"></small></span></button>
  </div>
  <div class="crown">👑 Modo Criador ativo</div>
  <label class="search"><span>🔍</span><input id="q" placeholder="Para onde vamos?" oninput="f()"></label>
  <div id="menu"></div>
 </div>
 <div class="foot">
  <button onclick="toggleBell(this)" title="Notificações">🔕</button>
  <button onclick="location.reload()" title="Atualizar">🔄</button>
  <span class="sep"></span>
  <button class="act" id="tm" onclick="theme('dark')">🌙</button>
  <button id="tl" onclick="theme('light')">☀️</button>
  <span class="sep"></span>
  <button id="key" onclick="creatorBtn()" title="Criador">🔑</button>
  <button onclick="toast('Saindo…')" title="Sair">🚪</button>
 </div>
</aside>

<div class="bar"><button onclick="tg(true)" aria-label="Menu">☰</button><h1 id="title">Início</h1><button class="bell" id="bellTop" onclick="notifs()">🔔<b id="nb">3</b></button></div>
<div class="wrap" id="page"></div>
<nav class="nav"><button class="on" data-n="Início" onclick="go('Início')"><em>🏠</em>Início</button><button class="chat" data-n="Chat Geral" onclick="go('Chat Geral')"><em>💬</em>CHAT</button><button class="shop" data-n="Loja EBCOIN" onclick="go('Loja EBCOIN')"><em>💲</em>LOJA</button><button data-n="Histórico de Patentes" onclick="go('Histórico de Patentes')"><em>🎖️</em>Patente</button><button onclick="tg(true)"><em>☰</em>Menu</button></nav>
<div class="toast" id="t"></div>
<div class="mo" id="mo"><div class="md" id="md"></div></div>

<script>
var KEY='ebm_v1',PW='ebm_pw',CR='ebm_creator';
var def={name:'EB Manager',icon:'⏫',user:'podycast9',rank:'[SCMT] Subcomandante',next:'Sua próxima: [CMT] Comandante',color:'#4a14c8',
sec:[
{t:'Atalhos',s:1,it:[['Entregar','✅'],['Divisões','🛡️'],['CDP','⏳'],['Novidades','✨']]},
{t:'Minha carreira',it:[['Indique e Suba','🤝',1],['Códigos','🎟️'],['Loja EBCOIN','🪙'],['Minhas Compras','🧾'],['Capacitação (CDP)','⌛'],['Histórico de Patentes','📜']]},
{t:'Quartel',it:[['Chat Geral','#️⃣'],['Agenda','📅'],['Hierarquia','🗂️'],['Ranking','🏆'],['Estatísticas','📊'],['Registro de Ações','📋'],['Regras e Documentos','📖'],['Formulários','📝']]},
{t:'Comando',it:[['Entregar Patente','✅'],['Patentes nas Divisões','🛡️']]},
{t:'Ajuda',it:[['Novidades','✨'],['Bugs e Ideias','🐞']]}]};

var TL=[['#3a1f8a','👤','Todos os membros','','Meu Perfil, Hierarquia, Registro de Ações, Capacitação (CDP), Histórico de Patentes e Ranking.'],
['#f4b000','🎖️','[CT] Cadete ou mais','Exército Brasileiro','Entregar Patente (EB) e Patentes nas Divisões.'],
['#3b82f6','🔨','[3° SGT] Terceiro Sargento ou mais','R.T Revolução Trabalhista','Entregar Patente (RT).'],
['#f4b000','⭐','SGEX','','Painel SGEX: definir patente em qualquer grupo do Exército.'],
['#34c77b','🔑','WL','','Painel SRT: gerenciar as patentes da R.T.'],
['#3b82f6','🏢','CDE','','Painel CDE: patentes das divisões e batalhões.'],
['#ef6a4c','⚖️','CEE','','Painel CEE: administração disciplinar da Corregedoria do Exército.'],
['#ef6a4c','🛡️','Administrador do sistema','','Controle do Site, Servidor e avisos para todos.']];
var US=[['⌛','CDP, o tempo de espera','Depois de promovido, o militar espera um tempo (que muda com a patente) antes da próxima promoção. A aba Capacitação (CDP) mostra quem está esperando e quanto falta.'],
['📋','Registro de Ações','O registro de todas as ações do sistema. Abra qualquer registro para ver os detalhes completos, com a prova em imagem quando houver.'],
['🎖️','Entregar Patente','Adicione os nicks dos aprovados (2 a 15 por lote), informe o tipo de treino, anexe a imagem da Cunha (STS) como prova e envie. Você acompanha cada promoção sendo entregue em tempo real.'],
['🛡️','Patentes nas Divisões','Escolha a divisão, busque o membro e promova ou aceite o ingresso. Cada divisão tem a sua patente mínima.'],
['⭐','Painéis de setor (CDE, CEE, SGEX, SRT)','Busque o militar, escolha a nova patente e confirme com o motivo. A mudança vai direto para o grupo do Roblox.']];
var AR=['Use o sistema só para fins militares legítimos dentro do servidor.','Toda ação fica registrada com autor, horário e motivo: não há anonimato.','Informar motivo falso ou incompleto pode gerar punição disciplinar.','Promoção sem cunha válida como prova é revertida pelo Alto Comando.','Usar ferramenta restrita sem autorização leva à remoção imediata.','Abusar dos limites (cota por hora) suspende o acesso por um tempo.','Dúvidas ou problemas: abra um ticket no servidor de suporte.'];
var PUBLISHED=null; /* cole aqui a configuração exportada pelo Painel do Criador */
if(PUBLISHED&&PUBLISHED.sec)def=PUBLISHED;

var CH=['geral','avisos','divisões','treinos'],curCh='geral',DB=null,unsubCh=null;
function chat(){
 if($('mi')&&$('mi').dataset.ch===curCh)return;
 $('page').innerHTML='<div class="chs">'+CH.map(function(c){return '<button class="chb'+(c===curCh?' on':'')+'" onclick="openCh(\''+c+'\')">#'+c+'</button>'}).join('')+'</div><div class="msgs" id="msgs"><div class="empty">Carregando…</div></div><div class="send"><input id="mi" data-ch="'+curCh+'" placeholder="Mensagem em #'+curCh+'" onkeydown="if(event.key===\'Enter\')sendM()"><button class="btn" style="width:auto;padding:10px 18px" onclick="sendM()">➤</button></div>';
 loadCh();
}
function openCh(c){curCh=c;var m=$('mi');if(m)m.dataset.ch='';chat()}
function showMsgs(list){var b=$('msgs');if(!b)return;b.innerHTML=list.length?list.map(function(m){var t=new Date(m.t||0);return '<div class="msg"><b>'+esc(m.u||'?')+'<small>'+('0'+t.getHours()).slice(-2)+':'+('0'+t.getMinutes()).slice(-2)+'</small></b>'+esc(m.x||'')+'</div>'}).join(''):'<div class="empty">Nenhuma mensagem em #'+esc(curCh)+' ainda.<br>Seja o primeiro a escrever!</div>';b.scrollTop=b.scrollHeight}
function localMsgs(c){try{return JSON.parse(ls('ebm_chat_'+c))||[]}catch(e){return[]}}
function loadCh(){
 if(unsubCh){try{unsubCh()}catch(e){}unsubCh=null}
 var c=curCh;
 if(DB){try{unsubCh=DB.collection('chat/'+c+'/msgs').orderBy('t').limit(100).onSnapshot(function(sn){if(c!==curCh)return;showMsgs(sn.docs.map(function(d){return d.data()}))},function(){showMsgs(localMsgs(c))});return}catch(e){}}
 showMsgs(localMsgs(c));
}
function nick(cb){var n=ls('ebm_nick');if(n)return cb(n);ask('Seu nick no chat',[['Nick','','ex: podycast9']],function(v){var x=v[0].trim().slice(0,24);if(!x)return false;ls('ebm_nick',x);cb(x)})}
function sendM(){var i=$('mi'),x=i.value.trim();if(!x)return;nick(function(u){var m={u:isC?u+' 👑':u,x:x.slice(0,500),t:Date.now()},c=curCh;i.value='';
 if(DB){DB.collection('chat/'+c+'/msgs').doc(m.t+'_'+Math.random().toString(36).slice(2,6)).set(m).catch(function(){toast('Não consegui enviar')});return}
 var l=localMsgs(c);l.push(m);ls('ebm_chat_'+c,JSON.stringify(l.slice(-100)));showMsgs(l)})}
var RK=['Recruta','Cabo','Soldado','Terceiro Sargento','Segundo Sargento','Primeiro Sargento','Cadete','Aspirante Oficial','Segundo Tenente','Primeiro Tenente','Capitão','Major','Tenente Coronel','Coronel','General de Brigada','General de Divisão','General de Exército','Sub comandante','Comandante','Vice-presidente','Presidente','Elite militar','Elite secreta','Elite real','Marechal','Desenvolvedor'],MX=25;
var GR=[['🛠️ DESENVOLVIMENTO',[25]],['🏅 MARECHALATO',[24]],['🎖️ OFICIAIS DA ELITE',[23,22,21]],['🏛️ GOVERNO FEDERAL',[20,19]],['🎖️ ALTO COMANDO',[18,17]],['🏅 OFICIAIS-GENERAIS',[16,15,14]],['🏅 OFICIAIS SUPERIORES',[13,12,11]],['🎖️ OFICIAIS INTERMEDIÁRIOS',[10]],['🏅 OFICIAIS SUBALTERNOS',[9,8,7]],['⭐ PRAÇAS ESPECIAIS',[6]],['📋 GRADUADOS',[5,4,3]],['🪖 PRAÇAS',[2,1,0]]];
var WAIT=[1,1,2,3,4,5,7,10,12,14,16,18,20,22,25,28,30,30,0,0,0,0,0,0,0,0],DIV=['1º Batalhão','2º Batalhão','Polícia do Exército','Engenharia','Comunicações'];
var NEWS=[['02/12/2026','Transferir patente para outro membro.'],['25/11/2026','Nova aba Capacitação (CDP) com contagem do tempo de espera.'],['10/11/2026','Chat com canais #geral, #avisos, #divisões e #treinos.'],['01/11/2026','Registro de Ações com autor, horário e motivo.']];
var AL={'Entregar':'Entregar Patente','Divisões':'Patentes nas Divisões','CDP':'Capacitação (CDP)'};
var DAY=864e5,DATA;
function seed(){var n=Date.now();return{v:2,coin:250,ref:0,used:[],buys:[],log:[],bugs:[],forms:[],pend:['recruta_01','novato_02'],ev:[{d:'2026-12-12',x:'Treino geral às 20h'},{d:'2026-12-19',x:'Cerimônia de promoção'}],hist:[{r:0,t:n-60*DAY},{r:3,t:n-30*DAY},{r:17,t:n-3*DAY}],
mem:[{n:'podycast9',r:17,t:n-3*DAY,d:0,p:900},{n:'Sgt_Silva',r:5,t:n-4*DAY,d:1,p:620},{n:'Cabo_Lima',r:1,t:n-1*DAY,d:0,p:340},{n:'Sd_Rocha',r:2,t:n-3*DAY,d:2,p:210},{n:'Cmt_Alves',r:18,t:n-90*DAY,d:3,p:1500},{n:'St_Moura',r:9,t:n-20*DAY,d:4,p:780}]}}
try{DATA=JSON.parse(ls('ebm_data'))}catch(e){}
if(!DATA||!DATA.mem||DATA.v!==2)DATA=seed();
function sv(){ls('ebm_data',JSON.stringify(DATA))}
function me(){return ls('ebm_nick')||D.user}
function logA(x){DATA.log.unshift({t:Date.now(),u:me(),x:x});DATA.log=DATA.log.slice(0,200);sv()}
function C(t,b){return '<div class="box"><h3 style="margin:0 0 14px;font-size:26px">'+t+'</h3>'+b+'</div>'}
function LI(a,b,c){return '<div class="li"><div><b>'+a+'</b>'+(b?'<small>'+b+'</small>':'')+'</div>'+(c||'')+'</div>'}
function fd(t){var d=new Date(t);return ('0'+d.getDate()).slice(-2)+'/'+('0'+(d.getMonth()+1)).slice(-2)+'/'+d.getFullYear()+' '+('0'+d.getHours()).slice(-2)+':'+('0'+d.getMinutes()).slice(-2)}
function opts(a,sel){return a.map(function(x,i){return '<option value="'+i+'"'+(i===sel?' selected':'')+'>'+esc(x)+'</option>'}).join('')}
function mine(){return DATA.mem.find(function(m){return m.n.toLowerCase()===me().toLowerCase()})}
function find(n){return DATA.mem.find(function(m){return m.n.toLowerCase()===n.toLowerCase()})}
function setRank(n,r,why){var m=find(n);if(!m){m={n:n,r:r,t:Date.now(),d:0,p:0};DATA.mem.push(m)}m.r=r;m.t=Date.now();if(m.n.toLowerCase()===me().toLowerCase())DATA.hist.push({r:r,t:Date.now()});logA(why+': '+n+' → '+RK[r])}
function re(){cards()}
var PG={};
PG['Entregar Patente']=function(){return C('🎖️ Entregar Patente',`<label class="lb">Nicks dos aprovados (um por linha, de 2 a 15)</label><textarea id="e1" class="in" rows="5"></textarea><label class="lb">Tipo de treino</label><select id="e2" class="in"><option>Treino básico</option><option>Treino avançado</option><option>Prova de cadete</option></select><label class="lb">Nova patente</label><select id="e4" class="in">${opts(RK,1)}</select><label class="lb">Imagem da Cunha (STS) como prova</label><input id="e3" type="file" accept="image/*" class="in"><button class="btn" style="margin-top:16px" onclick="doEntregar()">Enviar</button>`)};
function doEntregar(){var L=$('e1').value.split('\n').map(function(x){return x.trim()}).filter(Boolean);if(L.length<2||L.length>15)return toast('Informe de 2 a 15 nicks');if(!$('e3').files[0])return toast('Anexe a imagem da Cunha');var r=+$('e4').value,t=$('e2').value;L.forEach(function(n){setRank(n,r,'Patente entregue ('+t+')')});toast(L.length+' promoções entregues');re()}
PG['Patentes nas Divisões']=function(){var d=+(window.cd||0);var h='<label class="lb">Divisão</label><select class="in" onchange="cd=+this.value;re()">'+opts(DIV,d)+'</select><input class="in" id="ds" placeholder="Buscar membro…" oninput="dsf()" style="margin-top:10px"><div id="dl" style="margin-top:12px"></div>';if(DATA.pend.length)h+='<h4 style="margin:18px 0 8px;color:var(--gold)">Pedidos de ingresso</h4>'+DATA.pend.map(function(n,i){return LI(esc(n),'',`<button class="mini" style="display:block" onclick="acc(${i})">Aceitar</button>`)}).join('');return C('🛡️ Patentes nas Divisões',h)};
function dsf(){var d=+(window.cd||0),q=($('ds')||{value:''}).value.toLowerCase();$('dl').innerHTML=DATA.mem.map(function(m,i){return[m,i]}).filter(function(x){return x[0].d===d&&x[0].n.toLowerCase().indexOf(q)>-1}).map(function(x){var m=x[0];return LI(esc(m.n),RK[m.r],m.r<MX?`<button class="mini" style="display:block" onclick="pro(${x[1]})">Promover</button>`:'')}).join('')||'<div class="empty">Ninguém encontrado.</div>'}
function pro(i){var m=DATA.mem[i];if(m.r<MX){setRank(m.n,m.r+1,'Promoção em '+DIV[m.d]);re()}}
function acc(i){var n=DATA.pend.splice(i,1)[0];DATA.mem.push({n:n,r:0,t:Date.now(),d:+(window.cd||0),p:0});logA('Ingresso aceito: '+n+' em '+DIV[+(window.cd||0)]);re()}
PG['Capacitação (CDP)']=function(){var now=Date.now();return C('⌛ Capacitação (CDP)','<p style="color:var(--sub);margin-top:0">Tempo de espera até a próxima promoção.</p>'+DATA.mem.map(function(m){var left=m.t+WAIT[m.r]*DAY-now,s;if(m.r===MX)s='Patente máxima';else if(left<=0)s='Liberado ✅';else s=Math.floor(left/DAY)+'d '+Math.floor(left%DAY/36e5)+'h restantes';return LI(esc(m.n),RK[m.r],'<span style="color:var(--gold)">'+s+'</span>')}).join(''))};
PG['Novidades']=function(){return C('✨ Novidades',NEWS.map(function(n){return LI(n[1],n[0])}).join(''))};
PG['Indique e Suba']=function(){var c='EB-'+me().toUpperCase();return C('🤝 Indique e Suba',`<p style="color:var(--sub);margin-top:0">Cada amigo indicado rende 50 EBCOINS.</p><div class="li"><div><b>Seu código</b><small>${esc(c)}</small></div><button class="mini" style="display:block" onclick="cp('${esc(c)}')">Copiar</button></div><div class="li"><div><b>Indicações</b><small>${DATA.ref} amigos</small></div></div><label class="lb">Nick do amigo indicado</label><input id="rf" class="in"><button class="btn" style="margin-top:14px" onclick="doRef()">Registrar indicação</button>`)};
function cp(t){try{navigator.clipboard.writeText(t);toast('Copiado!')}catch(e){toast(t)}}
function doRef(){var n=$('rf').value.trim();if(!n)return toast('Digite o nick');DATA.ref++;DATA.coin+=50;logA('Indicação registrada: '+n);toast('+50 EBCOINS');re()}
PG['Códigos']=function(){return C('🎟️ Códigos',`<p style="color:var(--sub);margin-top:0">Resgate códigos e ganhe EBCOINS. Saldo: <b style="color:var(--gold)">${DATA.coin}</b></p><input id="cd1" class="in" placeholder="Digite o código"><button class="btn" style="margin-top:14px" onclick="doCode()">Resgatar</button>${DATA.used.length?'<h4 style="margin:18px 0 8px;color:var(--gold)">Já resgatados</h4>'+DATA.used.map(function(u){return LI(esc(u))}).join(''):''}`)};
function doCode(){var c=$('cd1').value.trim().toUpperCase(),V={EB2026:100,CAXIAS:50,SUBA:200};if(!V[c])return toast('Código inválido');if(DATA.used.indexOf(c)>-1)return toast('Código já usado');DATA.used.push(c);DATA.coin+=V[c];logA('Código resgatado: '+c);toast('+'+V[c]+' EBCOINS');re()}
var ITEMS=[['Cargo VIP',300,'👑'],['Cor de nick',150,'🎨'],['Boost de CDP (-1 dia)',200,'⚡'],['Medalha de Ouro',500,'🥇']];
PG['Loja EBCOIN']=function(){return C('🪙 Loja EBCOIN','<p style="color:var(--sub);margin-top:0">Saldo: <b style="color:var(--gold)">'+DATA.coin+'</b> EBCOINS</p>'+ITEMS.map(function(it,i){return LI(it[2]+' '+it[0],it[1]+' EBCOINS',`<button class="mini" style="display:block" onclick="buy(${i})">Comprar</button>`)}).join(''))};
function buy(i){var it=ITEMS[i];if(DATA.coin<it[1])return toast('Saldo insuficiente');DATA.coin-=it[1];DATA.buys.unshift({x:it[0],p:it[1],t:Date.now()});logA('Compra: '+it[0]);toast('Comprado!');re()}
PG['Minhas Compras']=function(){return C('🧾 Minhas Compras',DATA.buys.length?DATA.buys.map(function(b){return LI(esc(b.x),fd(b.t)+' · '+b.p+' EBCOINS')}).join(''):'<div class="empty">Você ainda não comprou nada.</div>')};
PG['Histórico de Patentes']=function(){return C('📜 Histórico de Patentes',DATA.hist.slice().reverse().map(function(h){return LI(RK[h.r],fd(h.t))}).join(''))};
PG['Agenda']=function(){return C('📅 Agenda',(DATA.ev.length?DATA.ev.slice().sort(function(a,b){return a.d<b.d?-1:1}).map(function(e,i){return LI(esc(e.x),e.d.split('-').reverse().join('/'),isC?`<button class="mini" style="display:block" onclick="DATA.ev.splice(${i},1);sv();re()">🗑</button>`:'')}).join(''):'<div class="empty">Nenhum evento.</div>')+(isC?'<button class="btn" style="margin-top:14px" onclick="addEv()">＋ Novo evento</button>':''))};
function addEv(){ask('Novo evento',[['Descrição',''],['Data','','','date']],function(v){if(!v[0].trim()||!v[1])return false;DATA.ev.push({x:v[0].trim(),d:v[1]});logA('Evento criado: '+v[0]);re()})}
PG['Hierarquia']=function(){var h='<div style="text-align:center;margin-bottom:18px"><div style="font-size:24px;font-weight:700">🇧🇷 EXÉRCITO BRASILEIRO</div><div style="font-size:30px;font-weight:700;color:var(--gold)">HIERARQUIAS</div></div>';GR.forEach(function(g){h+='<div style="margin-bottom:18px"><div style="color:var(--gold);font-weight:700;font-size:19px;margin-bottom:8px">'+g[0]+'</div>';g[1].forEach(function(r){var L=DATA.mem.filter(function(m){return m.r===r});h+=LI(RK[r],L.length?L.map(function(m){return esc(m.n)}).join(', '):'',isC?'<button class="mini" style="display:block" onclick="addMem('+r+')">＋</button>':'')});h+='</div>'});return C('🗂️ Hierarquia',h)};
function addMem(r){ask('Novo membro: '+RK[r],[['Nick','']],function(v){if(!v[0].trim())return false;setRank(v[0].trim(),r,'Membro adicionado');re()})}
PG['Ranking']=function(){var M=['🥇','🥈','🥉'];return C('🏆 Ranking',DATA.mem.slice().sort(function(a,b){return b.r-a.r||b.p-a.p}).map(function(m,i){return LI((M[i]||(i+1)+'º')+' '+esc(m.n),RK[m.r],'<span style="color:var(--gold)">'+m.p+' pts</span>')}).join(''))};
PG['Estatísticas']=function(){var mx=Math.max.apply(null,RK.map(function(_,r){return DATA.mem.filter(function(m){return m.r===r}).length}).concat(1));return C('📊 Estatísticas',LI('Membros',DATA.mem.length+'')+LI('Ações registradas',DATA.log.length+'')+LI('Compras',DATA.buys.length+'')+'<div style="margin-top:14px">'+RK.map(function(k,r){var n=DATA.mem.filter(function(m){return m.r===r}).length;return '<div style="font-size:13px;margin-top:8px">'+esc(k)+' ('+n+')</div><div style="height:12px;border-radius:8px;background:rgba(255,255,255,.1)"><div style="height:100%;width:'+n/mx*100+'%;border-radius:8px;background:var(--gold)"></div></div>'}).join('')+'</div>')};
PG['Registro de Ações']=function(){return C('📋 Registro de Ações',DATA.log.length?DATA.log.map(function(l){return LI(esc(l.x),esc(l.u)+' · '+fd(l.t))}).join(''):'<div class="empty">Nenhuma ação registrada ainda.</div>')};
PG['Regras e Documentos']=function(){return C('📖 Regras e Documentos',AR.map(function(a,i){return '<div class="art" style="font-size:17px"><b>Art. '+(i+1)+'º</b><span>'+a+'</span></div>'}).join(''))};
var FT=['Pedido de transferência','Denúncia','Pedido de licença','Sugestão'];
PG['Formulários']=function(){return C('📝 Formulários',`<label class="lb">Tipo</label><select id="fo1" class="in">${opts(FT,0)}</select><label class="lb">Descrição / motivo</label><textarea id="fo2" class="in" rows="4"></textarea><button class="btn" style="margin-top:14px" onclick="doForm()">Enviar</button>${DATA.forms.length?'<h4 style="margin:18px 0 8px;color:var(--gold)">Enviados</h4>'+DATA.forms.map(function(f){return LI(esc(f.k),fd(f.t))}).join(''):''}`)};
function doForm(){var x=$('fo2').value.trim();if(!x)return toast('Escreva o motivo');DATA.forms.unshift({k:FT[+$('fo1').value],x:x,t:Date.now()});logA('Formulário enviado: '+FT[+$('fo1').value]);toast('Enviado!');re()}
PG['Bugs e Ideias']=function(){return C('🐞 Bugs e Ideias',`<select id="bg1" class="in"><option>Bug</option><option>Ideia</option></select><textarea id="bg2" class="in" rows="4" placeholder="Descreva…" style="margin-top:10px"></textarea><button class="btn" style="margin-top:14px" onclick="doBug()">Enviar</button>${DATA.bugs.length?'<h4 style="margin:18px 0 8px;color:var(--gold)">Enviados</h4>'+DATA.bugs.map(function(b){return LI(esc(b.x),b.k+' · '+fd(b.t))}).join(''):''}`)};
function doBug(){var x=$('bg2').value.trim();if(!x)return toast('Descreva o problema ou ideia');DATA.bugs.unshift({k:$('bg1').value,x:x,t:Date.now()});logA($('bg1').value+' enviado');toast('Obrigado!');re()}
PG['Transferir']=function(){var m=mine();return C('↪️ Transferir patente',m?`<p style="color:var(--sub);margin-top:0">Sua patente: <b>${RK[m.r]}</b>. A transferência troca de patente com o membro escolhido.</p><label class="lb">Nick do membro</label><input id="tr1" class="in"><button class="btn" style="margin-top:14px" onclick="doTr()">Transferir</button>`:'<div class="empty">Seu nick ('+esc(me())+') não está na hierarquia.</div>')};
function doTr(){var a=mine(),b=find($('tr1').value.trim());if(!b||b===a)return toast('Membro não encontrado');var r=a.r;a.r=b.r;b.r=r;a.t=b.t=Date.now();DATA.hist.push({r:a.r,t:Date.now()});logA('Transferência de patente: '+a.n+' ⇄ '+b.n);toast('Transferido!');re()}
function pageFor(name){var n=AL[name]||name;if(n==='Chat Geral'){chat();return}
 if(PG[n]){$('page').innerHTML=PG[n]();if(n==='Patentes nas Divisões')dsf();return}
 var c=(D.pages||{})[n];$('page').innerHTML=C(esc(n),'<p style="font-size:18px;line-height:1.6;color:#e5dcff;white-space:pre-wrap">'+(c?esc(c):'Sem conteúdo ainda.')+'</p>'+(isC?'<button class="btn" onclick="editPg()">✎ Editar conteúdo</button>':''))}
function editPg(){var n=AL[D.cur]||D.cur;ask('Editar página',[['Texto',(D.pages||{})[n]||'']],function(v){D.pages=D.pages||{};D.pages[n]=v[0];save();cards()})}
var D,isC=false,side=document.getElementById('side');
function ls(k,v){try{if(v===undefined)return localStorage.getItem(k);v===null?localStorage.removeItem(k):localStorage.setItem(k,v)}catch(e){return null}}
try{D=JSON.parse(ls(KEY))}catch(e){}
if(!D||!D.sec)D=JSON.parse(JSON.stringify(def));
var CAN=false,DBOK=false,cfg=null;
function save(){var c=D.cur;delete D.cur;var j=JSON.stringify(D);D.cur=c;ls(KEY,j);if(cfg&&CAN){cfg.set({json:j}).catch(function(){toast('Não consegui salvar para todos')})}}
function esc(s){return String(s).replace(/[&<>"]/g,function(c){return{'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]})}
function toast(m){var t=document.getElementById('t');t.textContent=m;t.classList.add('show');setTimeout(function(){t.classList.remove('show')},1500)}
function tg(o){side.classList.toggle('open',o)}
function $(i){return document.getElementById(i)}

function render(){
 document.documentElement.style.setProperty('--side',D.color);
 var dk=shade(D.color,-.3);document.documentElement.style.setProperty('--side2',dk);
 $('sname').textContent=D.name;$('logo').textContent=D.icon;document.title=D.name;
 $('uname').textContent=D.user;$('urank').textContent=isC?'[CRD] Criador':D.rank;$('unext').textContent=isC?'Você é o Criador do site':D.next;
 document.body.classList.toggle('ed',isC);
 var h='<button class="home" data-n="Início"><span>🏠</span>Início</button>';
 D.sec.forEach(function(s,si){
  h+='<div class="sec" data-si="'+si+'"><div class="sec-t" onclick="if(!event.target.closest(\'.mini\'))this.parentNode.classList.toggle(\'closed\')"><span>'+esc(s.t)+'</span><button class="mini" onclick="editSec('+si+')">✎</button><button class="mini" onclick="delSec('+si+')">🗑</button><i>⌄</i></div><div class="grid'+(s.s?' s':'')+'">';
  s.it.forEach(function(it,ii){
   h+='<button class="it" data-n="'+esc(it[0])+'" onclick="clickIt('+si+','+ii+')">'+(it[2]?'<span class="new">NOVO</span>':'')+'<span class="ctl"><b>✎</b></span><em>'+esc(it[1])+'</em>'+esc(it[0])+'</button>';
  });
  if(isC)h+='<button class="it add" onclick="addIt('+si+')"><em>＋</em>Adicionar</button>';
  h+='</div></div>';
 });
 if(isC)h+='<button class="it add" style="width:100%;margin-top:12px;min-height:48px;flex-direction:row;justify-content:center" onclick="addSec()"><em>＋</em>Nova seção</button><button class="it add" style="width:100%;margin-top:8px;min-height:48px;flex-direction:row;justify-content:center" onclick="panel()"><em>⚙️</em>Painel do Criador</button>';
 $('menu').innerHTML=h;
 $('menu').querySelector('.home').addEventListener('click',function(){go('Início')});
 $('key').textContent=isC?'🔓':'🔑';
 cards();f();
}
function shade(hex,p){var n=parseInt(hex.slice(1),16),r=n>>16,g=n>>8&255,b=n&255;[r,g,b]=[r,g,b].map(function(v){return Math.max(0,Math.min(255,Math.round(v*(1+p))))});return'#'+((1<<24)+(r<<16)+(g<<8)+b).toString(16).slice(1)}
function cards(){if(D.cur&&D.cur!=='Início'){return pageFor(D.cur)}var h='<div class="hero"><span class="tag">'+esc(D.name)+'</span><h2>O quartel inteiro num painel só.</h2><p>O sistema oficial de gestão militar do <b>Exército Brasileiro do Caxias</b> no Roblox: promoções, rebaixamentos, relatórios de treino, hierarquia e o registro de cada ação, com segurança e organização para o Alto Comando e os instrutores.</p><button class="btn" onclick="go(\'Hierarquia\')">👤 Abrir meu perfil</button><button class="btn p" onclick="go(\'Hierarquia\')">🗂️ Ver a hierarquia</button><div class="upd">Atualizado em <b>02/12/2026</b>: Transferir patente para outro membro ›</div></div><div class="box"><div class="bh"><div class="coin">🛡️</div><div><h3>Níveis de acesso</h3><p>Quem pode usar cada parte do painel, da patente de entrada ao administrador.</p></div></div><div class="tl">'+TL.map(function(t){return '<div class="tr" style="--c:'+t[0]+'"><div class="ti">'+t[1]+'</div><div><h4>'+t[2]+(t[3]?'<small>'+t[3]+'</small>':'')+'</h4><p>'+t[4]+'</p></div></div>'}).join('')+'</div></div><div class="box"><div class="bh"><div class="coin">📖</div><div><h3>Como usar</h3><p>O essencial de cada ferramenta, em poucas linhas.</p></div></div>'+US.map(function(u){return '<div class="us"><span>'+u[0]+'</span><div><h4>'+u[1]+'</h4><p>'+u[2]+'</p></div></div>'}).join('')+'</div><div class="dir"><div class="coin">⏫</div><h3>Diretrizes de uso</h3><hr>'+AR.map(function(a,i){return '<div class="art"><b>Art. '+(i+1)+'º</b><span>'+a+'</span></div>'}).join('')+'</div>';$('page').innerHTML=D.cur&&D.cur!=='Início'?'<div class="other">'+esc(D.cur)+'<br><br>Página em construção.</div>':h}
function go(n){D.cur=n;$('title').textContent=n;cards();document.querySelectorAll('.it,.home,.nav button').forEach(function(b){b.classList.toggle('on',b.dataset.n===n)});tg(false);scrollTo(0,0)}
function clickIt(si,ii){if(isC){editIt(si,ii)}else go(D.sec[si].it[ii][0])}
function f(){var v=$('q').value.toLowerCase();document.querySelectorAll('#menu .it:not(.add),.home').forEach(function(b){b.style.display=b.dataset.n.toLowerCase().indexOf(v)>-1?'':'none'});if(v)document.querySelectorAll('.sec').forEach(function(s){s.classList.remove('closed')})}
function theme(m){document.documentElement.dataset.theme=m;$('tm').classList.toggle('act',m==='dark');$('tl').classList.toggle('act',m==='light')}
function toggleBell(b){var m=b.textContent==='🔕';b.textContent=m?'🔔':'🔕';toast(m?'Notificações ativadas':'Notificações silenciadas')}

/* modal */
function ask(title,fields,ok,extra){
 var h='<h3>'+title+'</h3>';
 fields.forEach(function(f,i){h+='<label>'+f[0]+'</label><input id="f'+i+'" type="'+(f[3]||'text')+'" value="'+esc(f[1])+'" placeholder="'+esc(f[2]||'')+'">'});
 h+='<div class="row"><button class="btn" id="mok">Salvar</button><button class="btn g" onclick="closeM()">Cancelar</button>'+(extra||'')+'</div>';
 $('md').innerHTML=h;$('mo').classList.add('show');
 $('mok').onclick=function(){var v=fields.map(function(_,i){return $('f'+i).value});if(ok(v)!==false)closeM()};
 var f0=$('f0');if(f0)setTimeout(function(){f0.focus()},50);
}
function closeM(){$('mo').classList.remove('show')}
$('mo').addEventListener('click',function(e){if(e.target===this)closeM()});

/* edit */
function editIt(si,ii){var it=D.sec[si].it[ii];
 ask('Editar botão',[['Nome',it[0]],['Ícone (emoji)',it[1]],['Etiqueta NOVO? (sim/não)',it[2]?'sim':'não']],function(v){if(!v[0].trim())return false;D.sec[si].it[ii]=[v[0].trim(),v[1]||'🔹',/^s/i.test(v[2])?1:0];save();render()},
 '<button class="btn g" onclick="D.sec['+si+'].it.splice('+ii+',1);save();render();closeM()">🗑 Apagar</button>')}
function addIt(si){ask('Novo botão',[['Nome',''],['Ícone (emoji)','🔹']],function(v){if(!v[0].trim())return false;D.sec[si].it.push([v[0].trim(),v[1]||'🔹']);save();render()})}
function addSec(){ask('Nova seção',[['Título','']],function(v){if(!v[0].trim())return false;D.sec.push({t:v[0].trim(),it:[]});save();render()})}
function editSec(si){ask('Renomear seção',[['Título',D.sec[si].t]],function(v){if(!v[0].trim())return false;D.sec[si].t=v[0].trim();save();render()})}
function delSec(si){if(confirm2())return;D.sec.splice(si,1);save();render()}
function confirm2(){return false}
function panel(){
 ask('⚙️ Painel do Criador',[['Nome do site',D.name],['Ícone do site (emoji)',D.icon],['Seu usuário',D.user],['Sua patente',D.rank],['Texto da próxima patente',D.next],['Cor principal',D.color,'','color']],function(v){D.name=v[0]||D.name;D.icon=v[1]||D.icon;D.user=v[2]||D.user;D.rank=v[3];D.next=v[4];D.color=v[5];save();render()},
 '<button class="btn g" onclick="resetAll()">↺ Restaurar padrão</button><button class="btn g" onclick="newPw()">🔑 Trocar senha</button><button class="btn g" onclick="exportCfg()">📋 Exportar</button><button class="btn g" onclick="importCfg()">📥 Importar</button>');
}
function exportCfg(){var c=D.cur;delete D.cur;var j=JSON.stringify(D);D.cur=c;ask('📋 Configuração para publicar',[['Copie tudo e cole em PUBLISHED no index.html',j]],function(){})}
function importCfg(){ask('📥 Colar configuração',[['Cole o JSON aqui','']],function(v){try{var n=JSON.parse(v[0]);if(!n.sec)throw 0;D=n;save();render();toast('Importado')}catch(e){toast('JSON inválido');return false}})}
function resetAll(){D=JSON.parse(JSON.stringify(def));save();render();closeM();toast('Restaurado')}
function newPw(){ask('Nova senha de Criador',[['Senha','','mín. 4 caracteres','password']],function(v){if(v[0].length<4)return false;ls(PW,hash(v[0]));toast('Senha trocada')})}
function hash(s){var h=5381;for(var i=0;i<s.length;i++)h=(h*33)^s.charCodeAt(i);return String(h>>>0)}

/* creator login */
function creatorBtn(){
 if(DBOK){if(!CAN){toast('Só o dono e os Criadores convidados podem editar');return}isC=!isC;render();toast(isC?'Modo Criador ativo':'Modo Criador desligado');return}
 if(isC){isC=false;ls(CR,null);render();toast('Modo Criador desativado');return}
 if(!ls(PW)){ask('👑 Virar Criador',[['Crie sua senha de Criador','','mín. 4 caracteres','password']],function(v){if(v[0].length<4)return false;ls(PW,hash(v[0]));isC=true;ls(CR,'1');render();toast('Você agora é o Criador!')});return}
 ask('👑 Entrar como Criador',[['Senha','','','password']],function(v){if(hash(v[0])!==ls(PW)){toast('Senha errada');return false}isC=true;ls(CR,'1');render();toast('Bem-vindo, Criador!')});
}
var NT=['Bem-vindo ao EB Manager!','Atualização: transferir patente para outro membro.','Confira as novas Diretrizes de uso.'];
function notifs(){var h='<h3>🔔 Notificações</h3>'+NT.map(function(n){return '<div style="background:rgba(255,255,255,.1);border-radius:12px;padding:12px;margin-bottom:8px">'+esc(n)+'</div>'}).join('')+'<div class="row"><button class="btn" id="mok" onclick="$(\'nb\').style.display=\'none\';closeM()">Marcar como lidas</button><button class="btn g" onclick="closeM()">Fechar</button></div>';$('md').innerHTML=h;$('mo').classList.add('show')}
if(ls(CR)==='1'&&ls(PW))isC=true;
render();
(async function(){try{if(!window.claude)return;var db=await claude.use('db'),us=await claude.use('user');if(!db)return;DBOK=true;DB=db;CAN=us?await us.canEdit():false;isC=CAN;cfg=db.doc('site/config');
cfg.onSnapshot(function(s){if(s.exists&&s.data()&&s.data().json){try{var n=JSON.parse(s.data().json),c=D.cur;if(n&&n.sec){D=n;D.cur=c}}catch(e){}}else if(CAN){save()}render()},function(){});
render()}catch(e){}})();
</script>
</body>
</html>
