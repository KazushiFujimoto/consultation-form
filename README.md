<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>地域おこし協力隊　相談対応記録票</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Helvetica Neue',Arial,'Hiragino Kaku Gothic ProN','Hiragino Sans',Meiryo,sans-serif;font-size:14px;color:#222;background:#f4f4f0;min-height:100vh}
.app{max-width:880px;margin:0 auto;padding:1.5rem 1rem 3rem}
h1{font-size:18px;font-weight:700;text-align:center;margin-bottom:4px;letter-spacing:0.04em}
.subtitle{font-size:11px;color:#666;text-align:center;margin-bottom:1.5rem}
.section{background:#fff;border:1px solid #ddd;border-radius:8px;padding:1rem 1.25rem;margin-bottom:1rem}
.section-title{font-size:13px;font-weight:700;border-bottom:1px solid #eee;padding-bottom:8px;margin-bottom:12px;color:#333}
.row{display:grid;gap:12px;margin-bottom:10px}
.row-2{grid-template-columns:1fr 1fr}
.row-3{grid-template-columns:1fr 1fr 1fr}
.field label{font-size:11px;color:#666;display:block;margin-bottom:4px;font-weight:600}
.field input[type=text],.field input[type=date],.field input[type=time],.field select,.field textarea{
  width:100%;font-size:13px;padding:6px 8px;border:1px solid #ccc;border-radius:5px;background:#fff;color:#222;
  font-family:'Helvetica Neue',Arial,'Hiragino Kaku Gothic ProN','Hiragino Sans',Meiryo,sans-serif;
}
.field input:focus,.field select:focus,.field textarea:focus{outline:2px solid #888;outline-offset:1px;border-color:#888}
.field textarea{resize:vertical;min-height:80px;line-height:1.6}
.checkbox-group{display:flex;flex-wrap:wrap;gap:6px 14px}
.checkbox-group label{display:flex;align-items:center;gap:5px;font-size:13px;cursor:pointer;color:#222}
.checkbox-group input[type=checkbox],.checkbox-group input[type=radio]{width:14px;height:14px;cursor:pointer;accent-color:#555}
.inline-input{width:90px;display:inline-block;padding:2px 5px;font-size:12px;border:1px solid #ccc;border-radius:4px;margin-left:2px;vertical-align:middle}
.sign-area{border:1px dashed #bbb;border-radius:6px;background:#fafafa;position:relative;overflow:hidden}
.sign-area canvas{display:block;width:100%;height:120px;cursor:crosshair;touch-action:none}
.sign-label{font-size:11px;color:#888;padding:4px 8px 0;font-weight:600}
.sign-hint{font-size:10px;color:#aaa;text-align:center;position:absolute;top:50%;left:50%;transform:translate(-50%,-50%);pointer-events:none;user-select:none}
.sign-clear{font-size:11px;color:#888;border:none;background:none;cursor:pointer;padding:2px 8px 4px;text-decoration:underline;display:block;margin-left:auto}
.sign-row{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.btn-row{display:flex;gap:10px;justify-content:center;margin-top:1.5rem;flex-wrap:wrap}
button{
  font-family:'Helvetica Neue',Arial,'Hiragino Kaku Gothic ProN','Hiragino Sans',Meiryo,sans-serif;
  font-size:13px;padding:9px 22px;border-radius:6px;cursor:pointer;
  border:1px solid #bbb;background:#fff;color:#333;transition:background 0.15s;
}
button:hover{background:#f0f0f0}
.btn-primary{background:#333;color:#fff;border-color:#333;font-weight:600}
.btn-primary:hover{background:#555;border-color:#555}
.btn-danger{border-color:#c00;color:#c00}
.btn-danger:hover{background:#fff0f0}
.tab-bar{display:flex;gap:4px;margin-bottom:1rem}
.tab{padding:8px 18px;border:1px solid #ccc;border-radius:6px;background:#fff;color:#888;cursor:pointer;font-size:13px;transition:all 0.15s}
.tab.active{background:#333;color:#fff;border-color:#333;font-weight:600}
.page{display:none}
.page.active{display:block}
.toast{position:fixed;top:20px;left:50%;transform:translateX(-50%);background:#333;color:#fff;padding:10px 24px;border-radius:20px;font-size:13px;z-index:999;opacity:0;transition:opacity 0.3s;pointer-events:none;white-space:nowrap}
.toast.show{opacity:1}
.save-item{display:flex;justify-content:space-between;align-items:center;padding:10px 12px;border:1px solid #e8e8e8;border-radius:6px;margin-bottom:8px;background:#fff;gap:12px}
.save-item-info{font-size:11px;color:#888;margin-top:2px}
.save-item-btns{display:flex;gap:6px;flex-shrink:0}
.save-item-btns button{padding:5px 12px;font-size:11px}
.city-confirm{background:#f8f8f6;border-radius:6px;padding:10px 12px;margin-top:4px}
.empty-msg{font-size:13px;color:#999;padding:12px 0;text-align:center}
@media(max-width:600px){
  .row-2,.row-3,.sign-row{grid-template-columns:1fr}
  .save-item{flex-direction:column;align-items:flex-start}
}
</style>
</head>
<body>

<div class="app">
  <h1>地域おこし協力隊　相談対応記録票</h1>
  <p class="subtitle">委託業務名：真庭市地域おこし協力隊活動管理等業務　／　受託者名：一般社団法人 コミュニティデザイン</p>

  <div class="tab-bar">
    <button class="tab active" onclick="switchTab('form',this)">✏️ 入力フォーム</button>
    <button class="tab" onclick="switchTab('list',this)">📋 保存済み一覧</button>
  </div>

  <!-- 入力フォーム -->
  <div id="page-form" class="page active">

    <div class="section">
      <div class="section-title">１　相談対応概要</div>
      <div class="row row-2">
        <div class="field"><label>相談日</label><input type="date" id="f-date"></div>
        <div class="field"><label>曜日・時間帯</label>
          <div style="display:flex;gap:6px;align-items:center">
            <select id="f-dow" style="width:65px"><option>月</option><option>火</option><option>水</option><option>木</option><option>金</option><option>土</option><option>日</option></select>
            <input type="time" id="f-time-start" style="flex:1">
            <span style="font-size:12px;color:#888">〜</span>
            <input type="time" id="f-time-end" style="flex:1">
          </div>
        </div>
      </div>
      <div class="row">
        <div class="field"><label>相談場所</label>
          <div class="checkbox-group">
            <label><input type="checkbox" name="place" value="交流定住センター">交流定住センター</label>
            <label><input type="checkbox" name="place" value="市役所">市役所</label>
            <label><input type="checkbox" name="place" value="現地">現地</label>
            <label><input type="checkbox" name="place" value="オンライン">オンライン</label>
            <label><input type="checkbox" name="place" value="電話">電話</label>
            <label><input type="checkbox" name="place" value="その他_place">その他（<input type="text" id="f-place-other" class="inline-input" style="width:90px">）</label>
          </div>
        </div>
      </div>
      <div class="row row-2">
        <div class="field"><label>相談区分</label>
          <div class="checkbox-group">
            <label><input type="radio" name="category" value="着任前相談">着任前相談</label>
            <label><input type="radio" name="category" value="着任後相談">着任後相談</label>
          </div>
        </div>
        <div class="field"><label>相談方法</label>
          <div class="checkbox-group">
            <label><input type="checkbox" name="method" value="対面">対面</label>
            <label><input type="checkbox" name="method" value="電話">電話</label>
            <label><input type="checkbox" name="method" value="メール">メール</label>
            <label><input type="checkbox" name="method" value="オンライン">オンライン</label>
          </div>
        </div>
      </div>
      <div class="row row-2">
        <div class="field"><label>対応者</label><input type="text" id="f-staff"></div>
        <div class="field"><label>隊員氏名</label><input type="text" id="f-member"></div>
      </div>
      <div class="field"><label>所属・活動分野</label><input type="text" id="f-division"></div>
    </div>

    <div class="section">
      <div class="section-title">２　相談内容</div>
      <div class="checkbox-group" style="margin-bottom:12px">
        <label><input type="checkbox" name="content" value="募集内容説明">募集内容説明</label>
        <label><input type="checkbox" name="content" value="活動内容説明">活動内容説明</label>
        <label><input type="checkbox" name="content" value="移住相談">移住相談</label>
        <label><input type="checkbox" name="content" value="住居相談">住居相談</label>
        <label><input type="checkbox" name="content" value="着任準備相談">着任準備相談</label>
        <label><input type="checkbox" name="content" value="地域情報提供">地域情報提供</label>
        <label><input type="checkbox" name="content" value="面談調整">面談調整</label>
        <label><input type="checkbox" name="content" value="活動相談">活動相談</label>
        <label><input type="checkbox" name="content" value="地域との調整">地域との調整</label>
        <label><input type="checkbox" name="content" value="生活相談">生活相談</label>
        <label><input type="checkbox" name="content" value="予算・活動費">予算・活動費</label>
        <label><input type="checkbox" name="content" value="人間関係">人間関係</label>
        <label><input type="checkbox" name="content" value="情報発信">情報発信</label>
        <label><input type="checkbox" name="content" value="イベント企画">イベント企画</label>
        <label><input type="checkbox" name="content" value="定住・進路">定住・進路</label>
        <label><input type="checkbox" name="content" value="その他_content">その他（<input type="text" id="f-content-other" class="inline-input">）</label>
      </div>
      <div class="field"><label>【相談内容（具体的に記載）】</label><textarea id="f-content-detail" rows="5"></textarea></div>
    </div>

    <div class="section">
      <div class="section-title">３　対応内容・助言内容</div>
      <div class="field"><label>【実施した対応・助言】</label><textarea id="f-response" rows="5"></textarea></div>
    </div>

    <div class="section">
      <div class="section-title">４　今後の対応</div>
      <div class="checkbox-group" style="margin-bottom:12px">
        <label><input type="checkbox" name="next" value="継続支援を行う">継続支援を行う</label>
        <label><input type="checkbox" name="next" value="市へ情報共有する">市へ情報共有する</label>
        <label><input type="checkbox" name="next" value="関係機関へつなぐ">関係機関へつなぐ</label>
        <label><input type="checkbox" name="next" value="地域関係者と調整する">地域関係者と調整する</label>
        <label><input type="checkbox" name="next" value="対応完了">対応完了</label>
        <label><input type="checkbox" name="next" value="その他_next">その他（<input type="text" id="f-next-other" class="inline-input">）</label>
      </div>
      <div class="field"><label>【今後の対応内容】</label><textarea id="f-next-detail" rows="4"></textarea></div>
    </div>

    <div class="section">
      <div class="section-title">５　確認欄（署名）</div>
      <p style="font-size:11px;color:#888;margin-bottom:10px">マウスまたはタッチで署名してください</p>
      <div class="sign-row">
        <div>
          <div class="sign-label">地域おこし協力隊員</div>
          <div class="sign-area">
            <canvas id="sign-member"></canvas>
            <span class="sign-hint" id="hint-member">ここに署名</span>
          </div>
          <button class="sign-clear" onclick="clearSign('sign-member','hint-member')">クリア</button>
        </div>
        <div>
          <div class="sign-label">対応者（受託事業者）</div>
          <div class="sign-area">
            <canvas id="sign-staff"></canvas>
            <span class="sign-hint" id="hint-staff">ここに署名</span>
          </div>
          <button class="sign-clear" onclick="clearSign('sign-staff','hint-staff')">クリア</button>
        </div>
      </div>
    </div>

    <div class="section">
      <div class="section-title">６　市確認欄（必要時）</div>
      <div class="city-confirm">
        <div class="row row-2">
          <div class="field"><label>確認日</label><input type="date" id="f-city-date"></div>
          <div class="field"><label>確認者</label><input type="text" id="f-city-person"></div>
        </div>
      </div>
    </div>

    <div class="btn-row">
      <button onclick="saveRecord()">💾 保存</button>
      <button class="btn-primary" onclick="exportPDF()">📄 PDF出力</button>
      <button class="btn-danger" onclick="clearForm()">🗑 クリア</button>
    </div>

  </div><!-- /page-form -->

  <!-- 一覧 -->
  <div id="page-list" class="page">
    <div class="section">
      <div class="section-title">保存済み記録一覧</div>
      <div id="save-list-container"><p class="empty-msg">読み込み中...</p></div>
    </div>
  </div>

</div><!-- /app -->

<div class="toast" id="toast"></div>

<script>
let currentId = null;

function switchTab(t, btn){
  document.querySelectorAll('.tab').forEach(b => b.classList.remove('active'));
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-'+t).classList.add('active');
  btn.classList.add('active');
  if(t === 'list') renderList();
}

function showToast(msg){
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.classList.add('show');
  setTimeout(() => el.classList.remove('show'), 2500);
}

function getChecked(name){
  return [...document.querySelectorAll(`input[name="${name}"]:checked`)].map(e => e.value);
}
function setChecked(name, vals){
  document.querySelectorAll(`input[name="${name}"]`).forEach(e => {
    e.checked = vals && vals.includes(e.value);
  });
}

function getFormData(){
  return {
    id: currentId || Date.now(),
    date: document.getElementById('f-date').value,
    dow: document.getElementById('f-dow').value,
    timeStart: document.getElementById('f-time-start').value,
    timeEnd: document.getElementById('f-time-end').value,
    places: getChecked('place'),
    placeOther: document.getElementById('f-place-other').value,
    category: document.querySelector('input[name="category"]:checked')?.value || '',
    methods: getChecked('method'),
    staff: document.getElementById('f-staff').value,
    member: document.getElementById('f-member').value,
    division: document.getElementById('f-division').value,
    contents: getChecked('content'),
    contentOther: document.getElementById('f-content-other').value,
    contentDetail: document.getElementById('f-content-detail').value,
    response: document.getElementById('f-response').value,
    nexts: getChecked('next'),
    nextOther: document.getElementById('f-next-other').value,
    nextDetail: document.getElementById('f-next-detail').value,
    cityDate: document.getElementById('f-city-date').value,
    cityPerson: document.getElementById('f-city-person').value,
    signMember: document.getElementById('sign-member').toDataURL(),
    signStaff: document.getElementById('sign-staff').toDataURL(),
    savedAt: new Date().toLocaleString('ja-JP')
  };
}

function setFormData(d){
  currentId = d.id;
  document.getElementById('f-date').value = d.date || '';
  document.getElementById('f-dow').value = d.dow || '月';
  document.getElementById('f-time-start').value = d.timeStart || '';
  document.getElementById('f-time-end').value = d.timeEnd || '';
  setChecked('place', d.places);
  document.getElementById('f-place-other').value = d.placeOther || '';
  if(d.category){
    const r = document.querySelector(`input[name="category"][value="${d.category}"]`);
    if(r) r.checked = true;
  }
  setChecked('method', d.methods);
  document.getElementById('f-staff').value = d.staff || '';
  document.getElementById('f-member').value = d.member || '';
  document.getElementById('f-division').value = d.division || '';
  setChecked('content', d.contents);
  document.getElementById('f-content-other').value = d.contentOther || '';
  document.getElementById('f-content-detail').value = d.contentDetail || '';
  document.getElementById('f-response').value = d.response || '';
  setChecked('next', d.nexts);
  document.getElementById('f-next-other').value = d.nextOther || '';
  document.getElementById('f-next-detail').value = d.nextDetail || '';
  document.getElementById('f-city-date').value = d.cityDate || '';
  document.getElementById('f-city-person').value = d.cityPerson || '';
  if(d.signMember) loadSign('sign-member', 'hint-member', d.signMember);
  if(d.signStaff) loadSign('sign-staff', 'hint-staff', d.signStaff);
}

function loadSign(id, hintId, dataUrl){
  const c = document.getElementById(id);
  const ctx = c.getContext('2d');
  const img = new Image();
  img.onload = () => {
    ctx.clearRect(0, 0, c.width, c.height);
    ctx.drawImage(img, 0, 0, c.width, c.height);
    const hint = document.getElementById(hintId);
    if(hint) hint.style.display = 'none';
  };
  img.src = dataUrl;
}

function saveRecord(){
  const d = getFormData();
  const stored = JSON.parse(localStorage.getItem('kiroku_records') || '[]');
  const idx = stored.findIndex(r => r.id === d.id);
  if(idx >= 0) stored[idx] = d;
  else stored.push(d);
  localStorage.setItem('kiroku_records', JSON.stringify(stored));
  showToast('保存しました');
}

function renderList(){
  const stored = JSON.parse(localStorage.getItem('kiroku_records') || '[]');
  const el = document.getElementById('save-list-container');
  if(!stored.length){
    el.innerHTML = '<p class="empty-msg">保存済みの記録はありません</p>';
    return;
  }
  el.innerHTML = stored.slice().reverse().map(r => `
    <div class="save-item">
      <div>
        <div style="font-size:13px;font-weight:600">${r.date || '日付未設定'}（${r.dow || ''}）　${r.member || '氏名未記入'}</div>
        <div class="save-item-info">保存日時：${r.savedAt}</div>
      </div>
      <div class="save-item-btns">
        <button onclick="loadRecord(${r.id})">✏️ 編集</button>
        <button class="btn-danger" onclick="deleteRecord(${r.id})">🗑 削除</button>
        <button class="btn-primary" onclick="exportPDFById(${r.id})">📄 PDF</button>
      </div>
    </div>`).join('');
}

function loadRecord(id){
  const stored = JSON.parse(localStorage.getItem('kiroku_records') || '[]');
  const r = stored.find(x => x.id === id);
  if(!r) return;
  clearForm(true);
  setTimeout(() => {
    setFormData(r);
    document.querySelectorAll('.tab').forEach((b,i) => b.classList.toggle('active', i===0));
    document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
    document.getElementById('page-form').classList.add('active');
    showToast('記録を読み込みました');
  }, 50);
}

function deleteRecord(id){
  if(!confirm('この記録を削除しますか？')) return;
  const stored = JSON.parse(localStorage.getItem('kiroku_records') || '[]');
  localStorage.setItem('kiroku_records', JSON.stringify(stored.filter(r => r.id !== id)));
  showToast('削除しました');
  renderList();
}

function exportPDFById(id){
  const stored = JSON.parse(localStorage.getItem('kiroku_records') || '[]');
  const r = stored.find(x => x.id === id);
  if(r) generatePDF(r);
}
function exportPDF(){ generatePDF(getFormData()); }

function generatePDF(d){
  const { jsPDF } = window.jspdf;
  const doc = new jsPDF({ orientation: 'portrait', unit: 'mm', format: 'a4' });
  const W = 210, ml = 14, mr = 14, cw = W - ml - mr;
  let y = 16;

  const setB = () => doc.setFont('helvetica','bold');
  const setN = () => doc.setFont('helvetica','normal');

  setB(); doc.setFontSize(13);
  doc.text('地域おこし協力隊　相談対応記録票', W/2, y, {align:'center'}); y += 6;
  setN(); doc.setFontSize(8.5);
  doc.text('委託業務名：真庭市地域おこし協力隊活動管理等業務　　受託者名：一般社団法人 コミュニティデザイン', W/2, y, {align:'center'}); y += 5;
  doc.setDrawColor(160); doc.line(ml, y, W-mr, y); y += 5;

  const secTitle = (n, t) => {
    setB(); doc.setFontSize(9.5);
    doc.text(n + '　' + t, ml, y); y += 5;
  };

  const tRow = (label, val, lw=44, h=7) => {
    const lines = doc.splitTextToSize(val||'', cw-lw-3);
    const rh = Math.max(h, lines.length*4.5+3);
    doc.setDrawColor(180); doc.setFillColor(248,248,248);
    doc.rect(ml, y, lw, rh, 'FD');
    doc.rect(ml+lw, y, cw-lw, rh, 'D');
    setB(); doc.setFontSize(8); doc.text(label, ml+1.5, y+rh/2+1.5);
    setN(); doc.setFontSize(8.5);
    lines.forEach((l,i) => doc.text(l, ml+lw+2, y+4+i*4.5));
    y += rh;
  };

  const textBlock = (label, val, h=24) => {
    setB(); doc.setFontSize(8); doc.text(label, ml, y); y += 4;
    doc.setDrawColor(180); doc.rect(ml, y, cw, h);
    if(val){
      setN(); doc.setFontSize(8);
      const lines = doc.splitTextToSize(val, cw-4);
      lines.forEach((l,i) => { if(y+5+i*4 < y+h-1) doc.text(l, ml+2, y+4.5+i*4); });
    }
    y += h+4;
  };

  const checkLine = (vals, other, otherVal) => {
    setN(); doc.setFontSize(8); doc.setDrawColor(160);
    let x = ml;
    const all = [...(vals||[])];
    if(other && otherVal) all.push('その他（'+otherVal+'）');
    all.forEach(v => {
      const w = doc.getTextWidth(v) + 9;
      if(x + w > W - mr - 2){ x = ml; y += 5; }
      doc.rect(x, y-3.5, 3.5, 3.5);
      doc.text('✓', x+0.2, y-0.5);
      doc.text(v, x+5, y);
      x += w + 2;
    });
    y += 6;
  };

  secTitle('１','相談対応概要');
  const dateStr = d.date ? d.date.replace(/-/g,'/') + `（${d.dow||''}）` : '';
  const timeStr = d.timeStart ? d.timeStart+(d.timeEnd?'〜'+d.timeEnd:'') : '';
  tRow('相談日時', dateStr + (timeStr ? '　'+timeStr : ''));
  const placesAll = [...(d.places||[]).filter(v=>!v.startsWith('その他'))];
  if(d.placeOther) placesAll.push('その他（'+d.placeOther+'）');
  tRow('相談場所', placesAll.join('　'));
  tRow('相談区分', d.category||'');
  tRow('相談方法', (d.methods||[]).join('　'));
  tRow('対応者', d.staff||'');
  tRow('隊員氏名', d.member||'');
  tRow('所属・活動分野', d.division||''); y += 3;

  secTitle('２','相談内容');
  checkLine(
    (d.contents||[]).filter(v=>!v.startsWith('その他')),
    (d.contents||[]).some(v=>v.startsWith('その他')),
    d.contentOther
  );
  textBlock('【相談内容（具体的に記載）】', d.contentDetail, 22);

  secTitle('３','対応内容・助言内容');
  textBlock('【実施した対応・助言】', d.response, 22);

  secTitle('４','今後の対応');
  checkLine(
    (d.nexts||[]).filter(v=>!v.startsWith('その他')),
    (d.nexts||[]).some(v=>v.startsWith('その他')),
    d.nextOther
  );
  textBlock('【今後の対応内容】', d.nextDetail, 20);

  secTitle('５','確認欄');
  const signH = 26;
  doc.setDrawColor(180); doc.setFillColor(248,248,248);
  doc.rect(ml, y, cw/2, signH+8, 'FD');
  doc.rect(ml+cw/2, y, cw/2, signH+8, 'FD');
  setB(); doc.setFontSize(8);
  doc.text('地域おこし協力隊員', ml+2, y+4.5);
  doc.text('対応者（受託事業者）', ml+cw/2+2, y+4.5);

  const drawSign = (dataUrl, sx, sy, sw, sh) => {
    try {
      const tmpC = document.createElement('canvas');
      tmpC.width = 400; tmpC.height = 120;
      const tmpCtx = tmpC.getContext('2d');
      const img = new Image();
      img.src = dataUrl;
      tmpCtx.drawImage(img, 0, 0, 400, 120);
      doc.addImage(tmpC.toDataURL('image/png'), sx, sy, sw, sh);
    } catch(e){}
  };
  if(d.signMember) drawSign(d.signMember, ml+1, y+6, cw/2-2, signH);
  if(d.signStaff)  drawSign(d.signStaff,  ml+cw/2+1, y+6, cw/2-2, signH);
  y += signH + 12;

  secTitle('６','市確認欄（必要時）');
  tRow('確認日', d.cityDate ? d.cityDate.replace(/-/g,'/') : '');
  tRow('確認者', d.cityPerson||'');

  const fname = `相談対応記録票_${(d.date||'未設定').replace(/-/g,'')}_${d.member||'未記入'}.pdf`;
  doc.save(fname);
  showToast('PDFを出力しました');
}

function clearForm(silent){
  currentId = null;
  document.getElementById('f-date').value = '';
  document.getElementById('f-dow').value = '月';
  document.getElementById('f-time-start').value = '';
  document.getElementById('f-time-end').value = '';
  document.querySelectorAll('input[type=checkbox]').forEach(e => e.checked = false);
  document.querySelectorAll('input[type=radio]').forEach(e => e.checked = false);
  document.querySelectorAll('input[type=text]').forEach(e => e.value = '');
  document.querySelectorAll('textarea').forEach(e => e.value = '');
  clearSign('sign-member','hint-member');
  clearSign('sign-staff','hint-staff');
  if(!silent) showToast('フォームをクリアしました');
}

function setupSign(id, hintId){
  const c = document.getElementById(id);
  const dpr = window.devicePixelRatio || 1;
  const w = c.parentElement.clientWidth || 380;
  c.width  = w * dpr;
  c.height = 120 * dpr;
  c.style.width  = '100%';
  c.style.height = '120px';
  const ctx = c.getContext('2d');
  ctx.scale(dpr, dpr);
  ctx.strokeStyle = '#111';
  ctx.lineWidth = 2;
  ctx.lineCap = 'round';
  ctx.lineJoin = 'round';

  let drawing = false, lx = 0, ly = 0;
  const pos = e => {
    const r = c.getBoundingClientRect();
    const t = e.touches ? e.touches[0] : e;
    return {
      x: (t.clientX - r.left) * (c.width / r.width) / dpr,
      y: (t.clientY - r.top) * (c.height / r.height) / dpr
    };
  };
  const hideHint = () => {
    const hint = document.getElementById(hintId);
    if(hint) hint.style.display = 'none';
  };
  c.addEventListener('mousedown',  e => { drawing=true; const p=pos(e); lx=p.x; ly=p.y; hideHint(); });
  c.addEventListener('mousemove',  e => { if(!drawing)return; const p=pos(e); ctx.beginPath(); ctx.moveTo(lx,ly); ctx.lineTo(p.x,p.y); ctx.stroke(); lx=p.x; ly=p.y; });
  c.addEventListener('mouseup',    () => drawing=false);
  c.addEventListener('mouseleave', () => drawing=false);
  c.addEventListener('touchstart', e => { e.preventDefault(); drawing=true; const p=pos(e); lx=p.x; ly=p.y; hideHint(); }, {passive:false});
  c.addEventListener('touchmove',  e => { e.preventDefault(); if(!drawing)return; const p=pos(e); ctx.beginPath(); ctx.moveTo(lx,ly); ctx.lineTo(p.x,p.y); ctx.stroke(); lx=p.x; ly=p.y; }, {passive:false});
  c.addEventListener('touchend',   () => drawing=false);
}

function clearSign(id, hintId){
  const c = document.getElementById(id);
  const ctx = c.getContext('2d');
  ctx.clearRect(0, 0, c.width, c.height);
  const hint = document.getElementById(hintId);
  if(hint) hint.style.display = '';
}

window.addEventListener('load', () => {
  setupSign('sign-member','hint-member');
  setupSign('sign-staff','hint-staff');
  const today = new Date().toISOString().split('T')[0];
  document.getElementById('f-date').value = today;
});
</script>
</body>
</html>
