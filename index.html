<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Planilha financeira 2026–2030</title>
<meta name="claude:search" content="Planilha financeira pessoal para os anos de 2026 a 2030. Cada mês tem lançamentos de receitas e despesas, categorias, status pendente ou pago e compras no cartão de crédito com limite e disponível. Visual escuro em cartões, parecido com um app de controle financeiro.">
<style>
:root{--bg:#1c1d21;--card:#232427;--card2:#2b2c31;--bd:#3a3b40;--tx:#e6e8f5;--mut:#9a9cab;--gr:#6ee7a0;--rd:#f07f78;--gb:#2b6a2e;--rb:#2a1a1a;--or:#e0902f;color-scheme:dark}
@media (prefers-color-scheme:light){:root:not([data-theme="dark"]){--bg:#f3f4f8;--card:#fff;--card2:#eceef4;--bd:#d6d8e2;--tx:#1d1f2b;--mut:#666a7c;--gr:#17803f;--rd:#c4372f;--gb:#2b7a30;--rb:#fbeceb;--or:#b36a0a;color-scheme:light}}
:root[data-theme="dark"]{--bg:#1c1d21;--card:#232427;--card2:#2b2c31;--bd:#3a3b40;--tx:#e6e8f5;--mut:#9a9cab;--gr:#6ee7a0;--rd:#f07f78;--gb:#2b6a2e;--rb:#2a1a1a;--or:#e0902f}
*{box-sizing:border-box}
html,body{margin:0}
body{background:var(--bg);color:var(--tx);font:16px/1.4 Inter,system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
:root{padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
header{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:14px 18px;border-bottom:1px solid var(--bd);position:sticky;top:env(safe-area-inset-top,0px);background:var(--bg);z-index:5}
header h1{font-size:20px;margin:0;color:var(--tx)}
main{max-width:720px;margin:0 auto;padding:18px}
button{font:inherit;color:inherit;cursor:pointer}
.btn{border:1px solid var(--bd);background:transparent;border-radius:999px;padding:9px 16px}
.pri{background:var(--gb);border-color:var(--gb);color:#fff;font-weight:600;width:100%;padding:13px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:22px;padding:20px;margin-bottom:14px}
.mut{color:var(--mut)}.gr{color:var(--gr)}.rd{color:var(--rd)}
.big{font-size:32px;font-weight:700;margin:4px 0}
.lbl{font-size:13px;letter-spacing:.08em;text-transform:uppercase;color:var(--mut)}
.neg{background:var(--rb);border-color:#6a3a3a}
.row{display:flex;justify-content:space-between;align-items:center;gap:10px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.mes{text-align:left;background:var(--card);border:1px solid var(--bd);border-radius:22px;padding:18px}
.mes h3{margin:8px 0 14px;font-size:22px}
.tabs{display:flex;gap:6px;overflow-x:auto;margin-bottom:16px;padding-bottom:4px}
.tab{padding:9px 16px;border-radius:999px;border:1px solid var(--bd);background:transparent}
.tab.on{background:var(--card2);font-weight:700}
.ch{display:inline-block;border:1px solid var(--bd);border-radius:999px;padding:3px 12px;font-size:14px;margin:0 6px 6px 0}
.pend{color:var(--or);border-color:var(--or);cursor:pointer}.pago{color:var(--gr);border-color:var(--gr);cursor:pointer}
.ent{border-top:1px solid var(--bd);padding:14px 0}
.ent:first-of-type{border-top:0}
input,select{width:100%;font:inherit;color:var(--tx);background:var(--card2);border:1px solid var(--bd);border-radius:16px;padding:13px 14px;margin:6px 0 4px}
label{font-weight:600;display:block;margin-top:12px}
.seg{display:flex;gap:4px;background:var(--card2);border-radius:999px;padding:4px;margin:10px 0}
.seg button{flex:1;border:0;background:transparent;border-radius:999px;padding:8px}
.seg .on{background:var(--bd);font-weight:600}
.cc{border-radius:22px;padding:20px;margin-bottom:14px;color:#fff}
.bar{height:8px;background:rgba(0,0,0,.35);border-radius:9px;margin:14px 0}
.bar i{display:block;height:100%;background:#fff;border-radius:9px}
.ov{position:fixed;inset:0;background:rgba(0,0,0,.6);display:flex;align-items:flex-end;justify-content:center;z-index:20}
.md{background:var(--card);width:100%;max-width:560px;max-height:92%;overflow:auto;border-radius:24px 24px 0 0;padding:20px}
.err{color:var(--rd);font-size:14px;min-height:20px}
.sm{font-size:14px;padding:7px 14px}
.back{background:none;border:0;color:var(--mut);padding:0;margin-bottom:10px}
</style>
</head>
<body>
<header><h1 id="ttl">Planilha financeira</h1><button class="btn" onclick="go('')">⌂ Menu</button></header>
<nav class="tabs" id="nav" style="max-width:720px;margin:0 auto;padding:12px 18px 0"></nav>
<main id="app"></main>
<div id="mod"></div>
<script>
const MN=['Janeiro','Fevereiro','Março','Abril','Maio','Junho','Julho','Agosto','Setembro','Outubro','Novembro','Dezembro'];
const YRS=[2026,2027,2028,2029,2030];
const KEY='planilha-financeira-2026-2030';
let S={cards:[],entries:[],cats:['Alimentação','Moradia','Transporte','Saúde','Lazer','Casa','Educação','Salário','Outros']};
try{const r=localStorage.getItem(KEY);if(r)S=JSON.parse(r)}catch(e){}
S.fin=S.fin||[];
const save=()=>{try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){}};
const $=s=>document.querySelector(s);
const pad=n=>String(n).padStart(2,'0');
const fmt=v=>(v<0?'-':'')+'R$ '+Math.abs(v).toLocaleString('pt-BR',{minimumFractionDigits:2,maximumFractionDigits:2});
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const uid=()=>Date.now().toString(36)+Math.random().toString(36).slice(2,6);
const sum=(a,t)=>a.filter(e=>e.type===t).reduce((s,e)=>s+e.value,0);
const finE=()=>S.fin.flatMap(f=>Array.from({length:f.n},(_,i)=>{const [y,m]=f.first.split('-').map(Number),t=y*12+m-1+i,yy=Math.floor(t/12),mm=t%12+1,dd=Math.min(f.day,new Date(yy,mm,0).getDate());return {id:'f:'+f.id+':'+i,fin:f.id,date:`${yy}-${pad(mm)}-${pad(dd)}`,desc:`${f.name} (${i+1}/${f.n})`,type:'Despesa',cat:'Financiamento',value:f.value,status:f.paid[i]?'Pago':'Pendente',card:''}}));
const allE=()=>S.entries.concat(finE());
const inv=(iso,c)=>{let [y,m,d]=iso.split('-').map(Number);if(c&&d>=c.close){m++;if(m>12){m=1;y++}}return [y,m]};
const inMonth=(y,m)=>allE().filter(e=>e.date.startsWith(y+'-'+pad(m)));
const inYear=y=>allE().filter(e=>e.date.startsWith(y+'-'));
const br=d=>d.split('-').reverse().join('/');
let ui={y:2026,q:'',f:'Todos',card:'',op:{}};
function go(h){location.hash=h}
function route(){
  const h=location.hash.slice(1);let m;
  const t=h==='cartoes'?1:h==='fin'?2:0;$('#nav').innerHTML=[['','⌂ Anos'],['cartoes','▭ Cartões'],['fin','🏛 Financiamento']].map((x,i)=>`<button class="tab ${i===t?'on':''}" onclick="go('${x[0]}')">${x[1]}</button>`).join('');
  if(h==='cartoes')cardsPage();else if(h==='fin')finPage();
  else if(m=h.match(/^m(\d{4})-(\d\d)$/))monthPage(+m[1],+m[2]);
  else if(m=h.match(/^y(\d{4})$/)){ui.y=+m[1];yearPage()}else yearsMenu();
  scrollTo(0,0);
}
addEventListener('hashchange',route);
function yearsMenu(){
  $('#ttl').textContent='Planilha financeira';
  const all=allE(),inc=sum(all,'Receita'),exp=sum(all,'Despesa'),bal=inc-exp;let acc=0;
  $('#app').innerHTML=`<div class="card ${bal<0?'neg':''}" style="text-align:center"><div class="lbl">Saldo total ${YRS[0]}–${YRS[4]}</div><div class="big ${bal<0?'rd':'gr'}">${fmt(bal)}</div><div class="row" style="margin-top:16px"><div>Receitas:<br><b class="gr">${fmt(inc)}</b></div><div>Despesas:<br><b class="rd">${fmt(exp)}</b></div></div></div><div class="row" style="margin-bottom:12px"><h2 style="margin:0">Anos</h2><span class="mut" style="font-size:14px">Selecione um ano</span></div><div class="grid">`+YRS.map(y=>{const l=inYear(y),b=sum(l,'Receita')-sum(l,'Despesa');acc+=b;return `<button class="mes" onclick="go('y${y}')"><div class="row mut" style="font-size:13px;letter-spacing:.08em"><span>ANO</span><span>↗</span></div><h3>${y}</h3><div class="row mut" style="font-size:14px;border-top:1px solid var(--bd);padding-top:10px"><span>Saldo:</span><span>${l.length} itens</span></div><div class="${b<0?'rd':'gr'}" style="font-size:20px;font-weight:700">${fmt(b)}</div><div class="mut" style="font-size:13px">Acumulado: ${fmt(acc)}</div></button>`}).join('')+'</div>';
}
function yearPage(){
  $('#ttl').textContent='Planilha financeira '+ui.y;
  const ys=inYear(ui.y),inc=sum(ys,'Receita'),exp=sum(ys,'Despesa'),bal=inc-exp;const al=allE().filter(e=>+e.date.slice(0,4)<=ui.y),acc=sum(al,'Receita')-sum(al,'Despesa');
  let h='<button class="back" onclick="go(\'\')">← Voltar ao menu</button><div class="tabs">'+YRS.map(y=>`<button class="tab ${y===ui.y?'on':''}" onclick="go('y${y}')">${y}</button>`).join('')+'</div>';
  h+=`<div class="card ${bal<0?'neg':''}" style="text-align:center"><div class="lbl">Saldo total ${ui.y}:</div><div class="big ${bal<0?'rd':'gr'}">${fmt(bal)}</div><div class="mut" style="font-size:14px">Acumulado até dez/${ui.y}: <b>${fmt(acc)}</b></div><div class="row" style="margin-top:18px"><div>Receitas totais:<br><b class="gr">${fmt(inc)}</b></div><div>Despesas totais:<br><b class="rd">${fmt(exp)}</b></div></div></div>`;
  h+=`<div style="height:10px"></div>`;
  h+=`<div class="row" style="margin-bottom:12px"><h2 style="margin:0">Meses de ${ui.y}</h2><span class="mut" style="font-size:14px">Selecione um mês</span></div><div class="grid">`;
  for(let m=1;m<=12;m++){const l=inMonth(ui.y,m),b=sum(l,'Receita')-sum(l,'Despesa');
    h+=`<button class="mes" onclick="go('m${ui.y}-${pad(m)}')"><div class="row mut" style="font-size:13px;letter-spacing:.08em">MÊS ${pad(m)}<span>↗</span></div><h3>${MN[m-1]}</h3><div class="row mut" style="font-size:14px;border-top:1px solid var(--bd);padding-top:10px"><span>Saldo:</span><span>${l.length} itens</span></div><div class="${b<0?'rd':'gr'}" style="font-size:22px;font-weight:700">${fmt(b)}</div></button>`}
  $('#app').innerHTML=h+'</div>';
}
function monthPage(y,m){
  ui.y=y;ui.q='';ui.f='Todos';ui.card='';ui.m=m;
  $('#ttl').textContent='Planilha financeira '+y;
  const l=inMonth(y,m),inc=sum(l,'Receita'),exp=sum(l,'Despesa'),bal=inc-exp;
  let h=`<button class="back" onclick="go('y${y}')">← Voltar ao menu</button><h2 style="font-size:30px;margin:0 0 14px">▦ ${MN[m-1]} ${y}</h2><button class="btn pri" onclick="entryForm()">＋ Novo lançamento</button><div style="height:18px"></div>`;
  h+=`<div class="card"><div class="lbl">Receitas</div><div class="big gr">${fmt(inc)}</div></div><div class="card"><div class="lbl">Despesas</div><div class="big rd">${fmt(exp)}</div></div><div class="card ${bal<0?'neg':''}"><div class="lbl">Saldo do mês</div><div class="big ${bal<0?'rd':'gr'}">${fmt(bal)}</div></div>`;
  h+=`<div class="row" style="margin:20px 0 10px"><h2 style="margin:0">▭ Cartões</h2><button class="btn sm" onclick="go('cartoes')">Gerenciar</button></div>`;
  h+=S.cards.length?S.cards.map(c=>{const g=sum(l.filter(e=>e.card===c.id),'Despesa');return `<div class="cc" style="background:${c.color}"><b>${esc(c.name.toUpperCase())}</b><div style="font-size:13px;opacity:.85">Fecha dia ${c.close} • Vence dia ${c.due}</div><div class="row" style="margin-top:10px"><div><small>GASTO NO MÊS</small><br><b>${fmt(g)}</b></div><div><small>DISPONÍVEL</small><br><b>${fmt(c.limit-g)}</b></div></div><div class="bar"><i style="width:${Math.min(100,c.limit?g/c.limit*100:0)}%"></i></div></div>`}).join(''):'<div class="card mut">Nenhum cartão cadastrado.</div>';
  h+=`<div class="card"><div class="row"><h2 style="margin:0;font-size:20px">Lançamentos de ${MN[m-1]}</h2><span class="mut" id="cnt"></span></div><input id="q" placeholder="🔍 Buscar por descrição..." oninput="ui.q=this.value;lists()"><div class="seg">${['Todos','Receita','Despesa'].map(f=>`<button data-f="${f}" class="${f==='Todos'?'on':''}" onclick="ui.f='${f}';document.querySelectorAll('.seg button').forEach(b=>b.classList.toggle('on',b.dataset.f==='${f}'));lists()">${f==='Todos'?'Todos':f+'s'}</button>`).join('')}</div></div><div id="lists"></div>`;
  $('#app').innerHTML=h;lists();
}
function entryHtml(e){
  const c=S.cards.find(c=>c.id===e.card);
  return `<div class="ent"><div class="row"><span>▫ ${br(e.date)}</span><b class="${e.type==='Receita'?'gr':'rd'}" style="font-size:20px">${e.type==='Receita'?'+':'–'} ${fmt(e.value).replace('-','')}</b></div><div style="font-size:19px;font-weight:600;margin:8px 0">${esc(e.desc)}</div><div class="row" style="align-items:flex-start"><div><span class="ch">${esc(e.cat)}</span><span class="ch ${e.type==='Receita'?'gr':'rd'}">${e.type}</span>${c?`<span class="ch">${esc(c.name)}</span>`:''}</div><span class="ch ${e.status==='Pago'?'pago':'pend'}" onclick="tog('${e.id}')">${e.status}</span></div><div class="row" style="justify-content:flex-end;gap:8px">${e.fin?`<button class="btn sm" onclick="go('fin')">🏛 Ver financiamento</button>`:`<button class="btn sm" onclick="entryForm('${e.id}')">✎ Editar</button><button class="btn sm rd" onclick="delE('${e.id}')">🗑 Excluir</button>`}</div></div>`;
}
function lists(){
  const all=inMonth(ui.y,ui.m).filter(e=>(ui.f==='Todos'||e.type===ui.f)&&e.desc.toLowerCase().includes(ui.q.toLowerCase())).sort((a,b)=>a.date.localeCompare(b.date));
  const a=all.filter(e=>!e.card),b=all.filter(e=>e.card&&(!ui.card||e.card===ui.card));
  $('#cnt').textContent=all.length+' registros';
  $('#lists').innerHTML=`<div class="card"><div class="row"><h2 style="margin:0;font-size:20px">Lançamentos</h2><span class="mut">${a.length} registros</span></div>${a.length?a.map(entryHtml).join(''):'<p class="mut" style="text-align:center;padding:24px 0">Nenhum lançamento neste mês.</p>'}</div><div class="card"><div class="row"><h2 style="margin:0;font-size:20px">Compras no cartão de crédito</h2><span class="mut">${b.length}</span></div><div class="lbl" style="margin-top:12px">▭ Cartão</div><select onchange="ui.card=this.value;lists()"><option value="">Todos os cartões</option>${S.cards.map(c=>`<option value="${c.id}" ${ui.card===c.id?'selected':''}>${esc(c.name)}</option>`).join('')}</select>${b.map(entryHtml).join('')}</div>`;
}
function tog(id){if(id.startsWith('f:')){const p=id.split(':');payF(p[1],+p[2])}else{const e=S.entries.find(e=>e.id===id);e.status=e.status==='Pago'?'Pendente':'Pago';save();lists()}}
function delE(id){const e=S.entries.find(e=>e.id===id);
  if(e.grp)modal(`<h3 style="margin-top:0">Excluir parcela</h3><p class="mut">Esta compra foi parcelada no cartão.</p><div style="display:flex;flex-direction:column;gap:8px"><button class="btn" onclick="rmE('${id}',0)">Só esta parcela</button><button class="btn" onclick="rmE('${id}',1)">Esta e as próximas</button><button class="btn" onclick="rmE('${id}',2)">Todas as parcelas</button><button class="btn" onclick="closeM()">Cancelar</button></div>`);
  else confirmBox('Excluir este lançamento?',()=>rmE(id,0))}
function rmE(id,k){const e=S.entries.find(e=>e.id===id);S.entries=S.entries.filter(x=>!(x.id===id||(k&&x.grp&&x.grp===e.grp&&(k===2||x.date>e.date))));save();closeM();monthPage(ui.y,ui.m)}
function modal(h){$('#mod').innerHTML=`<div class="ov" onclick="if(event.target===this)closeM()"><div class="md">${h}</div></div>`}
function closeM(){$('#mod').innerHTML=''}
let cb=null;
function confirmBox(t,f){cb=f;modal(`<h3 style="margin-top:0">${t}</h3><div class="row"><button class="btn" style="flex:1" onclick="closeM()">Cancelar</button><button class="btn pri" style="flex:1;width:auto" onclick="closeM();cb()">Confirmar</button></div>`)}
function entryForm(id){
  const e=id?S.entries.find(x=>x.id===id):{date:ui.y+'-'+pad(ui.m)+'-01',desc:'',type:'Despesa',cat:S.cats[0],value:'',status:'Pendente',card:''};
  const opt=(a,v)=>a.map(x=>`<option ${x===v?'selected':''}>${esc(x)}</option>`).join('');
  modal(`<h3 style="margin-top:0">${id?'Editar':'Novo'} lançamento</h3><p class="mut" style="margin-top:0">Lançamento de ${MN[ui.m-1]} ${ui.y}. Todos os campos são obrigatórios.</p>
  <label>Data (DD/MM/AAAA)</label><input id="f_d" inputmode="numeric" maxlength="10" oninput="tg()" value="${br(e.date)}"><div class="mut" style="font-size:14px">Fixo em ${MN[ui.m-1]} de ${ui.y}</div>
  <label>Descrição</label><input id="f_s" placeholder="Ex: Supermercado, Aluguel, Salário" value="${esc(e.desc)}">
  <label>Tipo</label><select id="f_t" onchange="tg()">${opt(['Despesa','Receita'],e.type)}</select>
  <div class="row"><label>Categoria</label><button class="btn sm" onclick="catMgr()">Gerenciar</button></div><select id="f_c">${opt(S.cats,e.cat)}</select><div id="cm"></div>
  <label>Valor (R$)</label><input id="f_v" inputmode="decimal" placeholder="0,00" value="${e.value!==''?String(e.value).replace('.',','):''}"><div class="mut" style="font-size:14px">Mínimo de R$ 0,01</div>
  <label>Status</label><select id="f_p">${opt(['Pendente','Pago'],e.status)}</select>
  <label id="lc" style="display:flex;gap:10px;align-items:center;border:1px solid var(--bd);border-radius:16px;padding:13px"><input type="checkbox" id="f_cc" style="width:auto;margin:0" ${e.card?'checked':''} onchange="tg()">Despesa no cartão de crédito</label>
  <select id="f_k" onchange="tg()">${S.cards.map(c=>`<option value="${c.id}" ${c.id===e.card?'selected':''}>${esc(c.name)}</option>`).join('')}</select>
  ${id?'':`<select id="f_n">${Array.from({length:24},(_,i)=>`<option value="${i+1}">${i?(i+1)+'x':'À vista (1x)'}</option>`).join('')}</select>`}<div class="mut" id="hn" style="font-size:14px"></div>
  <div class="err" id="er"></div><div class="row"><button class="btn" style="flex:1" onclick="closeM()">Cancelar</button><button class="btn pri" style="flex:1;width:auto" onclick="saveE('${id||''}')">Salvar</button></div>`);
  tg();
}
function tg(){const d=$('#f_t').value==='Despesa',on=d&&$('#f_cc').checked,n=$('#f_n'),h=$('#hn');$('#lc').style.display=d?'flex':'none';$('#f_k').style.display=on?'block':'none';if(n)n.style.display=on?'block':'none';h.textContent='';
  if(on&&n){const m=$('#f_d').value.match(/^(\d\d)\/(\d\d)\/(\d{4})$/),c=S.cards.find(c=>c.id===$('#f_k').value);if(m&&c){const r=inv(`${m[3]}-${m[2]}-${m[1]}`,c);h.textContent=(+m[1]>=c.close?`Compra a partir do fechamento (dia ${c.close}): vai para a fatura de `:'Primeira parcela na fatura de ')+MN[r[1]-1]+'/'+r[0]+'.'}}}
function catMgr(){
  const el=$('#cm');
  if(el.innerHTML){el.innerHTML='';return}
  el.innerHTML=`<div style="margin:6px 0">${S.cats.map((c,i)=>`<span class="ch">${esc(c)} <b onclick="rmCat(${i})" style="cursor:pointer">×</b></span>`).join('')}</div><div class="row"><input id="nc" placeholder="Nova categoria" style="margin:0"><button class="btn" onclick="addCat()">Adicionar</button></div>`;
}
function addCat(){const v=$('#nc').value.trim();if(!v||S.cats.includes(v))return;S.cats.push(v);save();refCat(v)}
function rmCat(i){if(S.cats.length<2)return;S.cats.splice(i,1);save();refCat()}
function refCat(v){const cur=v||$('#f_c').value;$('#f_c').innerHTML=S.cats.map(c=>`<option ${c===cur?'selected':''}>${esc(c)}</option>`).join('');$('#cm').innerHTML='';catMgr()}
function saveE(id){
  const er=t=>{$('#er').textContent=t};
  const m=$('#f_d').value.match(/^(\d\d)\/(\d\d)\/(\d{4})$/);
  if(!m||+m[2]!==ui.m||+m[3]!==ui.y||+m[1]<1||+m[1]>new Date(ui.y,ui.m,0).getDate())return er('Data inválida para '+MN[ui.m-1]+' de '+ui.y+'.');
  const desc=$('#f_s').value.trim();if(!desc)return er('Informe a descrição.');
  const val=parseFloat($('#f_v').value.replace(/\./g,'').replace(',','.'));
  if(!(val>=0.01))return er('Valor mínimo de R$ 0,01.');
  const type=$('#f_t').value,usecard=type==='Despesa'&&$('#f_cc').checked;
  if(usecard&&!S.cards.length)return er('Cadastre um cartão primeiro.');
  const iso=`${m[3]}-${m[2]}-${m[1]}`,v=Math.round(val*100)/100,base={type,cat:$('#f_c').value,status:$('#f_p').value,card:usecard?$('#f_k').value:''};
  if(id){const i=S.entries.findIndex(e=>e.id===id);S.entries[i]=Object.assign({},S.entries[i],base,{date:iso,desc,value:v})}
  else if(!usecard)S.entries.push(Object.assign({id:uid(),date:iso,desc,value:v},base));
  else{const c=S.cards.find(c=>c.id===base.card),n=+$('#f_n').value,r=inv(iso,c),g=uid(),d0=+m[1],each=Math.floor(v/n*100)/100;
    for(let i=0;i<n;i++){const t=r[0]*12+r[1]-1+i,yy=Math.floor(t/12),mm=t%12+1;if(yy>YRS[4])break;
      S.entries.push(Object.assign({id:uid(),grp:n>1?g:'',date:`${yy}-${pad(mm)}-${pad(Math.min(d0,new Date(yy,mm,0).getDate()))}`,desc:n>1?`${desc} (${i+1}/${n})`:desc,value:i===n-1?Math.round((v-each*(n-1))*100)/100:each},base))}}
  save();closeM();monthPage(ui.y,ui.m);
}
const COLORS=['#0a1a5c','#1d4a1a','#3a1a5c','#5c1a2a','#1a3a4a','#4a3a1a'];
function finPage(){
  $('#ttl').textContent='Planilha financeira';
  let h=`<div class="row" style="margin-bottom:14px"><h2 style="margin:0">🏛 Financiamento</h2><button class="btn pri" style="width:auto;padding:11px 18px" onclick="finForm()">＋ Novo</button></div>`;
  if(!S.fin.length)h+='<div class="card mut">Nenhum financiamento cadastrado. As parcelas entram nas despesas de cada mês, de 2026 a 2030.</div>';
  S.fin.forEach(f=>{
    const pd=f.paid.filter(Boolean).length,pg=pd*f.value,tot=f.n*f.value,fi=f.paid.findIndex(p=>!p),y0=+f.first.slice(0,4),m0=+f.first.slice(5);
    h+=`<div class="card"><div class="row"><b style="font-size:20px">${esc(f.name)}</b><span class="mut">${pd}/${f.n} pagas</span></div><div class="row" style="margin-top:10px"><div><small class="mut">PARCELA</small><br><b>${fmt(f.value)}</b></div><div><small class="mut">PAGO</small><br><b class="gr">${fmt(pg)}</b></div><div><small class="mut">RESTANTE</small><br><b class="rd">${fmt(tot-pg)}</b></div></div><div class="bar" style="background:var(--card2)"><i style="width:${pd/f.n*100}%;background:var(--gr)"></i></div><div style="display:flex;flex-wrap:wrap;gap:8px">${fi<0?'<span class="ch gr">Quitado ✓</span>':`<button class="btn sm pri" style="width:auto" onclick="payF('${f.id}',${fi})">Pagar parcela ${fi+1}</button>`}<button class="btn sm" onclick="finForm('${f.id}')">✎ Editar</button><button class="btn sm rd" onclick="delF('${f.id}')">🗑 Excluir</button></div>`;
    const by={};for(let i=0;i<f.n;i++){const yy=Math.floor((y0*12+m0-1+i)/12);(by[yy]=by[yy]||[]).push(i)}
    const fy=fi<0?0:Math.floor((y0*12+m0-1+fi)/12);
    for(const yy in by){const k=f.id+yy,op=k in ui.op?ui.op[k]:+yy===fy;
      h+=`<details ${op?'open':''} ontoggle="ui.op['${k}']=this.open" style="margin-top:12px"><summary style="cursor:pointer;font-weight:600">${yy} <span class="mut">(${by[yy].length} parcelas)</span></summary>`+by[yy].map(i=>{const mm=(y0*12+m0-1+i)%12+1,dd=Math.min(f.day,new Date(+yy,mm,0).getDate());return `<div class="ent row"><div><b>${i+1}/${f.n}</b> · ${pad(dd)}/${pad(mm)}/${yy}<br><span class="${f.paid[i]?'gr':'mut'}" style="font-size:14px">${f.paid[i]?'Paga':'Pendente'}</span></div><div style="text-align:right"><b>${fmt(f.value)}</b><br><button class="btn sm" onclick="payF('${f.id}',${i})">${f.paid[i]?'Desfazer':'Pagar'}</button></div></div>`}).join('')+'</details>'}
    h+='</div>';
  });
  $('#app').innerHTML=h;
}
function payF(fid,i){const f=S.fin.find(f=>f.id===fid);f.paid[i]=!f.paid[i];save();location.hash==='#fin'?finPage():lists()}
function delF(id){confirmBox('Excluir financiamento e todas as parcelas?',()=>{S.fin=S.fin.filter(f=>f.id!==id);save();finPage()})}
function finForm(id){
  const f=id?S.fin.find(f=>f.id===id):{name:'',value:'',n:'',first:'2026-01',day:10,paid:[]};
  const fy=+f.first.slice(0,4),fm=+f.first.slice(5),pd=f.paid.filter(Boolean).length;
  modal(`<h3 style="margin-top:0">${id?'Editar':'Novo'} financiamento</h3><label>Nome</label><input id="g_n" value="${esc(f.name)}" placeholder="Ex: Apartamento, Carro"><label>Valor da parcela (R$)</label><input id="g_v" inputmode="decimal" value="${f.value!==''?String(f.value).replace('.',','):''}"><div class="grid"><div><label>Nº de parcelas</label><input id="g_p" type="number" min="1" max="480" value="${f.n}"></div><div><label>Dia do vencimento</label><input id="g_d" type="number" min="1" max="31" value="${f.day}"></div></div><div class="grid"><div><label>Mês da 1ª parcela</label><select id="g_m">${MN.map((n,i)=>`<option value="${i+1}" ${i+1===fm?'selected':''}>${n}</option>`).join('')}</select></div><div><label>Ano da 1ª parcela</label><input id="g_y" type="number" min="2000" max="2100" value="${fy}"></div></div><label>Parcelas já pagas</label><input id="g_k" type="number" min="0" value="${pd}"><div class="err" id="er"></div><div class="row"><button class="btn" style="flex:1" onclick="closeM()">Cancelar</button><button class="btn pri" style="flex:1;width:auto" onclick="saveF('${id||''}')">Salvar</button></div>`);
}
function saveF(id){
  const n=$('#g_n').value.trim(),v=parseFloat($('#g_v').value.replace(/\./g,'').replace(',','.')),p=+$('#g_p').value,d=+$('#g_d').value,y=+$('#g_y').value,m=+$('#g_m').value,k=Math.min(p,Math.max(0,+$('#g_k').value||0));
  if(!n||!(v>0)||!(p>=1)||d<1||d>31||!y)return $('#er').textContent='Preencha todos os campos corretamente.';
  const old=id&&S.fin.find(f=>f.id===id),same=old&&old.paid.filter(Boolean).length===k;
  const o={id:id||uid(),name:n,value:Math.round(v*100)/100,n:p,day:d,first:y+'-'+pad(m),paid:Array.from({length:p},(_,i)=>same&&old.paid[i]!==undefined?old.paid[i]:i<k)};
  if(old)S.fin[S.fin.indexOf(old)]=o;else S.fin.push(o);
  save();closeM();finPage();
}
function cardsPage(){
  $('#ttl').textContent='Planilha financeira';
  const mm=ui.m&&ui.y?inMonth(ui.y,ui.m):[],now=new Date();
  const y=ui.y,mo=ui.m||(y===now.getFullYear()?now.getMonth()+1:1),l=inMonth(y,mo);
  $('#app').innerHTML=`<div class="row" style="margin-bottom:14px"><h2 style="margin:0">▭ Cartões</h2><button class="btn pri" style="width:auto;padding:11px 18px" onclick="cardForm()">＋ Cadastrar cartão</button></div><p class="mut" style="margin-top:0">Gasto de ${MN[mo-1]} ${y}.</p>`+(S.cards.length?S.cards.map(c=>{const g=sum(l.filter(e=>e.card===c.id),'Despesa');return `<div class="cc" style="background:${c.color}"><b style="letter-spacing:.06em">${esc(c.name.toUpperCase())}</b><div style="font-size:28px;font-weight:700">${fmt(c.limit)}</div><div style="opacity:.85">Limite total • Fecha dia ${c.close} • Vence dia ${c.due}</div><div class="row" style="margin-top:14px"><div><small>GASTO NO MÊS</small><br><b>${fmt(g)}</b></div><div><small>DISPONÍVEL</small><br><b>${fmt(c.limit-g)}</b></div></div><div class="bar"><i style="width:${Math.min(100,c.limit?g/c.limit*100:0)}%"></i></div><div class="row" style="justify-content:flex-start;gap:20px"><button class="btn sm" style="color:#fff" onclick="cardForm('${c.id}')">✎ Editar</button><button class="btn sm" style="color:#fff" onclick="delC('${c.id}')">🗑 Excluir</button></div></div>`}).join(''):'<div class="card mut">Nenhum cartão cadastrado.</div>');
}
function delC(id){confirmBox('Excluir cartão? Os lançamentos dele ficam sem cartão.',()=>{S.cards=S.cards.filter(c=>c.id!==id);S.entries.forEach(e=>{if(e.card===id)e.card=''});save();cardsPage()})}
function cardForm(id){
  const c=id?S.cards.find(c=>c.id===id):{name:'',limit:'',close:'',due:'',color:COLORS[S.cards.length%COLORS.length]};
  modal(`<h3 style="margin-top:0">${id?'Editar':'Cadastrar'} cartão</h3><label>Nome</label><input id="c_n" value="${esc(c.name)}" placeholder="Ex: Nubank"><label>Limite total (R$)</label><input id="c_l" inputmode="decimal" value="${c.limit!==''?String(c.limit).replace('.',','):''}"><div class="grid"><div><label>Fecha dia</label><input id="c_f" type="number" min="1" max="31" value="${c.close}"></div><div><label>Vence dia</label><input id="c_v" type="number" min="1" max="31" value="${c.due}"></div></div><label>Cor</label><div class="row" style="justify-content:flex-start">${COLORS.map(k=>`<label style="margin:0"><input type="radio" name="c_c" value="${k}" ${k===c.color?'checked':''} style="width:auto"><span style="display:inline-block;width:26px;height:26px;border-radius:50%;background:${k};vertical-align:middle;border:1px solid var(--bd)"></span></label>`).join('')}</div><div class="err" id="er"></div><div class="row"><button class="btn" style="flex:1" onclick="closeM()">Cancelar</button><button class="btn pri" style="flex:1;width:auto" onclick="saveC('${id||''}')">Salvar</button></div>`);
}
function saveC(id){
  const n=$('#c_n').value.trim(),l=parseFloat($('#c_l').value.replace(/\./g,'').replace(',','.')),f=+$('#c_f').value,v=+$('#c_v').value,k=(document.querySelector('input[name=c_c]:checked')||{}).value||COLORS[0];
  if(!n||!(l>0)||f<1||f>31||v<1||v>31)return $('#er').textContent='Preencha todos os campos corretamente.';
  const o={id:id||uid(),name:n,limit:l,close:f,due:v,color:k};
  if(id)S.cards[S.cards.findIndex(c=>c.id===id)]=o;else S.cards.push(o);
  save();closeM();cardsPage();
}
route();
</script>
</body>
</html>
