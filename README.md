# Awy
Visibility
<!doctype html>
<html lang="ar" dir="rtl">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>سهرة</title>
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#f3f4f8;--card:#fff;--text:#1b1d28;--soft:#eceef4;--a:#5b6cf0}
@media(prefers-color-scheme:dark){:root{--bg:#0f1017;--card:#191b25;--text:#f4f5fa;--soft:#252836;--a:#7d8bff}}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font:16px Tajawal,system-ui,sans-serif}
main{max-width:720px;margin:auto;padding:14px}
.card{background:var(--card);border-radius:22px;padding:14px;margin-bottom:12px;box-shadow:0 6px 24px #0000000f}
.row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
input,select,button,label.btn{font:inherit;border:0;border-radius:14px;padding:11px 15px;background:var(--soft);color:var(--text)}
input{flex:1;min-width:0}
button,label.btn{cursor:pointer}
.go{background:var(--a);color:#fff;font-weight:700}
.off{background:#e0586a;color:#fff}
h2{font-size:17px;margin:0 0 10px}
#status{color:var(--a);margin:4px 6px 10px}
#stage{position:relative;aspect-ratio:16/9;background:#000;border-radius:18px;overflow:hidden}
#movie,#stage iframe{width:100%;height:100%}
.cams{display:flex;gap:8px;margin:10px 0}
.cams video{width:50%;aspect-ratio:4/3;object-fit:cover;border-radius:18px;background:var(--soft)}
#log{max-height:180px;overflow:auto}
#log p{background:var(--soft);border-radius:16px;padding:8px 12px;margin:0 0 6px;overflow-wrap:anywhere}
.fly{position:fixed;bottom:80px;font-size:44px;pointer-events:none;animation:up 2s ease-out forwards}
@keyframes up{to{transform:translateY(-60vh);opacity:0}}
[hidden]{display:none!important}
</style>
</head>
<body>
<main>
<div class="card row">
  <select id="face"><option>😎</option><option>🦊</option><option>🐼</option><option>🦁</option><option>👻</option><option>🌙</option></select>
  <input id="nick" placeholder="اسمك">
  <button id="invite">أضفني 🔗</button>
</div>
<div id="status">جاري التجهيز…</div>
<div id="ring" class="card row" hidden>
  <b id="who" style="flex:1"></b>
  <button id="yes" class="go">رد</button>
  <button id="no" class="off">رفض</button>
</div>
<div class="card"><h2>أصدقائي</h2><div id="friends"></div></div>
<div class="card">
  <div class="row" style="margin-bottom:10px">
    <input id="url" placeholder="الصق رابط الفيديو" dir="ltr">
    <button id="play" class="go">شغّل</button>
    <label class="btn">ملف<input id="file" type="file" accept="video/*" hidden></label>
  </div>
  <div id="stage"><video id="movie" controls playsinline></video><div id="ytbox" hidden><div id="yt"></div></div></div>
  <div class="cams"><video id="them" autoplay playsinline></video><video id="me" autoplay playsinline muted></video></div>
  <div class="row">
    <button id="mic">🎙️ المايك</button>
    <button id="cam">📷 الكام</button>
    <button id="end" class="off">إنهاء</button>
    <span style="flex:1"></span>
    <button class="react">❤️</button><button class="react">😂</button><button class="react">😮</button>
  </div>
</div>
<div class="card">
  <div id="log"></div>
  <form id="chat" class="row"><input id="msg" placeholder="رسالة…" autocomplete="off"><button class="go">أرسل</button></form>
</div>
</main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/peerjs/1.5.4/peerjs.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/hls.js@1.5.17/dist/hls.min.js"></script>
<script src="https://www.youtube.com/iframe_api"></script>
<script>
const $ = id => document.getElementById(id);
const movie = $('movie'), box = $('ytbox');
const say = t => $('status').textContent = t;
let conn, call, stream, live = false, yt, ytReady = false, hls, src = '', quiet = 0;
box.style.height = '100%';
let myId = localStorage.getItem('id');
if (!myId) { myId = 'sahra-' + Math.random().toString(36).slice(2, 12); localStorage.setItem('id', myId); }
for (const k of ['nick', 'face']) {
  $(k).value = localStorage.getItem(k) || $(k).value;
  $(k).onchange = () => localStorage.setItem(k, $(k).value);
}
const me = () => ({name: $('nick').value.trim() || 'صديق', face: $('face').value});
let friends = JSON.parse(localStorage.getItem('friends') || '[]');
function save(f) {
  friends = friends.filter(x => x.id !== f.id).concat(f);
  localStorage.setItem('friends', JSON.stringify(friends));
  draw();
}
function draw() {
  $('friends').textContent = friends.length ? '' : 'أرسل رابط «أضفني» لصاحبك، وخله يرسل لك رابطه.';
  for (const f of friends) {
    const b = document.createElement('button');
    b.textContent = f.face + ' ' + f.name + ' 📞';
    b.style.margin = '0 0 6px 6px';
    b.onclick = () => dial(f.id);
    $('friends').append(b);
  }
}
draw();
const q = new URLSearchParams(location.search);
if (/^sahra-[a-z0-9]+$/.test(q.get('add') || '') && q.get('add') !== myId) {
  save({id: q.get('add'), name: q.get('n') || 'صديق', face: q.get('f') || '😎'});
  history.replaceState(null, '', location.pathname);
}
$('invite').onclick = () => {
  const m = me();
  const link = location.origin + location.pathname + '?' + new URLSearchParams({add: myId, n: m.name, f: m.face});
  if (navigator.share) navigator.share({url: link}).catch(() => {});
  else navigator.clipboard.writeText(link).then(() => say('انسخ رابطك تم، أرسله لصاحبك'));
};
const send = d => { if (live && conn.open) conn.send(d); };
function add(t) {
  const p = document.createElement('p');
  p.textContent = t;
  $('log').append(p);
  $('log').scrollTop = 1e6;
}
function fly(e) {
  const s = document.createElement('span');
  s.className = 'fly';
  s.textContent = e;
  s.style.left = 10 + Math.random() * 70 + '%';
  document.body.append(s);
  setTimeout(() => s.remove(), 2000);
}
async function media() {
  if (stream) return true;
  try { stream = await navigator.mediaDevices.getUserMedia({audio: {echoCancellation: true}, video: {width: 480}}); }
  catch (e) {
    try { stream = await navigator.mediaDevices.getUserMedia({audio: true}); }
    catch (e2) { say('اسمح للمايك من إعدادات المتصفح'); return false; }
  }
  $('me').srcObject = stream;
  return true;
}
const peer = new Peer(myId);
peer.on('open', () => say('جاهز ✨'));
peer.on('error', e => say(e.type === 'peer-unavailable' ? 'صاحبك مو فاتح التطبيق' : 'تعذر الاتصال: ' + e.type));
function wire(c) {
  c.on('data', d => { if (c === conn) receive(d); });
  c.on('close', () => { if (c === conn) hang('انتهت المكالمة'); });
}
async function dial(id) {
  if (!await media()) return;
  hang('يرن…');
  conn = peer.connect(id, {metadata: me()});
  wire(conn);
}
peer.on('connection', c => {
  if (conn) return c.on('open', () => c.close());
  conn = c;
  wire(c);
  const m = c.metadata || {};
  $('who').textContent = (m.face || '📞') + ' ' + (m.name || 'صديق') + ' يتصل';
  $('ring').hidden = false;
  navigator.vibrate?.([300, 200, 300]);
});
$('yes').onclick = async () => {
  if (!await media()) return;
  $('ring').hidden = true;
  if (!conn) return;
  live = true;
  conn.send({t: 'accept'});
  say('متصلين ✅');
};
$('no').onclick = () => hang('رفضت المكالمة');
$
