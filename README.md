# -<!DOCTYPE html>
<html lang="uk">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="description" content="Тест з фізики: 12 запитань про магнітне поле Землі. Одна спроба, оцінка в кінці. Відкрийте посилання й впишіть свій нік.">
<meta property="og:type" content="website">
<meta property="og:title" content="Тест: магнітне поле Землі та здоров’я">
<meta property="og:description" content="12 запитань з фізики. Одна спроба, оцінка в кінці. Відкрийте посилання й впишіть свій нік.">
<title>Тест: магнітне поле Землі та здоров’я</title>
<style>
:root{--bg:#f2f5f9;--card:#fbfcfe;--ink:#14233a;--mute:#4a5a70;--acc:#0a6fa0;--on:#fff;--ok:#17653d;--okb:#dff3e8;--bad:#a3201a;--badb:#fbe3e1;--selb:#e1f0f8;--line:#c7d1de;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#0e1a2b;--card:#17283f;--ink:#eaf0f7;--mute:#a9b7cb;--acc:#2bb3e0;--on:#0e1a2b;--ok:#7be0a8;--okb:#12382a;--bad:#ff9a92;--badb:#43191a;--selb:#123a52;--line:#2b4162}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#0e1a2b;--card:#17283f;--ink:#eaf0f7;--mute:#a9b7cb;--acc:#2bb3e0;--on:#0e1a2b;--ok:#7be0a8;--okb:#12382a;--bad:#ff9a92;--badb:#43191a;--selb:#123a52;--line:#2b4162}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;min-height:100%;background:var(--bg);color:var(--ink);font:18px/1.5 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
main{max-width:680px;margin:0 auto;padding:20px 16px 40px}
.card{background:var(--card);border:1px solid var(--line);border-radius:16px;padding:20px;margin-bottom:14px}
h1{font-size:26px;line-height:1.2;margin:0 0 12px}
h2{font-size:21px;line-height:1.3;margin:0 0 16px}
p{margin:0 0 12px}ul{padding-left:22px;margin:0 0 14px}li{margin-bottom:6px}
.mute{color:var(--mute);font-size:16px}
.err{color:var(--bad);min-height:1.4em;margin:6px 0}
button,input,textarea{font:inherit}
button{cursor:pointer}
input,textarea{display:block;width:100%;box-sizing:border-box;padding:12px 14px;margin:6px 0;border:2px solid var(--line);border-radius:12px;background:var(--card);color:var(--ink)}
.btn{display:block;box-sizing:border-box;text-align:center;text-decoration:none;width:100%;margin-top:10px;background:var(--acc);color:var(--on);border:0;border-radius:12px;padding:14px 22px;font-weight:700}
.btn:disabled{opacity:.45;cursor:default}
.lnk{background:none;border:0;color:var(--mute);text-decoration:underline;padding:12px 0;font-size:15px}
.top{display:flex;justify-content:space-between;color:var(--mute);font-size:16px}
.bar{height:8px;background:var(--line);border-radius:4px;overflow:hidden;margin:6px 0 16px}
.bar i{display:block;height:100%;background:var(--acc)}
.q{-webkit-user-select:none;user-select:none}
.opt{display:block;width:100%;text-align:left;background:var(--card);color:var(--ink);border:2px solid var(--line);border-radius:12px;padding:14px 16px;margin:0 0 10px}
.opt.sel{border-color:var(--acc);background:var(--selb)}
.score{font-size:64px;font-weight:800;line-height:1;color:var(--acc)}
.rev{border-top:1px solid var(--line);padding-top:12px;margin-top:12px}
.mk{display:inline-block;padding:2px 8px;margin:2px;border-radius:8px;font-size:14px;font-weight:700}
.mk.y{background:var(--okb);color:var(--ok)}
.mk.n{background:var(--badb);color:var(--bad)}
summary{cursor:pointer;color:var(--acc);font-weight:600;margin-top:8px}
</style>
</head>
<body>
<main id="app"></main>
<script>
/*P*/
const Q=[
["Що створює магнітне поле Землі?","Рух рідкого залізо-нікелевого ядра",["Океанські течії","Лише магнітні руди в земній корі","Атмосфера"]],
["Яка приблизно сила магнітного поля Землі в Україні?","≈ 50 мкТл",["≈ 0,5 мкТл","≈ 5 000 мкТл","≈ 1,5 Тл"]],
["Яку роль відіграє магнітосфера?","Відхиляє заряджені частинки Сонця й космосу",["Нагріває планету","Створює вітер","Утворює хмари"]],
["Хто в 1600 році довів, що Земля — великий магніт?","Вільям Гільберт",["Ісаак Ньютон","Майкл Фарадей","Нікола Тесла"]],
["Чим вимірюють силу магнітних бур?","Індексом Kp (від 0 до 9)",["Шкалою Ріхтера","Шкалою Бофорта","Шкалою pH"]],
["Що спричиняє магнітні бурі?","Сонячний вітер і викиди плазми з Сонця",["Землетруси","Фази Місяця","Радіовежі"]],
["Що відомо про вплив магнітних бур на здоров’я?","Результати досліджень суперечливі, чіткого доведеного зв’язку немає",["Доведено, що під час бур тиск зростає в усіх людей","Доведено, що бурі ніколи не впливають на самопочуття","Бурі діють лише на дітей"]],
["Що відомо про геопатогенні зони?","Це гіпотеза без наукових доказів",["Їх виявляє будь-який шкільний прилад","Доведено, що вони викликають хвороби","Їх створює Місяць"]],
["Який реальний ризик із надр згадує ВООЗ?","Радіоактивний газ радон",["Гелій","Азот","Неон"]],
["Практика: чому стрілка компаса вказує на північ?","Це маленький магніт, який поле Землі розвертає вздовж ліній поля",["Її притягує Полярна зірка","Її штовхає вітер","Її притягує Сонце"]],
["Практика: що станеться, якщо до компаса піднести магніт?","Стрілка відхилиться від півночі: поле магніта біля неї набагато сильніше за земне",["Нічого: поле Землі завжди сильніше","Стрілка завжди вказуватиме на північ","Стрілка почне безперервно обертатися"]],
["Практика: чому компас тримають подалі від телефона, ключів і заліза?","Вони створюють власні поля й спотворюють показ",["Вони нагрівають стрілку","Вони змінюють силу тяжіння","Вони «притягують північ»"]]
];
const SALT="mt-magnet-2026",PINH="26bsisah";
const H=s=>{let a=0xdeadbeef,b=0x41c6ce57;for(let i=0;i<s.length;i++){const c=s.charCodeAt(i);a=Math.imul(a^c,2654435761);b=Math.imul(b^c,1597334677)}a=Math.imul(a^(a>>>16),2246822507)^Math.imul(b^(b>>>13),3266489909);b=Math.imul(b^(b>>>16),2246822507)^Math.imul(a^(a>>>13),3266489909);return(4294967296*(2097151&b)+(a>>>0)).toString(36).padStart(8,"0").slice(0,8)};
const mk=o=>{const b=btoa(String.fromCharCode(...new TextEncoder().encode(JSON.stringify(o))));return b+"~"+H(b+SALT)};
const dec=c=>{const p=c.split("~");if(p.length!==2||H(p[0]+SALT)!==p[1])return null;try{const o=JSON.parse(new TextDecoder().decode(Uint8Array.from(atob(p[0]),x=>x.charCodeAt(0))));return o&&Array.isArray(o.a)&&o.a.length===Q.length&&typeof o.n==="string"?o:null}catch(e){return null}};
/*E*/
const KEY="mt-attempt",AK="mt-codes";
const app=document.getElementById("app");
const E=(t,c,x)=>{const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e};
const put=(...n)=>{app.textContent="";n.forEach(x=>app.appendChild(x));window.scrollTo(0,0)};
const R=s=>()=>{s|=0;s=s+0x6D2B79F5|0;let t=Math.imul(s^s>>>15,1|s);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296};
const shuf=(a,r)=>{a=a.slice();for(let i=a.length-1;i>0;i--){const j=Math.floor(r()*(i+1));[a[i],a[j]]=[a[j],a[i]]}return a};
const ls={g(k){try{return localStorage.getItem(k)}catch(e){return null}},s(k,v){try{localStorage.setItem(k,v)}catch(e){}}};
const pl=n=>{const a=n%100,b=n%10;return n+" "+(a>10&&a<15?"разів":b===1?"раз":b>1&&b<5?"рази":"разів")};
let S=null,running=false,away=false,exitEl=null,unlocked=false;
const save=()=>ls.s(KEY,JSON.stringify(S));
const leave=()=>{if(!running||away)return;away=true;S.x++;save();if(exitEl)exitEl.textContent="Виходів: "+S.x};
const back=()=>{away=false};
document.addEventListener("visibilitychange",()=>{document.hidden?leave():back()});
window.addEventListener("blur",leave);
window.addEventListener("focus",back);
app.addEventListener("contextmenu",e=>{if(running)e.preventDefault()});

function home(){
 running=false;
 try{S=JSON.parse(ls.g(KEY)||"null")}catch(e){S=null}
 if(S&&S.done){final();return}
 if(S&&S.order){S.x++;save();show();return}
 intro();
}
function intro(){
 const c=E("div","card"),ul=E("ul");
 ["Лише одна спроба, відповіді змінити не можна.","Не виходьте зі сторінки: кількість виходів рахується, її побачить адміністратор.","Правильні відповіді не показуються — наприкінці буде тільки оцінка."].forEach(t=>ul.appendChild(E("li","",t)));
 const lb=E("label","mute","Ваш нік (як вас підписати)");lb.htmlFor="nick";
 const inp=E("input");inp.id="nick";inp.maxLength=24;inp.autocomplete="off";inp.placeholder="Наприклад, Максим_9А";
 const er=E("p","err",""),go=E("button","btn","Почати тест");
 go.onclick=()=>{const n=inp.value.trim();if(n.length<2){er.textContent="Впишіть нік хоча б із 2 символів.";return}begin(n)};
 c.append(E("h1","","Тест: магнітне поле Землі та здоров’я"),E("p","","12 запитань за презентацією й дослідом із компасом."),ul,lb,inp,er,go);
 const ad=E("button","lnk","Вхід для адміністратора");ad.onclick=gate;
 put(c,ad);
}
function begin(n){
 const seed=Math.floor(Math.random()*1e9);
 S={n:n,seed:seed,i:Date.now().toString(36)+Math.floor(Math.random()*1e6).toString(36),pos:0,a:Q.map(()=>null),x:0,t0:Date.now(),t1:0,done:false,order:shuf(Q.map((_,i)=>i),R(seed))};
 save();show();
}
function show(){
 running=true;away=false;
 const qi=S.order[S.pos],q=Q[qi];let sel=null;
 const top=E("div","top");exitEl=E("span","","Виходів: "+S.x);
 top.append(E("span","","Питання "+(S.pos+1)+" з "+Q.length),exitEl);
 const bar=E("div","bar"),f=E("i");f.style.width=(S.pos/Q.length*100)+"%";bar.appendChild(f);
 const c=E("div","card q"),nx=E("button","btn",S.pos===Q.length-1?"Завершити":"Далі"),bs=[];
 nx.disabled=true;c.appendChild(E("h2","",q[0]));
 shuf([0,1,2,3],R(S.seed+qi*7919)).forEach(k=>{
  const b=E("button","opt",k===0?q[1]:q[2][k-1]);
  b.onclick=()=>{sel=k;bs.forEach(x=>{x.className="opt"});b.className="opt sel";nx.disabled=false};
  bs.push(b);c.appendChild(b);
 });
 nx.onclick=()=>{S.a[qi]=sel;S.pos++;save();if(S.pos>=Q.length){running=false;S.done=true;S.t1=Date.now();save();final()}else show()};
 c.appendChild(nx);
 put(top,bar,c);
}
function final(){
 const sc=S.a.filter(k=>k===0).length,code=mk({n:S.n,a:S.a,x:S.x,t:Math.round((S.t1-S.t0)/1000),i:S.i});
 const c=E("div","card"),ta=E("textarea"),m=E("p","mute",""),b=E("button","btn","Скопіювати код");
 ta.readOnly=true;ta.rows=4;ta.value=code;ta.onclick=()=>ta.select();
 b.onclick=()=>{
  const no=()=>{ta.focus();ta.select();ta.setSelectionRange(0,code.length);let r=false;try{r=document.execCommand("copy")}catch(e){}m.textContent=r?"Скопійовано ✓":"Виділіть код і скопіюйте вручну"};
  if(navigator.clipboard&&navigator.clipboard.writeText)navigator.clipboard.writeText(code).then(()=>{m.textContent="Скопійовано ✓"},no);else no();
 };
 const tg=E("a","btn","Надіслати адміністратору в Telegram");
 tg.href="https://t.me/share/url?url="+encodeURIComponent(location.href.split("#")[0])+"&text="+encodeURIComponent(code);tg.target="_blank";tg.rel="noopener";
 c.append(E("p","mute","Ваша оцінка"),E("p","score",sc+"/"+Q.length),E("p","","Нік: "+S.n+". Виходів із тесту: "+pl(S.x)+"."),E("p","","Тест завершено, повторно пройти його не можна. Надішліть код адміністратору — так він побачить ваші відповіді."));
 if(/^https?:$/.test(location.protocol))c.appendChild(tg);
 c.append(E("p","mute","Код для адміністратора:"),ta,b,m);
 put(c);
}
function gate(){
 if(unlocked){view();return}
 const c=E("div","card"),inp=E("input"),er=E("p","err",""),go=E("button","btn","Увійти");
 inp.type="password";inp.autocomplete="off";inp.placeholder="Код доступу";
 go.onclick=()=>{if(H(inp.value.trim()+SALT)===PINH){unlocked=true;view()}else er.textContent="Невірний код."};
 c.append(E("h2","","Адміністратор"),inp,er,go);
 const bk=E("button","lnk","← До тесту");bk.onclick=home;
 put(c,bk);
}
function view(){
 const AKs=()=>{try{return JSON.parse(ls.g(AK)||"[]")}catch(e){return[]}};
 const c=E("div","card"),list=E("div"),info=E("p","mute",""),ta=E("textarea"),add=E("button","btn","Додати");
 ta.rows=4;ta.placeholder="Вставте сюди повідомлення з кодами";
 c.append(E("h2","","Результати"),E("p","mute","Вставте коди учнів (можна одразу весь чат із Telegram) і натисніть «Додати»."),ta,add,info);
 const draw=()=>{
  list.textContent="";
  const rows=AKs().map(dec).filter(Boolean),sc=o=>o.a.filter(k=>k===0).length,seen={};
  if(!rows.length){list.appendChild(E("p","mute","Результатів поки немає."));return}
  rows.forEach(o=>{const k=o.n.trim().toLowerCase();seen[k]=(seen[k]||0)+1});
  list.append(E("p","","Учасників: "+rows.length+". Середня оцінка: "+(rows.reduce((s,o)=>s+sc(o),0)/rows.length).toFixed(1)+"/"+Q.length+"."),
   E("p","mute","Правильно за питаннями: "+Q.map((_,i)=>(i+1)+" — "+rows.filter(o=>o.a[i]===0).length+"/"+rows.length).join("; ")+"."));
  rows.forEach(o=>{
   const r=E("div","rev"),hd=E("p",""),fl=[];
   hd.append(E("b","",o.n+" — "+sc(o)+"/"+Q.length),document.createTextNode(" · виходів: "+o.x+" · "+(o.t<60?o.t+" с":Math.round(o.t/60)+" хв")));
   if(seen[o.n.trim().toLowerCase()]>1)fl.push("цей нік уже є — повторна спроба?");
   if(o.x>=3)fl.push("багато виходів");
   r.appendChild(hd);
   if(fl.length)r.appendChild(E("p","err",fl.join("; ")));
   const ms=E("div");Q.forEach((_,i)=>ms.appendChild(E("span","mk "+(o.a[i]===0?"y":"n"),(i+1)+(o.a[i]===0?" ✓":" ✗"))));
   const d=E("details");d.appendChild(E("summary","","Відповіді по питаннях"));
   Q.forEach((q,i)=>{const k=o.a[i],t=k===0?q[1]:(k>0&&k<4?q[2][k-1]:"—");d.appendChild(E("p","mute",(i+1)+". "+q[0]+" → "+t+(k===0?" ✓":" ✗ (правильно: "+q[1]+")")))});
   r.append(ms,d);list.appendChild(r);
  });
 };
 add.onclick=()=>{
  const found=ta.value.match(/[A-Za-z0-9+\/=]{16,}~[a-z0-9]{8}/g)||[],cur=AKs();let bad=0,n=0;
  found.forEach(s=>{const o=dec(s);if(!o){bad++;return}if(cur.some(x=>(dec(x)||{}).i===o.i))return;cur.push(s);n++});
  ls.s(AK,JSON.stringify(cur));ta.value="";info.textContent="Додано: "+n+(bad?". Не вдалося прочитати: "+bad:".");draw();
 };
 const clr=E("button","lnk","Очистити всі результати"),bk=E("button","lnk","← До тесту");let sure=false;
 clr.onclick=()=>{if(!sure){sure=true;clr.textContent="Точно очистити? Натисніть ще раз";return}ls.s(AK,"[]");sure=false;clr.textContent="Очистити всі результати";draw()};
 bk.onclick=home;
 draw();put(c,list,clr,bk);
}
window.addEventListener("hashchange",()=>{if(location.hash==="#admin")gate()});
if(location.hash==="#admin")gate();else home();
</script>
</body>
</html>
