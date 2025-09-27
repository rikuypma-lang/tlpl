<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Tattoo Artists | 紹介サイト（シンプル版）</title>
  <style>
    :root{
      --bg:#0f1115; --panel:#151922; --accent:#ffd23f; --text:#e8ecf1; --muted:#a4acb8; --chip:#1f2532;
      --radius:16px;
    }
    *{box-sizing:border-box}
    body{margin:0;background:linear-gradient(180deg,#0d1016,#121723 60%,#0f1115);color:var(--text);font-family:ui-sans-serif,system-ui,-apple-system,Segoe UI,Roboto,Helvetica,Arial}
    .wrap{max-width:1200px;margin:0 auto;padding:24px}
    header{display:flex;gap:16px;align-items:center;justify-content:space-between;margin-bottom:18px}
    .brand{display:flex;align-items:center;gap:12px}
    .logo{width:40px;height:40px;border-radius:50%;background:radial-gradient(circle at 30% 30%,#30364a,transparent 60%),linear-gradient(135deg,#242a38,#171b26)}
    h1{font-size:20px;margin:0;letter-spacing:.5px}
    .toolbar{display:grid;grid-template-columns:1fr auto;gap:12px;width:100%}
    .search{display:flex;gap:8px;background:var(--panel);border-radius:999px;padding:10px 12px;border:1px solid #22283a}
    .search input{flex:1;background:transparent;border:none;color:var(--text);outline:none;font-size:14px}
    .search .pill{background:var(--chip);border:1px solid #263047;border-radius:999px;padding:8px 12px;font-size:12px;cursor:pointer;white-space:nowrap}
    .search .pill.active{background:var(--accent);color:#13151b;border-color:#c3a400}
    .chips{display:flex;gap:8px;overflow:auto;padding-bottom:2px}
    .grid{display:grid;grid-template-columns:repeat(12,1fr);gap:16px;margin-top:16px}
    @media (max-width:1000px){.grid{grid-template-columns:repeat(8,1fr)}}
    @media (max-width:680px){.grid{grid-template-columns:repeat(4,1fr)}}
    .card{grid-column:span 4;background:var(--panel);border:1px solid #1f2534;border-radius:var(--radius);overflow:hidden;display:flex;flex-direction:column;transition:transform .12s ease, box-shadow .12s ease}
    .card:hover{transform:translateY(-2px);box-shadow:0 8px 24px rgba(0,0,0,.25)}
    .thumb{aspect-ratio:16/10;background:
      radial-gradient(120px 80px at 70% 30%, #39425a, transparent 60%),
      radial-gradient(120px 80px at 30% 70%, #20283a, transparent 60%),
      linear-gradient(135deg,#1a2030,#111623)}
    .thumb img{width:100%;height:100%;object-fit:cover;display:block}
    .body{padding:14px}
    .name{font-weight:700;font-size:16px;margin:0 0 6px}
    .meta{font-size:12px;color:var(--muted);display:flex;gap:8px;flex-wrap:wrap}
    .tags{display:flex;gap:6px;flex-wrap:wrap;margin-top:10px}
    .tag{background:var(--chip);border:1px solid #263047;color:#c9d1e3;font-size:11px;padding:4px 8px;border-radius:999px}
    .actions{display:flex;gap:8px;margin-top:12px}
    .btn{flex:1;display:inline-block;text-align:center;padding:10px 12px;border-radius:10px;border:1px solid #2a3146;background:#1b2131;color:#eaeef8;font-weight:600;cursor:pointer}
    .btn.primary{background:var(--accent);color:#121419;border-color:#d5b200}
    .empty{opacity:.7;border:1px dashed #2b3246;padding:20px;border-radius:12px;text-align:center;margin-top:16px}

    /* Modal */
    dialog{width:min(920px,96vw);border:none;border-radius:20px;padding:0;overflow:hidden;background:#0f1320;color:var(--text);box-shadow:0 24px 60px rgba(0,0,0,.5)}
    .modal-head{display:flex;align-items:center;justify-content:space-between;padding:14px 16px;border-bottom:1px solid #232a3e;background:#121728}
    .modal-body{display:grid;grid-template-columns:1.15fr .85fr;gap:14px;padding:16px}
    @media (max-width:820px){.modal-body{grid-template-columns:1fr}}
    .gallery{display:grid;grid-template-columns:repeat(6,1fr);gap:8px}
    .gallery .shot{grid-column:span 3;aspect-ratio:1/1;border-radius:12px;overflow:hidden;background:linear-gradient(135deg,#1a2030,#0e1320);border:1px solid #232a3e}
    .gallery .shot:nth-child(1){grid-column:span 6;aspect-ratio:16/9}
    .gallery img{width:100%;height:100%;object-fit:cover;display:block}
    .profile{background:#0d1220;border:1px solid #232a3e;border-radius:16px;padding:14px}
    .profile h3{margin:0 0 8px}
    .profile p{margin:8px 0;color:#cfd6e6;font-size:14px;line-height:1.7}
    .profile .kv{font-size:13px;color:var(--muted);display:grid;grid-template-columns:auto 1fr;gap:6px 10px;margin-top:8px}
    .socials{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}
    .soc{font-size:12px;border:1px solid #2a3146;background:#171c2b;padding:8px 10px;border-radius:999px;color:#e6ecfb;text-decoration:none}
    .close{all:unset;cursor:pointer;font-weight:700;padding:6px 10px;border-radius:8px;background:#1a2030;border:1px solid #2a3046}
    .footnote{font-size:12px;color:#9aa3b5;margin-top:20px;text-align:center}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo" aria-hidden="true"></div>
        <h1>タトゥーアーティスト紹介</h1>
      </div>
      <div class="toolbar">
        <div class="search">
          <input id="q" placeholder="名前、スタイル、キーワードで検索（例: 和彫り, Black&Grey, Neo Traditional）" />
          <div class="chips" id="chips"></div>
        </div>
        <button class="pill" id="reset">条件リセット</button>
      </div>
    </header>

    <section id="cards" class="grid" aria-live="polite"></section>
    <div id="empty" class="empty" style="display:none;">条件に一致するアーティストが見つかりませんでした。</div>
    <p class="footnote">※ データ編集はコード内の <code>ARTISTS</code> 配列を変更してください。</p>
  </div>

  <dialog id="modal">
    <div class="modal-head">
      <strong id="m-name">Artist</strong>
      <button class="close" onclick="modal.close()">閉じる</button>
    </div>
    <div class="modal-body">
      <div>
        <div class="gallery" id="m-gallery"></div>
      </div>
      <div class="profile">
        <h3 id="m-title"></h3>
        <p id="m-bio"></p>
        <div class="kv">
          <span>拠点</span><span id="m-city"></span>
          <span>スタイル</span><span id="m-styles"></span>
          <span>予約</span><span id="m-book"></span>
        </div>
        <div class="socials" id="m-links"></div>
        <div class="actions" style="margin-top:12px">
          <a id="m-contact" class="btn primary" target="_blank" rel="noopener">予約・問い合わせ</a>
          <a id="m-insta" class="btn" target="_blank" rel="noopener">Instagram</a>
        </div>
      </div>
    </div>
  </dialog>

  <script>
    // ====== ここを編集：アーティストデータ ======
    const ARTISTS = [
      {
        id:"a_yumi",
        name:"Yumi",
        city:"東京・渋谷",
        title:"Black & Grey / 写実",
        styles:["Black&Grey","Realism","Portrait"],
        keywords:["写実","ポートレート","fine line","flower"],
        bio:"繊細な明暗表現と肌なじみ重視の写実を得意とします。初めての方にも丁寧にカウンセリングします。",
        cover:"", // 画像URL（空ならダミー背景）
        shots:["","",""], // 作品画像URL（空ならダミー）
        links:{
          website:"https://example.com/yumi",
          instagram:"https://instagram.com/",
          mail:"mailto:booking@yumi.example"
        },
        booking:"DM / メール / Webフォーム"
      },
      {
        id:"a_ryu",
        name:"Ryu",
        city:"大阪・堀江",
        title:"和彫り / Neo Traditional",
        styles:["和彫り","Neo Traditional","Color"],
        keywords:["龍","牡丹","鯉","波","kolor"],
        bio:"伝統モチーフを現代色彩で再構成。大型の背中一面・袖物に対応。",
        cover:"",
        shots:["","","",""],
        links:{
          website:"",
          instagram:"https://instagram.com/",
          mail:"mailto:ryu@example.com"
        },
        booking:"要予約（要デポジット）"
      },
      {
        id:"a_mika",
        name:"Mika",
        city:"福岡・天神",
        title:"Fine Line / ミニマル",
        styles:["Fine Line","Minimal","Lettering"],
        keywords:["細線","文字","シンプル","ラインアート"],
        bio:"ミニマルな構図と極細ライン。小さめワンポイントやレタリングが中心。",
        cover:"",
        shots:["",""],
        links:{
          website:"",
          instagram:"https://instagram.com/",
          mail:"mailto:mika@example.com"
        },
        booking:"空き状況はDMで確認"
      }
    ];

    // 全スタイルのチップを自動生成
    const ALL_STYLES = Array.from(new Set(ARTISTS.flatMap(a=>a.styles)));
    const state = { q:"", styles:new Set(), };

    const elCards = document.getElementById('cards');
    const elEmpty = document.getElementById('empty');
    const chips = document.getElementById('chips');
    const modal = document.getElementById('modal');

    function chip(label){
      const b = document.createElement('button');
      b.className='pill';
      b.textContent=label;
      b.onclick=()=>{
        if(state.styles.has(label)) state.styles.delete(label);
        else state.styles.add(label);
        b.classList.toggle('active');
        render();
      };
      return b;
    }

    // ダミー画像ノード
    function placeholder(){
      const d = document.createElement('div');
      d.style.width='100%'; d.style.height='100%';
      d.style.background='repeating-linear-gradient(45deg,#1a2132,#1a2132 8px,#141a28 8px,#141a28 16px)';
      return d;
    }

    function card(a){
      const c = document.createElement('article');
      c.className='card';
      const th = document.createElement('div');
      th.className='thumb';
      if(a.cover){
        const img = document.createElement('img'); img.src=a.cover; img.alt=`${a.name} 作品`;
        th.appendChild(img);
      }
      c.appendChild(th);

      const body = document.createElement('div'); body.className='body';
      const h = document.createElement('h3'); h.className='name'; h.textContent=a.name; body.appendChild(h);
      const meta = document.createElement('div'); meta.className='meta'; meta.innerHTML = `<span>${a.city}</span><span>・</span><span>${a.title}</span>`;
      body.appendChild(meta);

      const tgs = document.createElement('div'); tgs.className='tags';
      a.styles.forEach(s=>{ const sp=document.createElement('span'); sp.className='tag'; sp.textContent=s; tgs.appendChild(sp); });
      body.appendChild(tgs);

      const acts = document.createElement('div'); acts.className='actions';
      const btn1 = document.createElement('a'); btn1.className='btn primary'; btn1.textContent='詳細を見る';
      btn1.href='#'; btn1.onclick=(e)=>{e.preventDefault(); openModal(a);};
      const btn2 = document.createElement('a'); btn2.className='btn'; btn2.textContent='Instagram'; btn2.target='_blank';
      btn2.rel='noopener'; btn2.href=a.links?.instagram || '#';
      acts.append(btn1, btn2);
      body.appendChild(acts);

      c.appendChild(body);
      return c;
    }

    function matches(a){
      // テキスト検索
      const q = state.q.trim().toLowerCase();
      const text = [a.name,a.city,a.title, ...(a.keywords||[]), ...(a.styles||[])].join(' ').toLowerCase();
      const qOK = q==="" || text.includes(q);
      // スタイル絞り込み
      const sOK = state.styles.size===0 || Array.from(state.styles).every(s => a.styles.includes(s));
      return qOK && sOK;
    }

    function render(){
      elCards.innerHTML='';
      const list = ARTISTS.filter(matches);
      list.forEach(a=>elCards.appendChild(card(a)));
      elEmpty.style.display = list.length ? 'none' : 'block';
    }

    function openModal(a){
      document.getElementById('m-name').textContent = a.name;
      document.getElementById('m-title').textContent = a.title;
      document.getElementById('m-bio').textContent = a.bio || '';
      document.getElementById('m-city').textContent = a.city || '-';
      document.getElementById('m-styles').textContent = (a.styles||[]).join(', ') || '-';
      document.getElementById('m-book').textContent = a.booking || '-';

      const links = document.getElementById('m-links'); links.innerHTML='';
      if(a.links?.website){ const w=document.createElement('a'); w.href=a.links.website; w.target='_blank'; w.rel='noopener'; w.className='soc'; w.textContent='Website'; links.appendChild(w); }
      if(a.links?.mail){ const m=document.createElement('a'); m.href=a.links.mail; m.className='soc'; m.textContent='Email'; links.appendChild(m); }

      const contact = document.getElementById('m-contact');
      contact.href = a.links?.website || a.links?.mail || a.links?.instagram || '#';
      const insta = document.getElementById('m-insta');
      insta.href = a.links?.instagram || '#';

      const gal = document.getElementById('m-gallery'); gal.innerHTML='';
      (a.shots?.length ? a.shots : ["","","",""]).forEach(url=>{
        const div = document.createElement('div'); div.className='shot';
        if(url){ const img=document.createElement('img'); img.src=url; img.alt=a.name+' 作品'; div.appendChild(img); }
        gal.appendChild(div);
      });

      modal.showModal();
    }

    // Init
    document.getElementById('q').addEventListener('input', (e)=>{ state.q = e.target.value; render(); });
    document.getElementById('reset').addEventListener('click', ()=>{
      state.q = ''; state.styles.clear();
      document.getElementById('q').value='';
      Array.from(chips.children).forEach(c=>c.classList.remove('active'));
      render();
    });

    // スタイルチップ生成
    ALL_STYLES.forEach(s=>chips.appendChild(chip(s)));
    render();
  </script>
</body>
</html>
