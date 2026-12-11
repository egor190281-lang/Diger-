# Diger-
Mmmmm
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>🏚️ Shelter Explorer</title>
<style>
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body { margin:0; padding:0; background:#1a1a2e; font-family:'Courier New',monospace; color:#eee; height:100%; width:100%; overflow:hidden; touch-action:none; user-select:none; -webkit-user-select:none; }
  #game-wrap { display:flex; flex-direction:column; align-items:center; justify-content:space-between; height:100%; width:100%; padding:6px; gap:4px; }
  #ui { display:flex; gap:5px; font-size:10px; font-weight:bold; flex-wrap:wrap; justify-content:center; }
  .stat{color:#ffd700} .gas{color:#88cc44} .hp{color:#ff6b6b} .rad{color:#8fff3f} .tool{color:#66ccff} .med{color:#ff9bb3} .ipp{color:#ffaa66} .tar{color:#cc66ff} .city{color:#66ffcc} .mastery{color:#ff44aa;font-weight:bold} .alert{color:#ff2222;font-weight:bold}
  #canvas-wrap { position:relative; flex:1; display:flex; align-items:center; justify-content:center; width:100%; min-height:0; }
  canvas { background:#3a3a4d; border:3px solid #333; box-shadow:0 0 20px rgba(0,0,0,0.7); image-rendering:pixelated; max-width:100%; max-height:100%; touch-action:none; }
  #message { position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); font-size:15px; font-weight:bold; text-shadow:2px 2px 8px black; display:none; text-align:center; background:rgba(0,0,0,0.9); padding:14px 20px; border-radius:12px; pointer-events:none; max-width:92%; line-height:1.5; z-index:10; }
  #restart-btn { display:none; margin-top:10px; padding:10px 20px; font-size:16px; font-weight:bold; background:#4CAF50; color:white; border:none; border-radius:8px; cursor:pointer; pointer-events:auto; font-family:inherit; }
  .overlay { position:absolute; top:0; left:0; width:100%; height:100%; background:rgba(10,10,20,0.97); display:none; flex-direction:column; padding:10px; z-index:20; overflow:hidden; }
  .overlay-header { display:flex; justify-content:space-between; align-items:center; margin-bottom:8px; flex-shrink:0; }
  .overlay-header h2 { margin:0; font-size:16px; }
  .overlay-tabs { display:flex; gap:5px; margin-bottom:8px; flex-shrink:0; }
  .tab { flex:1; padding:7px; font-size:11px; font-weight:bold; background:rgba(255,255,255,0.1); border:2px solid rgba(255,255,255,0.2); border-radius:6px; color:#ccc; cursor:pointer; font-family:inherit; text-align:center; }
  .tab.active { background:rgba(76,175,80,0.3); border-color:#4CAF50; color:#fff; }
  .overlay-body { flex:1; overflow-y:auto; min-height:0; -webkit-overflow-scrolling:touch; }
  #shop-exit, #inv-exit, #admin-exit, #skills-exit { margin-top:8px; padding:12px; font-size:14px; font-weight:bold; background:#f44336; color:white; border:none; border-radius:8px; cursor:pointer; font-family:inherit; flex-shrink:0; }
  .item { display:flex; align-items:center; gap:8px; background:rgba(255,255,255,0.08); border:2px solid rgba(255,255,255,0.15); border-radius:8px; padding:7px 9px; margin-bottom:6px; cursor:pointer; font-size:11px; }
  .item:active { background:rgba(255,255,255,0.18); }
  .item.owned { border-color:#4CAF50; background:rgba(76,175,80,0.15); }
  .item.locked { opacity:0.5; }
  .item.equipped { border-color:#4CAF50; background:rgba(76,175,80,0.2); }
  .item.rotten { border-color:#6a4a3a; background:rgba(106,74,58,0.15); }
  .item-icon { font-size:20px; width:32px; text-align:center; flex-shrink:0; }
  .item-info { flex:1; text-align:left; min-width:0; }
  .item-name { font-weight:bold; font-size:11px; margin-bottom:2px; }
  .item-desc { font-size:10px; color:#aaa; }
  .item-price { color:#ffd700; font-weight:bold; font-size:11px; }
  .item-action { font-size:10px; font-weight:bold; padding:3px 7px; border-radius:4px; background:rgba(255,255,255,0.15); flex-shrink:0; }
  .empty-msg { text-align:center; color:#888; padding:25px 10px; font-size:13px; }
  #controls { display:grid; grid-template-columns:repeat(4,54px); grid-template-rows:repeat(3,54px); gap:4px; touch-action:none; flex-shrink:0; margin-bottom:10px; }
  .btn { background:rgba(255,255,255,0.12); border:2px solid rgba(255,255,255,0.25); border-radius:11px; color:#fff; font-size:20px; display:flex; align-items:center; justify-content:center; cursor:pointer; user-select:none; -webkit-user-select:none; touch-action:none; transition:background 0.05s,transform 0.05s; }
  .btn:active, .btn.pressed { background:rgba(255,255,255,0.35); transform:scale(0.92); }
  .btn.empty { visibility:hidden; }
  .btn.action { background:rgba(76,175,80,0.35); border-color:rgba(76,175,80,0.6); }
  .btn.shop-btn { background:rgba(255,215,0,0.25); border-color:rgba(255,215,0,0.5); font-size:16px; }
  .btn.inv-btn { background:rgba(136,204,68,0.25); border-color:rgba(136,204,68,0.5); font-size:16px; }
  .btn.med-btn { background:rgba(255,155,179,0.25); border-color:rgba(255,155,179,0.5); font-size:16px; }
  .btn.admin-btn { background:rgba(255,68,170,0.25); border-color:rgba(255,68,170,0.6); font-size:16px; }
  .btn.skills-btn { background:rgba(100,200,255,0.25); border-color:rgba(100,200,255,0.6); font-size:16px; }
  #up{grid-column:2;grid-row:1} #left{grid-column:1;grid-row:2} #down{grid-column:2;grid-row:3} #right{grid-column:3;grid-row:2} #action{grid-column:2;grid-row:2;font-size:15px}
  #shop-open{grid-column:4;grid-row:1} #inv-open{grid-column:4;grid-row:2} #med-use{grid-column:4;grid-row:3}
  #admin-open{grid-column:1;grid-row:1} #skills-open{grid-column:1;grid-row:3}
  #hint { font-size:9px; color:#888; text-align:center; margin-top:-8px; }
  #hack { position:absolute; top:50%; left:50%; transform:translate(-50%,-50%); width:92%; max-width:420px; background:rgba(0,0,0,0.96); border:3px solid #ffd700; border-radius:12px; padding:14px; z-index:30; display:none; flex-direction:column; gap:8px; text-align:center; max-height:90%; overflow-y:auto; }
  #hack h3 { margin:0; color:#ffd700; font-size:16px; }
  #hack .hint { margin:0; font-size:11px; color:#ccc; }
  #hack-area { position:relative; width:100%; height:160px; background:rgba(255,255,255,0.05); border:2px solid rgba(255,215,0,0.3); border-radius:8px; overflow:hidden; }
  #hack-result { font-size:14px; font-weight:bold; min-height:18px; }
  #hack-timer { font-size:18px; font-weight:bold; color:#ffd700; }
  .hack-dot { position:absolute; width:38px; height:38px; border-radius:50%; background:rgba(255,215,0,0.3); border:2px solid #ffd700; display:flex; align-items:center; justify-content:center; font-size:16px; cursor:pointer; }
  .pick-track { position:relative; width:90%; height:30px; margin:8px auto; background:rgba(255,255,255,0.1); border-radius:15px; overflow:hidden; }
  .pick-zone { position:absolute; top:0; height:100%; background:rgba(76,175,80,0.5); border-left:2px solid #8fff3f; border-right:2px solid #8fff3f; }
  .pick-cursor { position:absolute; top:-4px; width:4px; height:38px; background:#ffd700; box-shadow:0 0 8px #ffd700; }
  .pick-btn { padding:10px 20px; font-size:14px; font-weight:bold; background:rgba(255,215,0,0.3); border:2px solid #ffd700; color:#fff; border-radius:8px; cursor:pointer; font-family:inherit; margin-top:8px; }
  .code-display { font-size:26px; font-weight:bold; color:#ffd700; letter-spacing:8px; margin:8px 0; text-shadow:0 0 10px #ffd700; }
  .code-pad { display:grid; grid-template-columns:repeat(3,1fr); gap:6px; max-width:220px; margin:0 auto; }
  .code-btn { padding:12px; font-size:18px; font-weight:bold; background:rgba(255,255,255,0.15); border:2px solid rgba(255,255,255,0.3); color:#fff; border-radius:8px; cursor:pointer; font-family:inherit; }
  .code-btn:active { background:rgba(255,255,255,0.35); }
  .code-hint { font-size:11px; color:#ffd700; margin:4px 0; font-family:monospace; letter-spacing:3px; }
  .wire-row { display:flex; justify-content:center; gap:8px; margin:10px 0; }
  .wire { width:48px; height:90px; border-radius:8px; cursor:pointer; border:3px solid #fff; position:relative; transition:transform 0.1s; }
  .wire:active { transform:scale(0.92); }
  .simon-grid { display:grid; grid-template-columns:repeat(2,1fr); gap:8px; max-width:260px; margin:0 auto; }
  .simon-btn { height:70px; border-radius:12px; cursor:pointer; border:3px solid #333; opacity:0.6; transition:opacity 0.1s,transform 0.1s; }
  .simon-btn.active { opacity:1; transform:scale(1.05); }
  .simon-btn.r{background:#e53935} .simon-btn.g{background:#43a047} .simon-btn.b{background:#1e88e5} .simon-btn.y{background:#fdd835}
  .simon-status { font-size:13px; color:#ffd700; margin:6px 0; }
  #admin { background:rgba(20,10,30,0.98); }
  #admin .overlay-header h2 { color:#ff44aa; }
  .admin-section { background:rgba(255,68,170,0.08); border:2px solid rgba(255,68,170,0.3); border-radius:8px; padding:8px; margin-bottom:8px; }
  .admin-section h3 { margin:0 0 6px 0; font-size:13px; color:#ff44aa; }
  .admin-grid { display:grid; grid-template-columns:repeat(2,1fr); gap:5px; }
  .admin-btn { padding:6px; font-size:11px; font-weight:bold; background:rgba(255,68,170,0.15); border:2px solid rgba(255,68,170,0.4); border-radius:6px; color:#fff; cursor:pointer; font-family:inherit; text-align:center; }
  .admin-btn:active { background:rgba(255,68,170,0.4); }
  .admin-input { width:100%; padding:6px; font-size:13px; background:rgba(255,255,255,0.1); border:2px solid rgba(255,68,170,0.4); border-radius:6px; color:#fff; font-family:inherit; margin-bottom:5px; }
  #skills { background:rgba(0,15,25,0.98); }
  #skills .overlay-header h2 { color:#66ccff; }
  .skill-category { font-size:13px; font-weight:bold; color:#66ccff; margin:10px 0 6px; padding-left:4px; border-left:3px solid #66ccff; }
  .skill-item { display:flex; align-items:center; gap:8px; background:rgba(100,200,255,0.08); border:2px solid rgba(100,200,255,0.2); border-radius:8px; padding:8px; margin-bottom:6px; }
  .skill-item.maxed { border-color:#ffd700; background:rgba(255,215,0,0.1); }
  .skill-item.locked { opacity:0.5; }
  .skill-icon { font-size:24px; width:36px; text-align:center; flex-shrink:0; }
  .skill-info { flex:1; text-align:left; min-width:0; }
  .skill-name { font-weight:bold; font-size:12px; margin-bottom:2px; color:#66ccff; }
  .skill-desc { font-size:10px; color:#aaa; margin-bottom:2px; }
  .skill-level { font-size:11px; color:#ffd700; font-weight:bold; }
  .skill-btn { padding:6px 12px; font-size:11px; font-weight:bold; background:rgba(100,200,255,0.3); border:2px solid #66ccff; color:#fff; border-radius:6px; cursor:pointer; font-family:inherit; flex-shrink:0; }
  .skill-btn:disabled { opacity:0.4; cursor:not-allowed; }
  .mastery-display { text-align:center; padding:8px; background:rgba(255,68,170,0.15); border:2px solid #ff44aa; border-radius:8px; margin-bottom:10px; font-size:14px; font-weight:bold; color:#ff44aa; }
</style>
</head>
<body>
<div id="game-wrap">
  <div id="ui">
    <span class="stat">💰 <span id="money">0</span></span>
    <span class="gas">😷 <span id="gasmasks">0</span></span>
    <span class="med">🩹 <span id="medkits">0</span></span>
    <span class="ipp">💊 <span id="ipp">0</span></span>
    <span class="tar">💉 <span id="taren">0</span></span>
    <span class="hp">❤️ <span id="hp">100</span></span>
    <span class="rad">☢️ <span id="rad">0</span></span>
    <span class="tool">🔧 <span id="tool">—</span></span>
    <span class="city">🏙️ <span id="city">Малый</span></span>
    <span class="mastery">⭐ <span id="mastery">0</span></span>
    <span class="alert" id="alert" style="display:none">🚨 ТРЕВОГА</span>
  </div>
  <div id="canvas-wrap">
    <canvas id="game" width="640" height="480"></canvas>
    <div id="message"><div id="message-text"></div><button id="restart-btn">🔄 Заново</button></div>
    <div id="hack"><h3 id="hack-title">🔓 ВЗЛОМ</h3><p class="hint" id="hack-hint">Тапай по точкам!</p><div id="hack-area"></div><div id="hack-extra"></div><div id="hack-progress" style="height:16px;background:rgba(255,255,255,0.1);border-radius:8px;overflow:hidden"><div id="hack-progress-fill" style="height:100%;width:0%;background:linear-gradient(90deg,#4CAF50,#8fff3f);transition:width 0.15s"></div></div><div id="hack-timer">⏱ 10</div><div id="hack-result"></div></div>
    <div id="shop" class="overlay"><div class="overlay-header"><h2 style="color:#ffd700">🛒 Магазин</h2></div><div class="overlay-tabs"><div class="tab active" data-shop-tab="tools">🔧 Инстр.</div><div class="tab" data-shop-tab="sell">💰 Продажа</div><div class="tab" data-shop-tab="travel">🏙️ Города</div></div><div class="overlay-body" id="shop-body"></div><button id="shop-exit">✖ ВЫЙТИ</button></div>
    <div id="inventory" class="overlay"><div class="overlay-header"><h2 style="color:#88cc44">😷 Инвентарь</h2></div><div class="overlay-body" id="inv-body"></div><button id="inv-exit">✖ ВЫЙТИ</button></div>
    <div id="skills" class="overlay"><div class="overlay-header"><h2>🧬 ПРОКАЧКА</h2></div><div class="overlay-body" id="skills-body"></div><button id="skills-exit">✖ ЗАКРЫТЬ</button></div>
    <div id="admin" class="overlay"><div class="overlay-header"><h2>👑 АДМИН</h2></div><div class="overlay-body"><div class="admin-section"><h3>💰 Ресурсы</h3><input class="admin-input" id="admin-money-input" type="number" value="10000"><div class="admin-grid"><button class="admin-btn" onclick="adminGiveMoney()">Дать деньги</button><button class="admin-btn" onclick="adminGiveAllRes()">Всё по 100</button><button class="admin-btn" onclick="adminGiveTools()">Все инстр.</button><button class="admin-btn" onclick="adminFullHeal()">Лечение</button></div></div><div class="admin-section"><h3>⭐ Мастерство</h3><input class="admin-input" id="admin-mastery-input" type="number" value="1000"><div class="admin-grid"><button class="admin-btn" onclick="adminGiveMastery()">Дать</button><button class="admin-btn" onclick="adminResetMastery()">Сброс</button></div></div><div class="admin-section"><h3>😷 Противогазы</h3><div id="admin-masks-list" class="admin-grid"></div></div><div class="admin-section"><h3>🥋 Костюмы</h3><div id="admin-suits-list" class="admin-grid"></div></div><div class="admin-section"><h3>🏙️ Города</h3><div id="admin-cities-list" class="admin-grid"></div></div></div><button id="admin-exit">✖ ВЫЙТИ</button></div>
  </div>
  <div id="controls">
    <div class="btn admin-btn" id="admin-open">👑</div><div class="btn" id="up">▲</div><div class="btn empty"></div><div class="btn shop-btn" id="shop-open">🛒</div>
    <div class="btn" id="left">◀</div><div class="btn action" id="action">⚡</div><div class="btn" id="right">▶</div><div class="btn inv-btn" id="inv-open">😷</div>
    <div class="btn skills-btn" id="skills-open">🧬</div><div class="btn" id="down">▼</div><div class="btn empty"></div><div class="btn med-btn" id="med-use">🩹</div>
  </div>
  <div id="hint">Свайп • удерживай ▲▼◀▶ • ⚡ войти • 🛒 магазин • 😷 инв • 🧬 прокачка • 👑 админ</div>
</div><script>
const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
const TILE = 32;
const VIEW_COLS = canvas.width / TILE;
const VIEW_ROWS = canvas.height / TILE;

// 6 ГОРОДОВ
const CITIES = [
  { name: 'Малый',       cols: 40, rows: 30, maxShelterLevel: 3, radCount: 20, rubbleCount: 40,  color: '#66ffcc', requiredMastery: 0,    masteryPerShelter: 5,  lootBonus: 0 },
  { name: 'Средний',     cols: 60, rows: 45, maxShelterLevel: 6, radCount: 40, rubbleCount: 80,  color: '#66ccff', requiredMastery: 200,  masteryPerShelter: 10, lootBonus: 1 },
  { name: 'Большой',     cols: 80, rows: 60, maxShelterLevel: 8, radCount: 60, rubbleCount: 120, color: '#cc66ff', requiredMastery: 800,  masteryPerShelter: 20, lootBonus: 2 },
  { name: 'Мегаполис',   cols: 100,rows: 75, maxShelterLevel: 10,radCount: 80, rubbleCount: 160, color: '#ff66aa', requiredMastery: 2000, masteryPerShelter: 35, lootBonus: 3 },
  { name: 'Столица',     cols: 120,rows: 90, maxShelterLevel: 12,radCount: 100,rubbleCount: 200, color: '#ff9933', requiredMastery: 5000, masteryPerShelter: 55, lootBonus: 4 },
  { name: 'Легендарный', cols: 140,rows: 105,maxShelterLevel: 15,radCount: 120,rubbleCount: 240, color: '#ff2222', requiredMastery: 12000,masteryPerShelter: 90, lootBonus: 5 }
];

let currentCityIndex = 0;
let MAP_COLS = CITIES[0].cols;
let MAP_ROWS = CITIES[0].rows;

// ТАЙЛЫ
const GROUND = 0, BUILDING = 1, DOOR = 2, SHELTER_ENTRANCE = 3, RUBBLE = 4, RAD_ZONE = 5;
const WALL_INDOOR = 6, FLOOR_INDOOR = 7, GASMASK_ITEM = 8, SUPPLY = 9, EXIT = 10;
const MEDKIT_ITEM = 11, BOX_ITEM = 12, SHELTER_ENTRANCE_HIGH = 13, SUIT_ITEM = 14, IPP_BOX = 15;
const L0_ENTRANCE = 16, L0_WALL = 17, L0_FLOOR = 18, L0_GUARD = 19, L0_SENSOR = 20, L0_EXIT = 21;
const L0_TERMINAL = 22, L0_GASMASK_ITEM = 23;
const HERMODVER = 24, L0_HERMODVER = 25, L0_SUIT_ITEM = 26;

// 30 ПРОТИВОГАЗОВ
const MASKS = {
  cloth:{id:'cloth',name:'Тканевая повязка',rarity:'common',protection:1,value:5,color:'#b0a89a',filter:false,strap:'#7a7068'},
  paper:{id:'paper',name:'Бумажный респиратор',rarity:'common',protection:1,value:8,color:'#d4d0c8',filter:false,strap:'#999'},
  gauze:{id:'gauze',name:'Марлевая маска',rarity:'common',protection:1,value:6,color:'#e8e0d0',filter:false,strap:'#aaa'},
  gp5:{id:'gp5',name:'ГП-5',rarity:'uncommon',protection:2,value:25,color:'#4CAF50',filter:true,strap:'#2a5a2a'},
  pmk:{id:'pmk',name:'ПМК-2',rarity:'uncommon',protection:2,value:35,color:'#66BB6A',filter:true,strap:'#2a5a2a'},
  rpg:{id:'rpg',name:'РПГ-67',rarity:'uncommon',protection:2,value:30,color:'#81C784',filter:true,strap:'#2a5a2a'},
  gp7:{id:'gp7',name:'ГП-7',rarity:'rare',protection:3,value:70,color:'#2196F3',filter:true,strap:'#0d3a66'},
  mgp:{id:'mgp',name:'МГП',rarity:'rare',protection:3,value:90,color:'#42A5F5',filter:true,strap:'#0d3a66'},
  pbf:{id:'pbf',name:'ПБФ-1',rarity:'rare',protection:3,value:80,color:'#64B5F6',filter:true,strap:'#0d3a66'},
  pmk3:{id:'pmk3',name:'ПМК-3',rarity:'epic',protection:4,value:180,color:'#9C27B0',filter:true,strap:'#4a0f5a'},
  fr200:{id:'fr200',name:'FR-200',rarity:'epic',protection:4,value:220,color:'#AB47BC',filter:true,strap:'#4a0f5a'},
  s10_proto:{id:'s10_proto',name:'S10 Прототип',rarity:'epic',protection:4,value:200,color:'#BA68C8',filter:true,strap:'#4a0f5a'},
  m50:{id:'m50',name:'M50 Tactical',rarity:'legendary',protection:5,value:500,color:'#FF9800',filter:true,strap:'#8a4a00'},
  cm6m:{id:'cm6m',name:'CM-6M',rarity:'legendary',protection:5,value:550,color:'#FFA726',filter:true,strap:'#8a4a00'},
  fm12:{id:'fm12',name:'FM12 Avon',rarity:'legendary',protection:5,value:520,color:'#FFB74D',filter:true,strap:'#8a4a00'},
  promask:{id:'promask',name:'ПРОМАСК',rarity:'mythic',protection:6,value:1200,color:'#E91E63',filter:true,strap:'#6a0040'},
  s10:{id:'s10',name:'S10 Avon',rarity:'mythic',protection:6,value:1500,color:'#F06292',filter:true,strap:'#6a0040'},
  ctf12:{id:'ctf12',name:'CTF-12',rarity:'mythic',protection:6,value:1400,color:'#EC407A',filter:true,strap:'#6a0040'},
  pbf_hamster:{id:'pbf_hamster',name:'ПБФ «Хомяк»',rarity:'godlike',protection:8,value:3500,color:'#FFD700',filter:true,strap:'#8a6a00'},
  kremniy2bl:{id:'kremniy2bl',name:'Кремний-2БЛ',rarity:'godlike',protection:9,value:5000,color:'#00E5FF',filter:true,strap:'#005a66'},
  gorgon:{id:'gorgon',name:'Горгона-Э',rarity:'exotic',protection:7,value:2800,color:'#ff00aa',filter:true,strap:'#7a0050'},
  spectre:{id:'spectre',name:'Спектр-7',rarity:'exotic',protection:7,value:3000,color:'#aa00ff',filter:true,strap:'#5a0080'},
  legionnaire:{id:'legionnaire',name:'Легионер',rarity:'ancient',protection:7,value:4000,color:'#8b6914',filter:true,strap:'#4a3a0a'},
  spartan:{id:'spartan',name:'Спартанский',rarity:'ancient',protection:7,value:4200,color:'#a07a1a',filter:true,strap:'#4a3a0a'},
  aegis:{id:'aegis',name:'Эгида',rarity:'divine',protection:10,value:8000,color:'#ffffff',filter:true,strap:'#aaaaaa'},
  quantum:{id:'quantum',name:'Квантум-М',rarity:'cosmic',protection:12,value:15000,color:'#ff00ff',filter:true,strap:'#7a007a'},
  prvu:{id:'prvu',name:'ПРВ-У',rarity:'mythic',protection:7,value:2000,color:'#7c4dff',filter:true,strap:'#3a1a7a',l0only:true},
  pmg_ner:{id:'pmg_ner',name:'ПМГ «Нерехта»',rarity:'legendary',protection:6,value:1800,color:'#00bcd4',filter:true,strap:'#006a7a',l0only:true},
  titan:{id:'titan',name:'Титан-Х',rarity:'exotic',protection:7,value:3200,color:'#dd00ff',filter:true,strap:'#5a0050'},
  atlantis:{id:'atlantis',name:'Атлант',rarity:'ancient',protection:8,value:5500,color:'#c09a2a',filter:true,strap:'#5a4a0a'},
  celestia:{id:'celestia',name:'Целестия',rarity:'divine',protection:11,value:10000,color:'#f0f0ff',filter:true,strap:'#aaaaaa'},
  void_mask:{id:'void_mask',name:'Пустотный',rarity:'cosmic',protection:13,value:18000,color:'#bb00ff',filter:true,strap:'#5a007a'}
};

const RARITY_INFO = {
  common:{name:'Обычный',color:'#9e9e9e',weight:40},
  uncommon:{name:'Необычный',color:'#4CAF50',weight:28},
  rare:{name:'Редкий',color:'#2196F3',weight:18},
  epic:{name:'Эпический',color:'#9C27B0',weight:9},
  legendary:{name:'Легендарный',color:'#FF9800',weight:4},
  mythic:{name:'Мифический',color:'#E91E63',weight:1.5},
  exotic:{name:'Экзотический',color:'#ff00aa',weight:0.7},
  ancient:{name:'Древний',color:'#8b6914',weight:0.4},
  godlike:{name:'★ Божественный',color:'#FFD700',weight:0.1},
  divine:{name:'✦ Божественный+',color:'#ffffff',weight:0.05},
  cosmic:{name:'✶ Космический',color:'#ff00ff',weight:0.02}
};
const RARITY_ORDER = ['cosmic','divine','godlike','ancient','exotic','mythic','legendary','epic','rare','uncommon','common'];

const MASKS_BY_RARITY = {}, SUITS_BY_RARITY = {};
Object.values(MASKS).forEach(m => {
  if (m.l0only) return;
  if (!MASKS_BY_RARITY[m.rarity]) MASKS_BY_RARITY[m.rarity] = [];
  MASKS_BY_RARITY[m.rarity].push(m);
});

const SUITS = {
  cloth_suit:{id:'cloth_suit',name:'Тканевый халат',rarity:'common',protection:1,value:30,color:'#b0a89a'},
  rain_suit:{id:'rain_suit',name:'Дождевик ОЗК',rarity:'common',protection:1,value:45,color:'#a0a880'},
  l1_suit:{id:'l1_suit',name:'Л-1',rarity:'uncommon',protection:2,value:120,color:'#4CAF50'},
  ozk_suit:{id:'ozk_suit',name:'ОЗК',rarity:'uncommon',protection:2,value:150,color:'#66BB6A'},
  fr_suit:{id:'fr_suit',name:'FR Protective',rarity:'rare',protection:3,value:350,color:'#2196F3'},
  tychem_suit:{id:'tychem_suit',name:'Tychem F',rarity:'rare',protection:3,value:400,color:'#42A5F5'},
  level_a:{id:'level_a',name:'Level A Hazmat',rarity:'epic',protection:4,value:900,color:'#9C27B0'},
  fursuit:{id:'fursuit',name:'Химкостюм Фурсьют',rarity:'epic',protection:4,value:1100,color:'#AB47BC'},
  mop_suit:{id:'mop_suit',name:'МОП-С',rarity:'legendary',protection:5,value:2400,color:'#FF9800'},
  isotherm:{id:'isotherm',name:'Изотерм-С',rarity:'legendary',protection:5,value:2800,color:'#FFA726'},
  space_suit:{id:'space_suit',name:'Космический скафандр',rarity:'mythic',protection:6,value:6000,color:'#E91E63'},
  nano_suit:{id:'nano_suit',name:'Нано-костюм',rarity:'godlike',protection:8,value:15000,color:'#FFD700'},
  hzi_suit:{id:'hzi_suit',name:'Костюм ХЗИ',rarity:'godlike',protection:10,value:12000,color:'#66ff99',l0only:true}
};
Object.values(SUITS).forEach(s => {
  if (s.l0only) return;
  if (!SUITS_BY_RARITY[s.rarity]) SUITS_BY_RARITY[s.rarity] = [];
  SUITS_BY_RARITY[s.rarity].push(s);
});

const SHELTER_LEVELS = {
  1:{color:'#4CAF50',rooms:3,loot:2,mastery:10}, 2:{color:'#2196F3',rooms:4,loot:3,mastery:20},
  3:{color:'#9C27B0',rooms:5,loot:3,mastery:35}, 4:{color:'#FF9800',rooms:6,loot:4,mastery:55},
  5:{color:'#F44336',rooms:6,loot:4,mastery:80}, 6:{color:'#E91E63',rooms:7,loot:5,mastery:120},
  7:{color:'#FFD700',rooms:7,loot:5,mastery:180}, 8:{color:'#00E5FF',rooms:8,loot:6,mastery:250},
  9:{color:'#ff00aa',rooms:9,loot:7,mastery:350}, 10:{color:'#8b6914',rooms:10,loot:8,mastery:500},
  11:{color:'#ffffff',rooms:10,loot:9,mastery:700}, 12:{color:'#ff00ff',rooms:12,loot:10,mastery:1000},
  13:{color:'#ff2222',rooms:12,loot:11,mastery:1500}, 14:{color:'#ff6600',rooms:13,loot:12,mastery:2000},
  15:{color:'#ffcc00',rooms:14,loot:13,mastery:3000}
};

const TOOLS = [
  {id:1,name:'Отмычка',icon:'🔧',price:0,level:1,desc:'Ур.1'},
  {id:2,name:'Лом',icon:'⛏️',price:80,level:2,desc:'До ур.2'},
  {id:3,name:'Резак',icon:'🔪',price:250,level:3,desc:'До ур.3'},
  {id:4,name:'Взрывчатка',icon:'💣',price:700,level:4,desc:'До ур.4'},
  {id:5,name:'Плазменный резак',icon:'⚡',price:1800,level:5,desc:'До ур.5'},
  {id:6,name:'Термическая пила',icon:'🔥',price:4000,level:6,desc:'До ур.6'},
  {id:7,name:'Сонар-взломщик',icon:'🔊',price:8000,level:7,desc:'До ур.7'},
  {id:8,name:'Ключ-универсал',icon:'🗝️',price:15000,level:8,desc:'До ур.8'},
  {id:9,name:'Нано-взломщик',icon:'🌐',price:30000,level:10,desc:'До ур.10'},
  {id:10,name:'Квант-ключ',icon:'✦',price:60000,level:12,desc:'До ур.12'},
  {id:11,name:'Абсолют',icon:'✶',price:150000,level:15,desc:'До ур.15'}
];

// ПРОКАЧКА
const SKILLS = {
  hack_speed:{name:'Быстрый взлом',icon:'⚡',cat:'Взлом',maxLevel:5,cost:[50,100,200,400,800],desc:'+10% скорость взлома',effect:(lvl)=>({hackSpeed:1+lvl*0.1})},
  hack_easy:{name:'Простота',icon:'🔓',cat:'Взлом',maxLevel:3,cost:[100,300,800],desc:'-5 сложность взлома',effect:(lvl)=>({hackDifficulty:-lvl*5})},
  hack_bonus:{name:'Бонус мастерства',icon:'⭐',cat:'Взлом',maxLevel:5,cost:[80,200,500,1000,2500],desc:'+10% мастерства',effect:(lvl)=>({masteryBonus:1+lvl*0.1})},
  rad_resist:{name:'Радиостойкость',icon:'☢️',cat:'Защита',maxLevel:5,cost:[60,150,350,700,1500],desc:'-15% радиации',effect:(lvl)=>({radReduction:1-lvl*0.15})},
  hp_boost:{name:'Здоровяк',icon:'❤️',cat:'Защита',maxLevel:5,cost:[80,200,500,1000,2500],desc:'+20 макс HP',effect:(lvl)=>({maxHp:100+lvl*20})},
  hp_regen:{name:'Регенерация',icon:'💚',cat:'Защита',maxLevel:3,cost:[150,400,1000],desc:'+1 HP за 5 шагов',effect:(lvl)=>({hpRegen:lvl})},
  loot_luck:{name:'Удача',icon:'🍀',cat:'Поиск',maxLevel:5,cost:[100,250,600,1200,3000],desc:'+15% шанс редкого лута',effect:(lvl)=>({luckBonus:lvl*0.15})},
  extra_loot:{name:'Мародёр',icon:'📦',cat:'Поиск',maxLevel:3,cost:[120,300,750],desc:'+1 предмет в убежище',effect:(lvl)=>({extraLoot:lvl})},
  box_master:{name:'Мастер коробок',icon:'🎁',cat:'Поиск',maxLevel:3,cost:[200,500,1200],desc:'+1 противогаз из коробки',effect:(lvl)=>({boxBonus:lvl})},
  money_mult:{name:'Торговец',icon:'💰',cat:'Экономика',maxLevel:5,cost:[100,250,600,1200,3000],desc:'+10% денег за продажу',effect:(lvl)=>({sellBonus:1+lvl*0.1})},
  city_discount:{name:'Дипломат',icon:'🏙️',cat:'Экономика',maxLevel:3,cost:[500,1500,4000],desc:'-20% требуемое мастерство',effect:(lvl)=>({cityReqReduction:1-lvl*0.2})},
  tool_discount:{name:'Мастер',icon:'🔧',cat:'Экономика',maxLevel:3,cost:[200,600,1500],desc:'-10% цена инструментов',effect:(lvl)=>({toolDiscount:1-lvl*0.1})}
};

// СОСТОЯНИЕ
let scene='city', currentShelter=null;
let cityMap=[], shelterMap=[], l0Map=[];
let l0State=null;
let camera={x:0,y:0};
let player={x:0,y:0,px:0,py:0,moving:false,targetX:0,targetY:0,speed:4,dir:'down'};
let money=0,hp=100,radiation=0,gameOver=false;
let particles=[],floatingTexts=[],messageTimeout=null;
let ownedTools=[1],equippedTool=1;
let maskInventory=[],equippedMaskIndex=-1;
let suitInventory=[],equippedSuitIndex=-1;
let medkits=0,ippCount=0,tarenCount=0;
let returnPoint=null,isDoll=false;
let pendingShelterLevel=null;
let mastery=0,stepCount=0;
let skillLevels={};
Object.keys(SKILLS).forEach(k=>skillLevels[k]=0);

function getSkillEffects(){
  let e={hackSpeed:1,hackDifficulty:0,masteryBonus:1,radReduction:1,maxHp:100,hpRegen:0,luckBonus:0,extraLoot:0,boxBonus:0,sellBonus:1,cityReqReduction:1,toolDiscount:1};
  for(const[key,lvl]of Object.entries(skillLevels)){
    if(lvl>0&&SKILLS[key]){
      const eff=SKILLS[key].effect(lvl);
      for(const[k,v]of Object.entries(eff)){
        if(k==='maxHp')e.maxHp=Math.max(e.maxHp,v);
        else if(k==='hpRegen')e.hpRegen=Math.max(e.hpRegen,v);
        else if(k==='radReduction')e.radReduction=Math.min(e.radReduction,v);
        else if(k==='cityReqReduction')e.cityReqReduction=Math.min(e.cityReqReduction,v);
        else if(k==='toolDiscount')e.toolDiscount=Math.min(e.toolDiscount,v);
        else if(k==='hackSpeed'||k==='masteryBonus'||k==='sellBonus')e[k]=Math.max(e[k],v);
        else e[k]=(e[k]||0)+v;
      }
    }
  }
  return e;
}

function addMastery(amount){
  const eff=getSkillEffects();
  const finalAmount=Math.floor(amount*eff.masteryBonus);
  const before=mastery;
  mastery+=finalAmount;
  const ranks=[{at:0,name:'Новичок'},{at:200,name:'Искатель'},{at:500,name:'Опытный'},{at:800,name:'Ветеран'},{at:1500,name:'Мастер'},{at:3000,name:'Легенда'},{at:6000,name:'Полубог'},{at:12000,name:'Бог взлома'},{at:25000,name:'Бессмертный'}];
  for(let i=1;i<ranks.length;i++){
    if(before<ranks[i].at&&mastery>=ranks[i].at)showMessage(`⭐ НОВЫЙ РАНГ!<br>${ranks[i].name}`,3000);
  }
  updateUI();
}

function getMasteryRank(){
  const ranks=[{at:0,name:'Новичок'},{at:200,name:'Искатель'},{at:500,name:'Опытный'},{at:800,name:'Ветеран'},{at:1500,name:'Мастер'},{at:3000,name:'Легенда'},{at:6000,name:'Полубог'},{at:12000,name:'Бог взлома'},{at:25000,name:'Бессмертный'}];
  let rank=ranks[0],next=null;
  for(let i=0;i<ranks.length;i++){
    if(mastery>=ranks[i].at)rank=ranks[i];
    else{next=ranks[i];break;}
  }
  return{current:rank,next};
}

function rollRarityFromList(rarityList,levelBonus=0,allowGodlike=false,luckBonus=0){
  const entries=Object.entries(RARITY_INFO);
  let totalWeight=0;
  const weights=entries.map(([key,r],i)=>{
    let w=r.weight;
    if((key==='godlike'||key==='divine'||key==='cosmic')&&!allowGodlike)w=0;
    if(!rarityList[key])w=0;
    if(i>=2)w+=levelBonus*(i-1)*1.5;
    if(RARITY_ORDER.indexOf(key)<=5)w*=(1+luckBonus);
    totalWeight+=w;
    return w;
  });
  if(totalWeight===0)return'common';
  let roll=Math.random()*totalWeight;
  for(let i=0;i<entries.length;i++){
    roll-=weights[i];
    if(roll<=0)return entries[i][0];
  }
  return'common';
}

function rollMask(levelBonus=0,allowGodlike=false){
  const eff=getSkillEffects();
  const r=rollRarityFromList(MASKS_BY_RARITY,levelBonus,allowGodlike,eff.luckBonus);
  const pool=MASKS_BY_RARITY[r]||MASKS_BY_RARITY.common;
  return pool[Math.floor(Math.random()*pool.length)].id;
}
function rollSuit(levelBonus=0,allowGodlike=false){
  const eff=getSkillEffects();
  const r=rollRarityFromList(SUITS_BY_RARITY,levelBonus,allowGodlike,eff.luckBonus);
  const pool=SUITS_BY_RARITY[r]||SUITS_BY_RARITY.common;
  return pool[Math.floor(Math.random()*pool.length)].id;
}
function createMaskInstance(maskId){return{maskId,rotten:Math.random()<0.3};}
function createSuitInstance(suitId){return{suitId,rotten:Math.random()<0.3};}
function getMaskStats(inst){
  const base=MASKS[inst.maskId];
  if(!inst.rotten)return{...base,effectiveProtection:base.protection,effectiveValue:base.value};
  return{...base,effectiveProtection:Math.max(1,Math.floor(base.protection*0.5)),effectiveValue:Math.floor(base.value*0.4)};
}
function getSuitStats(inst){
  const base=SUITS[inst.suitId];
  if(!inst.rotten)return{...base,effectiveProtection:base.protection,effectiveValue:base.value};
  return{...base,effectiveProtection:Math.max(1,Math.floor(base.protection*0.5)),effectiveValue:Math.floor(base.value*0.4)};
}
function getEquippedMask(){
  if(equippedMaskIndex>=0&&equippedMaskIndex<maskInventory.length){
    const inst=maskInventory[equippedMaskIndex];
    const s=getMaskStats(inst);
    return{...s,rotten:inst.rotten};
  }
  return null;
}
function getEquippedSuit(){
  if(equippedSuitIndex>=0&&equippedSuitIndex<suitInventory.length){
    const inst=suitInventory[equippedSuitIndex];
    const s=getSuitStats(inst);
    return{...s,rotten:inst.rotten};
  }
  return null;
}
function getTotalProtection(){
  const m=getEquippedMask(),s=getEquippedSuit();
  return(m?m.effectiveProtection:0)+(s?s.effectiveProtection:0);
}
function checkDollStatus(){
  const wasDoll=isDoll;
  isDoll=maskInventory.length>=100;
  if(!wasDoll&&isDoll)showMessage('🧸 СТАТУС «КУКЛА»!<br>100 противогазов!',3500);
}
</script>// === ГЕНЕРАЦИЯ ГОРОДА ===
function generateCity(){
  const cfg=CITIES[currentCityIndex];
  MAP_COLS=cfg.cols;MAP_ROWS=cfg.rows;
  cityMap=[];
  for(let y=0;y<MAP_ROWS;y++){
    const row=[];
    for(let x=0;x<MAP_COLS;x++){
      if(y===0||y===MAP_ROWS-1||x===0||x===MAP_COLS-1)row.push(BUILDING);
      else row.push(GROUND);
    }
    cityMap.push(row);
  }
  const buildingSize=3,gap=2;
  cityMap._shelterLevels={};cityMap._isL0={};
  const buildingPositions=[];
  for(let by=2;by<MAP_ROWS-buildingSize-1;by+=buildingSize+gap)
    for(let bx=2;bx<MAP_COLS-buildingSize-1;bx+=buildingSize+gap)
      buildingPositions.push({bx,by});
  const maxLvl=cfg.maxShelterLevel;
  const levelQueue=[];
  for(let i=1;i<=maxLvl;i++)levelQueue.push(i);
  for(let i=levelQueue.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[levelQueue[i],levelQueue[j]]=[levelQueue[j],levelQueue[i]];}
  let levelIndex=0,l0Placed=false;
  for(const pos of buildingPositions){
    const{bx,by}=pos;
    for(let dy=0;dy<buildingSize;dy++)
      for(let dx=0;dx<buildingSize;dx++)
        cityMap[by+dy][bx+dx]=BUILDING;
    const side=Math.floor(Math.random()*4);
    let doorX,doorY;
    if(side===0){doorX=bx+1;doorY=by;}
    else if(side===1){doorX=bx+1;doorY=by+buildingSize-1;}
    else if(side===2){doorX=bx;doorY=by+1;}
    else{doorX=bx+buildingSize-1;doorY=by+1;}
    cityMap[doorY][doorX]=DOOR;
    for(let dy=1;dy<buildingSize-1;dy++)
      for(let dx=1;dx<buildingSize-1;dx++)
        cityMap[by+dy][bx+dx]=GROUND;
    if(!l0Placed&&currentCityIndex>=2&&by>MAP_ROWS*0.6){
      const sx=bx+1,sy=by+1;
      cityMap[sy][sx]=L0_ENTRANCE;
      cityMap._isL0[`${sy},${sx}`]=true;
      l0Placed=true;
      continue;
    }
    let lvl;
    if(levelIndex<levelQueue.length){lvl=levelQueue[levelIndex];levelIndex++;}
    else lvl=1+Math.floor(Math.random()*maxLvl);
    const sx=bx+1,sy=by+1;
    cityMap[sy][sx]=(lvl>=5)?SHELTER_ENTRANCE_HIGH:SHELTER_ENTRANCE;
    cityMap._shelterLevels[`${sy},${sx}`]=lvl;
  }
  for(let i=0;i<cfg.radCount;i++){
    const rx=1+Math.floor(Math.random()*(MAP_COLS-2));
    const ry=1+Math.floor(Math.random()*(MAP_ROWS-2));
    if(cityMap[ry][rx]===GROUND)cityMap[ry][rx]=RAD_ZONE;
  }
  for(let i=0;i<cfg.rubbleCount;i++){
    const rx=1+Math.floor(Math.random()*(MAP_COLS-2));
    const ry=1+Math.floor(Math.random()*(MAP_ROWS-2));
    if(cityMap[ry][rx]===GROUND)cityMap[ry][rx]=RUBBLE;
  }
  let px=Math.floor(MAP_COLS/2),py=Math.floor(MAP_ROWS/2),safety=0;
  while(cityMap[py][px]!==GROUND&&safety<300){
    px=1+Math.floor(Math.random()*(MAP_COLS-2));
    py=1+Math.floor(Math.random()*(MAP_ROWS-2));
    safety++;
  }
  player.x=px;player.y=py;
  player.px=px*TILE;player.py=py*TILE;
  player.moving=false;
  updateCamera();
}

function generateShelter(level){
  shelterMap=[];
  for(let y=0;y<MAP_ROWS;y++){
    const row=[];
    for(let x=0;x<MAP_COLS;x++)row.push(WALL_INDOOR);
    shelterMap.push(row);
  }
  const config=SHELTER_LEVELS[level]||SHELTER_LEVELS[1];
  const rooms=[];
  let attempts=0;
  while(rooms.length<config.rooms&&attempts<500){
    attempts++;
    const rw=4+Math.floor(Math.random()*4);
    const rh=3+Math.floor(Math.random()*3);
    const rx=2+Math.floor(Math.random()*(MAP_COLS-rw-4));
    const ry=2+Math.floor(Math.random()*(MAP_ROWS-rh-4));
    let overlap=false;
    for(const r of rooms)
      if(rx<r.x+r.w+1&&rx+rw+1>r.x&&ry<r.y+r.h+1&&ry+rh+1>r.y){overlap=true;break;}
    if(overlap)continue;
    for(let y=ry;y<ry+rh;y++)
      for(let x=rx;x<rx+rw;x++)
        shelterMap[y][x]=FLOOR_INDOOR;
    rooms.push({x:rx,y:ry,w:rw,h:rh,cx:Math.floor(rx+rw/2),cy:Math.floor(ry+rh/2)});
  }
  for(let i=1;i<rooms.length;i++)
    carveCorridor(shelterMap,rooms[i-1].cx,rooms[i-1].cy,rooms[i].cx,rooms[i].cy,FLOOR_INDOOR,WALL_INDOOR);
  if(rooms.length>=3){
    for(let i=0;i<2;i++)
      carveCorridor(shelterMap,rooms[i].cx,rooms[i].cy,rooms[rooms.length-1-i].cx,rooms[rooms.length-1-i].cy,FLOOR_INDOOR,WALL_INDOOR);
  }
  const exitRoom=rooms[0];
  const exitX=exitRoom.cx,exitY=exitRoom.y+exitRoom.h-1;
  shelterMap[exitY][exitX]=EXIT;
  const freeCells=[];
  for(const room of rooms)
    for(let y=room.y;y<room.y+room.h;y++)
      for(let x=room.x;x<room.x+room.w;x++)
        if(shelterMap[y][x]===FLOOR_INDOOR)freeCells.push({x,y});
  for(let i=freeCells.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[freeCells[i],freeCells[j]]=[freeCells[j],freeCells[i]];}
  const numDoors=1+Math.floor(Math.random()*2);
  let doorIdx=0,doorsPlaced=0;
  while(doorsPlaced<numDoors&&doorIdx<freeCells.length){
    const cell=freeCells[doorIdx++];
    let inRoom=false;
    for(const room of rooms)
      if(cell.x>=room.x&&cell.x<room.x+room.w&&cell.y>=room.y&&cell.y<room.y+room.h){inRoom=true;break;}
    let hasWall=false;
    for(const[dx,dy]of[[0,-1],[0,1],[-1,0],[1,0]]){
      const nx=cell.x+dx,ny=cell.y+dy;
      if(nx>=0&&nx<MAP_COLS&&ny>=0&&ny<MAP_ROWS&&shelterMap[ny][nx]===WALL_INDOOR)hasWall=true;
    }
    if(hasWall&&!inRoom){shelterMap[cell.y][cell.x]=HERMODVER;doorsPlaced++;}
  }
  const eff=getSkillEffects();
  const numMasks=config.loot+eff.extraLoot;
  const numSupplies=config.loot+1;
  const numMedkits=1+Math.floor(level/2);
  const numBoxes=1+Math.floor(level/3)+eff.extraLoot;
  const numIppBoxes=1+Math.floor(level/4);
  const numSuits=level>=4?1+Math.floor((level-4)/2):0;
  shelterMap._maskIds={};shelterMap._suitIds={};
  const newFree=freeCells.filter(c=>shelterMap[c.y][c.x]===FLOOR_INDOOR);
  let idx=0;
  const allowGodlike=level>=7;
  for(let i=0;i<numMasks&&idx<newFree.length;i++,idx++){
    shelterMap[newFree[idx].y][newFree[idx].x]=GASMASK_ITEM;
    shelterMap._maskIds[`${newFree[idx].x},${newFree[idx].y}`]=rollMask(level-1,allowGodlike);
  }
  for(let i=0;i<numSupplies&&idx<newFree.length;i++,idx++)
    shelterMap[newFree[idx].y][newFree[idx].x]=SUPPLY;
  for(let i=0;i<numMedkits&&idx<newFree.length;i++,idx++)
    shelterMap[newFree[idx].y][newFree[idx].x]=MEDKIT_ITEM;
  for(let i=0;i<numBoxes&&idx<newFree.length;i++,idx++)
    shelterMap[newFree[idx].y][newFree[idx].x]=BOX_ITEM;
  for(let i=0;i<numIppBoxes&&idx<newFree.length;i++,idx++)
    shelterMap[newFree[idx].y][newFree[idx].x]=IPP_BOX;
  for(let i=0;i<numSuits&&idx<newFree.length;i++,idx++){
    shelterMap[newFree[idx].y][newFree[idx].x]=SUIT_ITEM;
    shelterMap._suitIds[`${newFree[idx].x},${newFree[idx].y}`]=rollSuit(level-1,allowGodlike);
  }
  let spawnX=exitX,spawnY=exitY-1;
  if(shelterMap[spawnY][spawnX]!==FLOOR_INDOOR){spawnY=exitRoom.cy;spawnX=exitRoom.cx;}
  player.x=spawnX;player.y=spawnY;
  player.px=spawnX*TILE;player.py=spawnY*TILE;
  player.moving=false;
  currentShelter={level,rooms,exitX,exitY};
  updateCamera();
}

function generateL0(){
  l0Map=[];
  for(let y=0;y<MAP_ROWS;y++){
    const row=[];
    for(let x=0;x<MAP_COLS;x++)row.push(L0_WALL);
    l0Map.push(row);
  }
  const rooms=[];
  let attempts=0;
  while(rooms.length<5&&attempts<500){
    attempts++;
    const rw=5+Math.floor(Math.random()*4);
    const rh=4+Math.floor(Math.random()*3);
    const rx=3+Math.floor(Math.random()*(MAP_COLS-rw-6));
    const ry=3+Math.floor(Math.random()*(MAP_ROWS-rh-6));
    let overlap=false;
    for(const r of rooms)
      if(rx<r.x+r.w+1&&rx+rw+1>r.x&&ry<r.y+r.h+1&&ry+rh+1>r.y){overlap=true;break;}
    if(overlap)continue;
    for(let y=ry;y<ry+rh;y++)
      for(let x=rx;x<rx+rw;x++)
        l0Map[y][x]=L0_FLOOR;
    rooms.push({x:rx,y:ry,w:rw,h:rh,cx:Math.floor(rx+rw/2),cy:Math.floor(ry+rh/2)});
  }
  for(let i=1;i<rooms.length;i++)
    carveCorridor(l0Map,rooms[i-1].cx,rooms[i-1].cy,rooms[i].cx,rooms[i].cy,L0_FLOOR,L0_WALL);
  if(rooms.length>=3){
    for(let i=0;i<2;i++)
      carveCorridor(l0Map,rooms[i].cx,rooms[i].cy,rooms[rooms.length-1-i].cx,rooms[rooms.length-1-i].cy,L0_FLOOR,L0_WALL);
  }
  const exitRoom=rooms[0];
  const exitX=exitRoom.cx,exitY=exitRoom.y+exitRoom.h-1;
  l0Map[exitY][exitX]=L0_EXIT;
  l0State={guards:[],sensors:[],alerted:false,alertTimer:0,terminalHacked:false};
  const freeCells=[];
  for(const room of rooms)
    for(let y=room.y;y<room.y+room.h;y++)
      for(let x=room.x;x<room.x+room.w;x++)
        if(l0Map[y][x]===L0_FLOOR&&!(x===exitX&&y===exitY))freeCells.push({x,y});
  for(let i=freeCells.length-1;i>0;i--){const j=Math.floor(Math.random()*(i+1));[freeCells[i],freeCells[j]]=[freeCells[j],freeCells[i]];}
  const numDoors=2+Math.floor(Math.random()*2);
  let doorIdx=0,doorsPlaced=0;
  while(doorsPlaced<numDoors&&doorIdx<freeCells.length){
    const cell=freeCells[doorIdx++];
    let inRoom=false;
    for(const room of rooms)
      if(cell.x>=room.x&&cell.x<room.x+room.w&&cell.y>=room.y&&cell.y<room.y+room.h){inRoom=true;break;}
    let hasWall=false;
    for(const[dx,dy]of[[0,-1],[0,1],[-1,0],[1,0]]){
      const nx=cell.x+dx,ny=cell.y+dy;
      if(nx>=0&&nx<MAP_COLS&&ny>=0&&ny<MAP_ROWS&&l0Map[ny][nx]===L0_WALL)hasWall=true;
    }
    if(hasWall&&!inRoom){l0Map[cell.y][cell.x]=L0_HERMODVER;doorsPlaced++;}
  }
  const remainingForSensors=freeCells.filter(c=>l0Map[c.y][c.x]===L0_FLOOR);
  const numSensors=5+Math.floor(Math.random()*3);
  for(let i=0;i<numSensors&&i<remainingForSensors.length;i++){
    l0Map[remainingForSensors[i].y][remainingForSensors[i].x]=L0_SENSOR;
    l0State.sensors.push({x:remainingForSensors[i].x,y:remainingForSensors[i].y});
  }
  const remainingForGuards=remainingForSensors.filter(c=>l0Map[c.y][c.x]===L0_FLOOR);
  const numGuards=3+Math.floor(Math.random()*2);
  for(let i=0;i<numGuards&&i<remainingForGuards.length;i++){
    const cell=remainingForGuards[i];
    l0State.guards.push({x:cell.x,y:cell.y,px:cell.x*TILE,py:cell.y*TILE,dir:Math.random()<0.5?'h':'v',dirSign:Math.random()<0.5?1:-1,range:3});
  }
  const remaining2=remainingForGuards.filter(c=>l0Map[c.y][c.x]===L0_FLOOR);
  if(remaining2.length>0){
    l0Map[remaining2[0].y][remaining2[0].x]=L0_TERMINAL;
    l0State.terminalPos={x:remaining2[0].x,y:remaining2[0].y};
  }
  l0Map._maskIds={};l0Map._suitIds={};
  let lootIdx=Math.min(numSensors+numGuards+1,freeCells.length-1);
  const guaranteedMasks=['prvu','pmg_ner'];
  for(const maskId of guaranteedMasks){
    if(lootIdx<freeCells.length){
      const cell=freeCells[lootIdx];
      if(l0Map[cell.y][cell.x]===L0_FLOOR){
        l0Map[cell.y][cell.x]=L0_GASMASK_ITEM;
        l0Map._maskIds[`${cell.x},${cell.y}`]=maskId;
      }
      lootIdx++;
    }
  }
  const numExtra=2+Math.floor(Math.random()*2);
  for(let i=0;i<numExtra&&lootIdx<freeCells.length;i++,lootIdx++){
    const cell=freeCells[lootIdx];
    if(l0Map[cell.y][cell.x]===L0_FLOOR){
      l0Map[cell.y][cell.x]=L0_GASMASK_ITEM;
      l0Map._maskIds[`${cell.x},${cell.y}`]=rollMask(7,true);
    }
  }
  if(Math.random()<0.4){
    for(let i=lootIdx;i<freeCells.length;i++){
      const cell=freeCells[i];
      if(l0Map[cell.y][cell.x]===L0_FLOOR){
        l0Map[cell.y][cell.x]=L0_SUIT_ITEM;
        l0Map._suitIds[`${cell.x},${cell.y}`]='hzi_suit';
        lootIdx=i+1;
        break;
      }
    }
  }
  for(let i=0;i<5&&lootIdx<freeCells.length;i++,lootIdx++){
    const cell=freeCells[lootIdx];
    if(l0Map[cell.y][cell.x]===L0_FLOOR)l0Map[cell.y][cell.x]=SUPPLY;
  }
  let spawnX=exitX,spawnY=exitY-1;
  if(l0Map[spawnY][spawnX]!==L0_FLOOR){spawnY=exitRoom.cy;spawnX=exitRoom.cx;}
  player.x=spawnX;player.y=spawnY;
  player.px=spawnX*TILE;player.py=spawnY*TILE;
  player.moving=false;
  currentShelter={hermodvers:[]};
  updateCamera();
}

function carveCorridor(map,x1,y1,x2,y2,floorTile,wallTile){
  let x=x1,y=y1;
  while(x!==x2){
    if(x>=1&&x<MAP_COLS-1&&y>=1&&y<MAP_ROWS-1)
      if(map[y][x]===wallTile)map[y][x]=floorTile;
    x+=x<x2?1:-1;
  }
  while(y!==y2){
    if(x>=1&&x<MAP_COLS-1&&y>=1&&y<MAP_ROWS-1)
      if(map[y][x]===wallTile)map[y][x]=floorTile;
    y+=y<y2?1:-1;
  }
}

function updateCamera(){
  const mapW=MAP_COLS*TILE,mapH=MAP_ROWS*TILE;
  camera.x=player.px+TILE/2-canvas.width/2;
  camera.y=player.py+TILE/2-canvas.height/2;
  camera.x=Math.max(0,Math.min(mapW-canvas.width,camera.x));
  camera.y=Math.max(0,Math.min(mapH-canvas.height,camera.y));
}

function initGame(){
  scene='city';currentShelter=null;l0State=null;returnPoint=null;
  money=0;hp=100;radiation=0;gameOver=false;
  particles=[];floatingTexts=[];
  ownedTools=[1];equippedTool=1;
  maskInventory=[];equippedMaskIndex=-1;
  suitInventory=[];equippedSuitIndex=-1;
  medkits=0;ippCount=0;tarenCount=0;
  isDoll=false;mastery=0;stepCount=0;
  Object.keys(SKILLS).forEach(k=>skillLevels[k]=0);
  hp=getSkillEffects().maxHp;
  generateCity();
  updateUI();
  document.getElementById('message').style.display='none';
  document.getElementById('restart-btn').style.display='none';
  document.getElementById('shop').style.display='none';
  document.getElementById('inventory').style.display='none';
  document.getElementById('admin').style.display='none';
  document.getElementById('skills').style.display='none';
  document.getElementById('hack').style.display='none';
  document.getElementById('alert').style.display='none';
}

function getCurrentMap(){
  if(scene==='city')return cityMap;
  if(scene==='shelter')return shelterMap;
  if(scene==='l0')return l0Map;
}

const keysPressed={up:false,down:false,left:false,right:false};
let moveInterval=null;
function startMoveLoop(){
  if(moveInterval)return;
  moveInterval=setInterval(()=>{
    if(keysPressed.up)tryMove(0,-1);
    else if(keysPressed.down)tryMove(0,1);
    else if(keysPressed.left)tryMove(-1,0);
    else if(keysPressed.right)tryMove(1,0);
  },130);
}
function stopMoveLoop(){
  if(moveInterval){clearInterval(moveInterval);moveInterval=null;}
}

function tryMove(dx,dy){
  if(gameOver||player.moving)return;
  if(document.getElementById('shop').style.display==='flex')return;
  if(document.getElementById('inventory').style.display==='flex')return;
  if(document.getElementById('admin').style.display==='flex')return;
  if(document.getElementById('skills').style.display==='flex')return;
  if(document.getElementById('hack').style.display==='flex')return;

  if(dx<0)player.dir='left';
  else if(dx>0)player.dir='right';
  else if(dy<0)player.dir='up';
  else if(dy>0)player.dir='down';

  const nx=player.x+dx,ny=player.y+dy;
  if(nx<0||nx>=MAP_COLS||ny<0||ny>=MAP_ROWS)return;
  const map=getCurrentMap();
  const tile=map[ny][nx];

  stepCount++;
  const eff=getSkillEffects();
  if(eff.hpRegen>0&&stepCount%5===0&&hp<eff.maxHp&&hp>0){
    hp=Math.min(eff.maxHp,hp+eff.hpRegen);
    updateUI();
  }

  if(scene==='city'){
    if(tile===BUILDING)return;
    moveTo(nx,ny);
    if(tile===RAD_ZONE||tile===RUBBLE)applyRadiation();
  }else if(scene==='shelter'){
    if(tile===WALL_INDOOR)return;
    if(tile===EXIT){exitShelter();return;}
    if(tile===HERMODVER){
      startHack(2,()=>{map[ny][nx]=FLOOR_INDOOR;showMessage('🚪 Гермодверь открыта!',1500);});
      return;
    }
    handleLootTile(tile,nx,ny,map,'shelter');
  }else if(scene==='l0'){
    if(tile===L0_WALL)return;
    if(tile===L0_EXIT){exitShelter();return;}
    if(tile===L0_HERMODVER){
      startHack(3,()=>{map[ny][nx]=L0_FLOOR;showMessage('🚪 Гермодверь Л0 открыта!',1500);});
      return;
    }
    if(tile===L0_TERMINAL){
      if(l0State.terminalHacked){showMessage('Терминал уже взломан',1500);return;}
      startTerminalHack();return;
    }
    if(tile===L0_SENSOR){
      if(!l0State.terminalHacked&&Math.random()<0.4)triggerAlert();
      moveTo(nx,ny);return;
    }
    handleLootTile(tile,nx,ny,map,'l0');
  }
}

function handleLootTile(tile,nx,ny,map,mapType){
  const maskTile=mapType==='l0'?L0_GASMASK_ITEM:GASMASK_ITEM;
  const suitTile=mapType==='l0'?L0_SUIT_ITEM:SUIT_ITEM;
  const floorTile=mapType==='l0'?L0_FLOOR:FLOOR_INDOOR;
  if(tile===maskTile){
    const maskId=(map._maskIds&&map._maskIds[`${nx},${ny}`])||'cloth';
    const inst=createMaskInstance(maskId);
    maskInventory.push(inst);
    map[ny][nx]=floorTile;
    if(map._maskIds)delete map._maskIds[`${nx},${ny}`];
    const s=getMaskStats(inst);
    spawnFloatingText(nx,ny,`${inst.rotten?'🦠':''}${s.name}`,s.color);
    spawnParticles(nx,ny,s.color,15);
    checkDollStatus();updateUI();moveTo(nx,ny);return;
  }
  if(tile===suitTile){
    const suitId=(map._suitIds&&map._suitIds[`${nx},${ny}`])||'cloth_suit';
    const inst=createSuitInstance(suitId);
    suitInventory.push(inst);
    map[ny][nx]=floorTile;
    if(map._suitIds)delete map._suitIds[`${nx},${ny}`];
    const s=getSuitStats(inst);
    spawnFloatingText(nx,ny,`${inst.rotten?'🦠':''}${s.name}`,s.color);
    spawnParticles(nx,ny,s.color,15);
    if(suitId==='hzi_suit')showMessage('🥋 КОСТЮМ ХЗИ НАЙДЕН!<br>Защита +10',2500);
    updateUI();moveTo(nx,ny);return;
  }
  if(tile===MEDKIT_ITEM){
    medkits++;map[ny][nx]=floorTile;
    spawnFloatingText(nx,ny,'+🩹','#ff9bb3');
    spawnParticles(nx,ny,'#ff9bb3',12);
    updateUI();moveTo(nx,ny);return;
  }
  if(tile===IPP_BOX){
    map[ny][nx]=floorTile;
    const ippGain=1+Math.floor(Math.random()*10);
    const medGain=1+Math.floor(Math.random()*2);
    const tarGain=1+Math.floor(Math.random()*10);
    ippCount+=ippGain;medkits+=medGain;tarenCount+=tarGain;
    spawnFloatingText(nx,ny,`📦`,'#ffaa66');
    showMessage(`📦 Ящик ИПП-8!<br>💊+${ippGain} 🩹+${medGain} 💉+${tarGain}`,2500);
    updateUI();moveTo(nx,ny);return;
  }
  if(tile===BOX_ITEM){
    map[ny][nx]=floorTile;
    const eff=getSkillEffects();
    const count=1+Math.floor(Math.random()*3)+eff.boxBonus;
    const allowGodlike=currentShelter.level>=7;
    let names=[];
    for(let i=0;i<count;i++){
      const maskId=rollMask(currentShelter.level-1,allowGodlike);
      const inst=createMaskInstance(maskId);
      maskInventory.push(inst);
      const s=getMaskStats(inst);
      names.push(`${inst.rotten?'🦠':''}${s.name}`);
    }
    spawnFloatingText(nx,ny,`📦+${count}😷`,'#ffcc66');
    showMessage(`📦 ${names.join(', ')}`,2200);
    checkDollStatus();updateUI();moveTo(nx,ny);return;
  }
  if(tile===SUPPLY){
    const amount=20+Math.floor(Math.random()*40);
    money+=amount;map[ny][nx]=floorTile;
    spawnFloatingText(nx,ny,`+💰${amount}`,'#ffd700');
    spawnParticles(nx,ny,'#ffd700',10);
    updateUI();moveTo(nx,ny);return;
  }
  moveTo(nx,ny);
}

function moveTo(nx,ny){
  player.x=nx;player.y=ny;
  player.moving=true;
  player.targetX=nx*TILE;player.targetY=ny*TILE;
}

function applyRadiation(){
  const eff=getSkillEffects();
  const prot=getTotalProtection();
  let dmg=Math.max(0,10-prot*2);
  let rad=Math.max(0,15-prot*3);
  rad=Math.floor(rad*eff.radReduction);
  dmg=Math.floor(dmg*eff.radReduction);
  radiation=Math.min(100,radiation+rad);
  hp-=dmg;
  if(dmg>0)spawnFloatingText(player.x,player.y,`-${dmg}❤️`,'#ff6b6b');
  else spawnFloatingText(player.x,player.y,'🛡️','#4CAF50');
  updateUI();
  if(hp<=0)die('☢️ Ты погиб от радиации!');
  else if(radiation>=100)die('☢️ Смертельная доза!');
}

function triggerAlert(){
  if(l0State.alerted)return;
  l0State.alerted=true;
  l0State.alertTimer=30;
  document.getElementById('alert').style.display='inline';
  showMessage('🚨 ТРЕВОГА! Охрана идёт!',2500);
}

function updateL0(){
  if(!l0State||scene!=='l0')return;
  for(const guard of l0State.guards){
    if(Math.random()<0.5)continue;
    let nx=guard.x,ny=guard.y;
    if(guard.dir==='h')nx+=guard.dirSign;
    else ny+=guard.dirSign;
    if(nx>=1&&nx<MAP_COLS-1&&ny>=1&&ny<MAP_ROWS-1){
      const tile=l0Map[ny][nx];
      if(tile===L0_FLOOR||tile===L0_SENSOR||tile===L0_GASMASK_ITEM||tile===SUPPLY||tile===L0_SUIT_ITEM){
        guard.x=nx;guard.y=ny;guard.px=nx*TILE;guard.py=ny*TILE;
      }else guard.dirSign*=-1;
    }else guard.dirSign*=-1;
    if(l0State.alerted){
      const dx=Math.sign(player.x-guard.x),dy=Math.sign(player.y-guard.y);
      if(Math.abs(player.x-guard.x)>Math.abs(player.y-guard.y)){
        const tnx=guard.x+dx;
        if(l0Map[guard.y]&&l0Map[guard.y][tnx]!==L0_WALL&&l0Map[guard.y][tnx]!==L0_HERMODVER){
          guard.x=tnx;guard.px=tnx*TILE;
        }
      }else{
        const tny=guard.y+dy;
        if(l0Map[tny]&&l0Map[tny][guard.x]!==L0_WALL&&l0Map[tny][guard.x]!==L0_HERMODVER){
          guard.y=tny;guard.py=tny*TILE;
        }
      }
    }
    if(Math.abs(guard.x-player.x)+Math.abs(guard.y-player.y)<=1){
      if(!l0State.alerted||l0State.alertTimer<=0){
        hp-=30;radiation=Math.min(100,radiation+20);
        spawnFloatingText(player.x,player.y,'-30❤️ ОХРАНА!','#ff2222');
        updateUI();
        if(hp<=0){die('🚔 Тебя поймала охрана Л0!');return;}
        exitShelter();return;
      }
    }
  }
  if(l0State.alerted){
    l0State.alertTimer--;
    if(l0State.alertTimer<=0){
      l0State.alerted=false;
      document.getElementById('alert').style.display='none';
      showMessage('✅ Тревога утихла',1500);
    }
  }
}

function useMedkit(){
  if(gameOver)return;
  if(medkits<=0){showMessage('🩹 Нет аптечек',1000);return;}
  const eff=getSkillEffects();
  if(hp>=eff.maxHp){showMessage('❤️ Полное',1000);return;}
  medkits--;
  const h=Math.min(30,eff.maxHp-hp);hp+=h;
  spawnFloatingText(player.x,player.y,`+${h}❤️`,'#ff9bb3');
  updateUI();
}
function useIPP(){
  if(gameOver)return;
  if(ippCount<=0){showMessage('💊 Нет ИПП',1000);return;}
  if(radiation<=0){showMessage('☢️ Радиация 0',1000);return;}
  ippCount--;
  const before=radiation;
  radiation=Math.max(0,radiation-20);
  spawnFloatingText(player.x,player.y,`-${before-radiation}☢️`,'#ffaa66');
  updateUI();
}
function useTaren(){
  if(gameOver)return;
  if(tarenCount<=0){showMessage('💉 Нет тарена',1000);return;}
  if(radiation<=0){showMessage('☢️ Радиация 0',1000);return;}
  tarenCount--;radiation=0;
  spawnFloatingText(player.x,player.y,'ПОЛНОЕ ОЧИЩЕНИЕ!','#cc66ff');
  showMessage('💉 Тарен! Радиация очищена',1800);
  updateUI();
}

// МИНИ-ИГРЫ ВЗЛОМА
function startHack(level,onSuccess){
  const eff=getSkillEffects();
  const adjLevel=Math.max(1,level+Math.floor(eff.hackDifficulty/5));
  const types=['dots','pick','code','wires','simon'];
  const type=types[Math.floor(Math.random()*types.length)];
  if(type==='dots')startDotsHack(adjLevel,onSuccess);
  else if(type==='pick')startPickHack(adjLevel,onSuccess);
  else if(type==='code')startCodeHack(adjLevel,onSuccess);
  else if(type==='wires')startWiresHack(adjLevel,onSuccess);
  else if(type==='simon')startSimonHack(adjLevel,onSuccess);
}
function setupHackUI(title,hint,showProgress=true){
  const hackEl=document.getElementById('hack');
  hackEl.style.display='flex';
  document.getElementById('hack-title').textContent=title;
  document.getElementById('hack-hint').textContent=hint;
  const area=document.getElementById('hack-area');
  area.innerHTML='';area.style.display='block';
  const extra=document.getElementById('hack-extra');
  extra.innerHTML='';
  document.getElementById('hack-progress').style.display=showProgress?'block':'none';
  document.getElementById('hack-progress-fill').style.width='0%';
  document.getElementById('hack-timer').textContent='⏱ 10';
  document.getElementById('hack-result').textContent='';
  return{hackEl,area,extra};
}
function finishHack(success,onSuccess,message){
  const result=document.getElementById('hack-result');
  const hackEl=document.getElementById('hack');
  if(success){
    result.textContent='✅ '+message;
    result.style.color='#8fff3f';
    setTimeout(()=>{hackEl.style.display='none';onSuccess();},700);
  }else{
    result.textContent='❌ '+message;
    result.style.color='#ff4444';
    setTimeout(()=>{hackEl.style.display='none';},1400);
  }
}
function startDotsHack(level,onSuccess){
  const eff=getSkillEffects();
  const{area}=setupHackUI('🔓 ВЗЛОМ — ТОЧКИ','Тапай по точкам!');
  const dotsNeeded=3+Math.floor(level*0.5);
  const timeLimit=(12-Math.floor(level*0.5))*eff.hackSpeed;
  let timeLeft=timeLimit,clicked=0,active=true;
  const progress=document.getElementById('hack-progress-fill');
  const timerEl=document.getElementById('hack-timer');
  for(let i=0;i<dotsNeeded;i++){
    const dot=document.createElement('div');
    dot.className='hack-dot';
    dot.style.left=(10+Math.random()*(area.clientWidth-56))+'px';
    dot.style.top=(10+Math.random()*(area.clientHeight-56))+'px';
    dot.textContent='⚡';
    dot.addEventListener('click',()=>{
      if(!active)return;
      clicked++;
      progress.style.width=(clicked/dotsNeeded*100)+'%';
      dot.style.display='none';
      if(clicked>=dotsNeeded){active=false;clearInterval(iv);clearInterval(mv);finishHack(true,onSuccess,'ВЗЛОМ УСПЕШЕН!');}
    });
    area.appendChild(dot);
  }
  const iv=setInterval(()=>{
    if(!active){clearInterval(iv);return;}
    timeLeft-=0.1;
    timerEl.textContent=`⏱ ${Math.max(0,timeLeft).toFixed(1)}`;
    if(timeLeft<=0){active=false;clearInterval(iv);clearInterval(mv);finishHack(false,onSuccess,'ВРЕМЯ ВЫШЛО!');}
  },100);
  const mv=setInterval(()=>{
    if(!active){clearInterval(mv);return;}
    document.querySelectorAll('.hack-dot').forEach(dot=>{
      if(dot.style.display==='none')return;
      const cx=parseFloat(dot.style.left),cy=parseFloat(dot.style.top);
      dot.style.left=Math.max(10,Math.min(area.clientWidth-56,cx+(Math.random()-0.5)*12))+'px';
      dot.style.top=Math.max(10,Math.min(area.clientHeight-56,cy+(Math.random()-0.5)*12))+'px';
    });
  },250);
}
function startPickHack(level,onSuccess){
  const{area,extra}=setupHackUI('🔧 ВЗЛОМ — ОТМЫЧКА','Нажми "СТОП" когда курсор в зелёной зоне!');
  area.style.display='none';
  const zoneWidth=Math.max(6,22-level*2);
  const zoneStart=20+Math.random()*(60-zoneWidth);
  const speed=8+level*2;
  let pos=0,dir=1,active=true,hits=0;
  const needHits=3;
  const track=document.createElement('div');
  track.className='pick-track';
  const zone=document.createElement('div');
  zone.className='pick-zone';
  zone.style.left=zoneStart+'%';
  zone.style.width=zoneWidth+'%';
  track.appendChild(zone);
  const cursor=document.createElement('div');
  cursor.className='pick-cursor';
  cursor.style.left='0%';
  track.appendChild(cursor);
  extra.appendChild(track);
  const status=document.createElement('div');
  status.style.cssText='font-size:12px;color:#ffd700;margin:6px 0;';
  status.textContent=`Попаданий: 0/${needHits}`;
  extra.appendChild(status);
  const btn=document.createElement('button');
  btn.className='pick-btn';
  btn.textContent='СТОП';
  extra.appendChild(btn);
  const anim=setInterval(()=>{
    if(!active){clearInterval(anim);return;}
    pos+=dir*speed*0.05;
    if(pos>=100){pos=100;dir=-1;}
    if(pos<=0){pos=0;dir=1;}
    cursor.style.left=pos+'%';
  },50);
  btn.addEventListener('click',()=>{
    if(!active)return;
    const inZone=pos>=zoneStart&&pos<=zoneStart+zoneWidth;
    if(inZone){
      hits++;
      status.textContent=`Попаданий: ${hits}/${needHits}`;
      status.style.color='#8fff3f';
      if(hits>=needHits){active=false;clearInterval(anim);finishHack(true,onSuccess,'ОТМЫЧКА СРАБОТАЛА!');}
    }else{active=false;clearInterval(anim);finishHack(false,onSuccess,'СЛИШКОМ РАНО/ПОЗДНО!');}
  });
}
function startCodeHack(level,onSuccess){
  const{area,extra}=setupHackUI('🔢 ВЗЛОМ — КОДОВЫЙ ЗАМОК','Введи код 3-мя цифрами!');
  area.style.display='none';
  const code=[];
  for(let i=0;i<3;i++)code.push(Math.floor(Math.random()*10));
  const input=[];
  const display=document.createElement('div');
  display.className='code-display';
  display.textContent='_ _ _';
  extra.appendChild(display);
  const hint=document.createElement('div');
  hint.className='code-hint';
  const sum=code.reduce((a,b)=>a+b,0);
  const maxDigit=Math.max(...code);
  hint.textContent=`Сумма: ${sum} • Макс: ${maxDigit}`;
  extra.appendChild(hint);
  const pad=document.createElement('div');
  pad.className='code-pad';
  for(let i=0;i<=9;i++){
    const b=document.createElement('button');
    b.className='code-btn';
    b.textContent=i;
    b.onclick=()=>{
      if(input.length>=3)return;
      input.push(i);
      display.textContent=input.map((d,idx)=>idx<input.length?d:'_').join(' ')+(input.length<3?' _'.repeat(3-input.length):'');
      if(input.length===3){
        const correct=input.every((d,idx)=>d===code[idx]);
        setTimeout(()=>{
          if(correct)finishHack(true,onSuccess,'КОД ВЕРНЫЙ!');
          else finishHack(false,onSuccess,`НЕВЕРНО. Код: ${code.join('')}`);
        },300);
      }
    };
    pad.appendChild(b);
  }
  const clear=document.createElement('button');
  clear.className='code-btn';
  clear.textContent='✖';
  clear.style.gridColumn='span 3';
  clear.onclick=()=>{input.length=0;display.textContent='_ _ _';};
  pad.appendChild(clear);
  extra.appendChild(pad);
}
function startWiresHack(level,onSuccess){
  const{area,extra}=setupHackUI('🔌 ВЗЛОМ — ПРОВОДА','Перережь правильный провод!');
  area.style.display='none';
  const colors=['#e53935','#43a047','#1e88e5','#fdd835'];
  const shuffled=[...colors].sort(()=>Math.random()-0.5);
  const correctIndex=Math.floor(Math.random()*shuffled.length);
  const correctColor=shuffled[correctIndex];
  const colorNames={'#e53935':'КРАСНЫЙ','#43a047':'ЗЕЛЁНЫЙ','#1e88e5':'СИНИЙ','#fdd835':'ЖЁЛТЫЙ'};
  const ruleEl=document.createElement('div');
  ruleEl.style.cssText='font-size:14px;font-weight:bold;color:#ffd700;margin:8px 0;';
  ruleEl.textContent=`⚠ ${colorNames[correctColor]}`;
  extra.appendChild(ruleEl);
  const row=document.createElement('div');
  row.className='wire-row';
  shuffled.forEach(color=>{
    const w=document.createElement('div');
    w.className='wire';
    w.style.background=color;
    w.onclick=()=>{
      if(color===correctColor)finishHack(true,onSuccess,'ПРАВИЛЬНЫЙ ПРОВОД!');
      else{hp-=20;updateUI();if(hp<=0)die('💥 Взрыв!');else finishHack(false,onSuccess,'НЕ ТОТ ПРОВОД! -20❤️');}
    };
    row.appendChild(w);
  });
  extra.appendChild(row);
}
function startSimonHack(level,onSuccess){
  const{area,extra}=setupHackUI('🎮 ВЗЛОМ — СИМОН','Повтори последовательность!');
  area.style.display='none';
  const seqLen=3+Math.floor(level/2);
  const colors=['r','g','b','y'];
  const seq=[];
  for(let i=0;i<seqLen;i++)seq.push(colors[Math.floor(Math.random()*4)]);
  const grid=document.createElement('div');
  grid.className='simon-grid';
  const btns={};
  colors.forEach(c=>{
    const b=document.createElement('div');
    b.className='simon-btn '+c;
    btns[c]=b;
    grid.appendChild(b);
  });
  extra.appendChild(grid);
  const status=document.createElement('div');
  status.className='simon-status';
  status.textContent='Смотри...';
  extra.appendChild(status);
  let playerIdx=0,showIdx=0,showing=true;
  const showNext=()=>{
    if(showIdx>=seq.length){showing=false;status.textContent='Твой ход!';return;}
    const c=seq[showIdx];
    btns[c].classList.add('active');
    setTimeout(()=>{
      btns[c].classList.remove('active');
      showIdx++;
      setTimeout(showNext,200);
    },500);
  };
  setTimeout(showNext,500);
  colors.forEach(c=>{
    btns[c].onclick=()=>{
      if(showing)return;
      btns[c].classList.add('active');
      setTimeout(()=>btns[c].classList.remove('active'),200);
      if(c===seq[playerIdx]){
        playerIdx++;
        if(playerIdx>=seq.length)finishHack(true,onSuccess,'ПОСЛЕДОВАТЕЛЬНОСТЬ ВЕРНА!');
      }else finishHack(false,onSuccess,'НЕВЕРНО!');
    };
  });
}
function startTerminalHack(){
  startHack(6,()=>{
    l0State.terminalHacked=true;
    if(l0State.alerted){l0State.alerted=false;document.getElementById('alert').style.display='none';}
    showMessage('💻 Терминал взломан!<br>Тревога отключена',2500);
  });
}

function interact(){
  if(document.getElementById('shop').style.display==='flex')return;
  if(document.getElementById('inventory').style.display==='flex')return;
  if(document.getElementById('admin').style.display==='flex')return;
  if(document.getElementById('skills').style.display==='flex')return;
  if(document.getElementById('hack').style.display==='flex')return;
  if(scene==='city'){
    const tile=cityMap[player.y][player.x];
    if(tile===L0_ENTRANCE){
      returnPoint={x:player.x,y:player.y};
      startHack(6,()=>{
        generateL0();scene='l0';
        showMessage('🏭 Л0 — РАБОЧЕЕ УБЕЖИЩЕ<br>Осторожно: охрана и датчики!',3000);
      });
      return;
    }
    if(tile===SHELTER_ENTRANCE||tile===SHELTER_ENTRANCE_HIGH){
      const lvl=(cityMap._shelterLevels&&cityMap._shelterLevels[`${player.y},${player.x}`])||1;
      const toolData=TOOLS.find(t=>t.id===equippedTool);
      if(!toolData||toolData.level<lvl){
        const needed=TOOLS[lvl-1];
        showMessage(`🔒 Ур.${lvl}<br>Нужен: ${needed?needed.icon+' '+needed.name:'инстр.'}`,3000);
        return;
      }
      returnPoint={x:player.x,y:player.y};
      pendingShelterLevel=lvl;
      startHack(lvl,()=>{
        if(pendingShelterLevel!==null){
          generateShelter(pendingShelterLevel);
          scene='shelter';
          const m=SHELTER_LEVELS[pendingShelterLevel].mastery;
          addMastery(m);
          showMessage(`🏚️ Убежище ур.${pendingShelterLevel}<br>⭐ +${Math.floor(m*getSkillEffects().masteryBonus)} мастерства`,2500);
          pendingShelterLevel=null;
          updateUI();
        }
      });
    }else showMessage('Пусто',1000);
  }
}

function exitShelter(){
  scene='city';currentShelter=null;l0State=null;
  document.getElementById('alert').style.display='none';
  if(returnPoint){
    player.x=returnPoint.x;player.y=returnPoint.y;
    player.px=player.x*TILE;player.py=player.y*TILE;
  }
  player.moving=false;
  updateCamera();
  showMessage('На поверхности',1500);
  updateUI();
}

// МАГАЗИН
let currentShopTab='tools';
function openShop(){document.getElementById('shop').style.display='flex';renderShop();}
function closeShop(){document.getElementById('shop').style.display='none';document.getElementById('shop-body').scrollTop=0;}
function renderShop(){
  const body=document.getElementById('shop-body');
  body.innerHTML='';
  document.querySelectorAll('[data-shop-tab]').forEach(tab=>{
    tab.classList.toggle('active',tab.dataset.shopTab===currentShopTab);
    tab.onclick=()=>{currentShopTab=tab.dataset.shopTab;renderShop();};
  });
  if(currentShopTab==='tools')renderTools(body);
  else if(currentShopTab==='sell')renderSell(body);
  else if(currentShopTab==='travel')renderTravel(body);
}
function renderTools(body){
  const eff=getSkillEffects();
  TOOLS.forEach(tool=>{
    const owned=ownedTools.includes(tool.id);
    const equipped=equippedTool===tool.id;
    const finalPrice=Math.floor(tool.price*eff.toolDiscount);
    const canAfford=money>=finalPrice;
    const div=document.createElement('div');
    div.className='item'+(owned?' owned':'')+(!owned&&!canAfford?' locked':'');
    div.innerHTML=`<div class="item-icon">${tool.icon}</div><div class="item-info"><div class="item-name">${tool.name} <span style="color:#66ccff">[ур.${tool.level}]</span></div><div class="item-desc">${tool.desc}</div><div class="item-price">${owned?'<span style="color:#4CAF50">✓</span>':'💰 '+finalPrice}</div></div><div class="item-action">${equipped?'🎽':owned?'Надеть':canAfford?'Купить':'—'}</div>`;
    div.addEventListener('click',()=>{
      if(owned){equippedTool=tool.id;renderShop();updateUI();}
      else if(canAfford){money-=finalPrice;ownedTools.push(tool.id);equippedTool=tool.id;renderShop();updateUI();}
    });
    body.appendChild(div);
  });
}
function renderSell(body){
  const eff=getSkillEffects();
  const header=document.createElement('div');
  header.style.cssText='text-align:center;color:#aaa;font-size:12px;margin-bottom:10px;';
  header.textContent=`Тап — продать • бонус +${Math.floor((eff.sellBonus-1)*100)}%`;
  body.appendChild(header);
  if(ippCount>0){
    const d=document.createElement('div');
    d.className='item';
    d.innerHTML=`<div class="item-icon">💊</div><div class="item-info"><div class="item-name" style="color:#ffaa66">ИПП-8 (x${ippCount})</div><div class="item-price">💰${Math.floor(8*eff.sellBonus)}</div></div><div class="item-action" style="background:rgba(255,215,0,0.3)">Продать</div>`;
    d.onclick=()=>{ippCount--;money+=Math.floor(8*eff.sellBonus);renderShop();updateUI();};
    body.appendChild(d);
  }
  if(suitInventory.length>0){
    const sorted=suitInventory.map((s,i)=>({...s,origIndex:i})).sort((a,b)=>RARITY_ORDER.indexOf(getSuitStats(a).rarity)-RARITY_ORDER.indexOf(getSuitStats(b).rarity));
    sorted.forEach(s=>{
      const stats=getSuitStats(s);
      const price=Math.floor(stats.effectiveValue*0.7*eff.sellBonus);
      const d=document.createElement('div');
      d.className='item'+(s.rotten?' rotten':'');
      d.innerHTML=`<div class="item-icon" style="color:${stats.color}">🥋</div><div class="item-info"><div class="item-name" style="color:${stats.color}">${s.rotten?'🦠':''}${stats.name}</div><div class="item-desc">${RARITY_INFO[stats.rarity].name} • +${stats.effectiveProtection}</div><div class="item-price">💰${price}</div></div><div class="item-action" style="background:rgba(255,215,0,0.3)">Продать</div>`;
      d.onclick=()=>{money+=price;suitInventory.splice(s.origIndex,1);if(equippedSuitIndex>s.origIndex)equippedSuitIndex--;else if(equippedSuitIndex===s.origIndex)equippedSuitIndex=-1;renderShop();updateUI();};
      body.appendChild(d);
    });
  }
  if(maskInventory.length>0){
    const sorted=maskInventory.map((m,i)=>({...m,origIndex:i})).sort((a,b)=>RARITY_ORDER.indexOf(getMaskStats(a).rarity)-RARITY_ORDER.indexOf(getMaskStats(b).rarity));
    sorted.forEach(m=>{
      const stats=getMaskStats(m);
      const price=Math.floor(stats.effectiveValue*0.7*eff.sellBonus);
      const d=document.createElement('div');
      d.className='item'+(m.rotten?' rotten':'');
      d.innerHTML=`<div class="item-icon" style="color:${stats.color}">😷</div><div class="item-info"><div class="item-name" style="color:${stats.color}">${m.rotten?'🦠':''}${stats.name}</div><div class="item-desc">${RARITY_INFO[stats.rarity].name} • +${stats.effectiveProtection}</div><div class="item-price">💰${price}</div></div><div class="item-action" style="background:rgba(255,215,0,0.3)">Продать</div>`;
      d.onclick=()=>{money+=price;maskInventory.splice(m.origIndex,1);if(equippedMaskIndex>m.origIndex)equippedMaskIndex--;else if(equippedMaskIndex===m.origIndex)equippedMaskIndex=-1;checkDollStatus();renderShop();updateUI();};
      body.appendChild(d);
    });
  }
  if(ippCount===0&&maskInventory.length===0&&suitInventory.length===0)
    body.innerHTML+='<div class="empty-msg">Нечего продавать</div>';
}
function renderTravel(body){
  const eff=getSkillEffects();
  const header=document.createElement('div');
  header.style.cssText='text-align:center;color:#aaa;font-size:12px;margin-bottom:10px;';
  header.textContent=`⭐ Мастерство: ${mastery}${eff.cityReqReduction<1?' • -'+Math.floor((1-eff.cityReqReduction)*100)+'% требование':''}`;
  body.appendChild(header);
  CITIES.forEach((city,i)=>{
    const current=i===currentCityIndex;
    const req=Math.floor(city.requiredMastery*eff.cityReqReduction);
    const canTravel=mastery>=req;
    const div=document.createElement('div');
    div.className='item'+(current?' equipped':'')+(!current&&!canTravel?' locked':'');
    let statusText='Переехать';
    if(current)statusText='🎽 Здесь';
    else if(!canTravel)statusText=`🔒 ${req}⭐`;
    div.innerHTML=`<div class="item-icon">🏙️</div><div class="item-info"><div class="item-name" style="color:${city.color}">${city.name}</div><div class="item-desc">Макс. ур.: ${city.maxShelterLevel} • Требуется: ⭐${req}</div></div><div class="item-action">${statusText}</div>`;
    if(!current&&canTravel){
      div.onclick=()=>{
        currentCityIndex=i;scene='city';currentShelter=null;
        generateCity();updateUI();
        showMessage(`🏙️ ${city.name}`,2000);renderShop();
      };
    }else if(!current&&!canTravel){
      div.onclick=()=>showMessage(`🔒 Нужно ${req}⭐<br>У тебя: ${mastery}⭐`,2500);
    }
    body.appendChild(div);
  });
}

function openInventory(){document.getElementById('inventory').style.display='flex';renderInventory();}
function closeInventory(){document.getElementById('inventory').style.display='none';document.getElementById('inv-body').scrollTop=0;}
function renderInventory(){
  const body=document.getElementById('inv-body');
  body.innerHTML='';
  if(isDoll){
    const d=document.createElement('div');
    d.style.cssText='text-align:center;padding:12px;background:linear-gradient(135deg,rgba(255,155,179,0.3),rgba(255,215,0,0.3));border:2px solid #ff9bb3;border-radius:8px;margin-bottom:8px;font-weight:bold;font-size:14px;';
    d.innerHTML='🧸 <span style="color:#ff9bb3">КУКЛА</span> 🧸<br><span style="font-size:11px">100+ противогазов</span>';
    body.appendChild(d);
  }
  const quick=document.createElement('div');
  quick.style.cssText='display:flex;gap:6px;margin-bottom:8px;font-size:11px;';
  quick.innerHTML=`<div style="flex:1;text-align:center;padding:6px;background:rgba(255,155,179,0.15);border-radius:6px;cursor:pointer" id="use-med">🩹<br><b>${medkits}</b></div><div style="flex:1;text-align:center;padding:6px;background:rgba(255,170,102,0.15);border-radius:6px;cursor:pointer" id="use-ipp">💊<br><b>${ippCount}</b></div><div style="flex:1;text-align:center;padding:6px;background:rgba(204,102,255,0.15);border-radius:6px;cursor:pointer" id="use-tar">💉<br><b>${tarenCount}</b></div>`;
  body.appendChild(quick);
  setTimeout(()=>{
    const um=document.getElementById('use-med'),ui=document.getElementById('use-ipp'),ut=document.getElementById('use-tar');
    if(um)um.onclick=()=>{useMedkit();renderInventory();};
    if(ui)ui.onclick=()=>{useIPP();renderInventory();};
    if(ut)ut.onclick=()=>{useTaren();renderInventory();};
  },0);
  if(suitInventory.length>0){
    const h=document.createElement('div');
    h.style.cssText='font-size:13px;font-weight:bold;color:#ffaa66;margin:8px 0 4px;';
    h.textContent=`🥋 Костюмы (${suitInventory.length})`;
    body.appendChild(h);
    const sorted=suitInventory.map((s,i)=>({...s,origIndex:i})).sort((a,b)=>RARITY_ORDER.indexOf(getSuitStats(a).rarity)-RARITY_ORDER.indexOf(getSuitStats(b).rarity));
    sorted.forEach(s=>{
      const stats=getSuitStats(s);
      const eq=equippedSuitIndex===s.origIndex;
      const d=document.createElement('div');
      d.className='item'+(eq?' equipped':'')+(s.rotten?' rotten':'');
      d.innerHTML=`<div class="item-icon" style="color:${stats.color}">🥋</div><div class="item-info"><div class="item-name" style="color:${stats.color}">${s.rotten?'🦠':''}${stats.name}</div><div class="item-desc">${RARITY_INFO[stats.rarity].name} • +${stats.effectiveProtection}</div></div><div class="item-action">${eq?'🎽':'Надеть'}</div>`;
      d.onclick=()=>{if(equippedSuitIndex===s.origIndex)equippedSuitIndex=-1;else equippedSuitIndex=s.origIndex;renderInventory();updateUI();};
      body.appendChild(d);
    });
  }
  if(maskInventory.length>0){
    const h=document.createElement('div');
    h.style.cssText='font-size:13px;font-weight:bold;color:#88cc44;margin:8px 0 4px;';
    h.textContent=`😷 Противогазы (${maskInventory.length})`;
    body.appendChild(h);
    const sorted=maskInventory.map((m,i)=>({...m,origIndex:i})).sort((a,b)=>RARITY_ORDER.indexOf(getMaskStats(a).rarity)-RARITY_ORDER.indexOf(getMaskStats(b).rarity));
    sorted.forEach(m=>{
      const stats=getMaskStats(m);
      const eq=equippedMaskIndex===m.origIndex;
      const d=document.createElement('div');
      d.className='item'+(eq?' equipped':'')+(m.rotten?' rotten':'');
      d.innerHTML=`<div class="item-icon" style="color:${stats.color}">😷</div><div class="item-info"><div class="item-name" style="color:${stats.color}">${m.rotten?'🦠':''}${stats.name}</div><div class="item-desc">${RARITY_INFO[stats.rarity].name} • +${stats.effectiveProtection}</div></div><div class="item-action">${eq?'🎽':'Надеть'}</div>`;
      d.onclick=()=>{if(equippedMaskIndex===m.origIndex)equippedMaskIndex=-1;else equippedMaskIndex=m.origIndex;renderInventory();updateUI();};
      body.appendChild(d);
    });
  }
  if(maskInventory.length===0&&suitInventory.length===0)
    body.innerHTML+='<div class="empty-msg">Пусто</div>';
}

function openSkills(){document.getElementById('skills').style.display='flex';renderSkills();}
function closeSkills(){document.getElementById('skills').style.display='none';document.getElementById('skills-body').scrollTop=0;}
function renderSkills(){
  const body=document.getElementById('skills-body');
  body.innerHTML='';
  const md=document.createElement('div');
  md.className='mastery-display';
  const rank=getMasteryRank();
  md.innerHTML=`⭐ ${mastery} мастерства<br><span style="font-size:11px">Ранг: ${rank.current.name}${rank.next?' • до '+rank.next.name+': '+(rank.next.at-mastery):''}</span>`;
  body.appendChild(md);
  const eff=getSkillEffects();
  const statsDiv=document.createElement('div');
  statsDiv.style.cssText='font-size:10px;color:#aaa;text-align:center;margin-bottom:8px;line-height:1.6;';
  statsDiv.innerHTML=`Скорость взлома: ${Math.round(eff.hackSpeed*100)}% • Удача: +${Math.round(eff.luckBonus*100)}% • Рад. защита: ${Math.round((1-eff.radReduction)*100)}%<br>Макс HP: ${eff.maxHp} • Продажа: ${Math.round(eff.sellBonus*100)}% • Доп. лут: +${eff.extraLoot}`;
  body.appendChild(statsDiv);
  const categories={};
  Object.entries(SKILLS).forEach(([key,skill])=>{
    if(!categories[skill.cat])categories[skill.cat]=[];
    categories[skill.cat].push({key,...skill});
  });
  Object.entries(categories).forEach(([cat,skills])=>{
    const catHeader=document.createElement('div');
    catHeader.className='skill-category';
    catHeader.textContent=cat;
    body.appendChild(catHeader);
    skills.forEach(skill=>{
      const lvl=skillLevels[skill.key]||0;
      const maxed=lvl>=skill.maxLevel;
      const nextCost=maxed?0:skill.cost[lvl];
      const canAfford=mastery>=nextCost;
      const div=document.createElement('div');
      div.className='skill-item'+(maxed?' maxed':'')+(!maxed&&!canAfford?' locked':'');
      div.innerHTML=`<div class="skill-icon">${skill.icon}</div><div class="skill-info"><div class="skill-name">${skill.name}</div><div class="skill-desc">${skill.desc}</div><div class="skill-level">Уровень: ${lvl}/${skill.maxLevel} ${maxed?'✓ MAX':'• След: ⭐'+nextCost}</div></div><button class="skill-btn" ${maxed||!canAfford?'disabled':''}>${maxed?'MAX':canAfford?'Купить':'⭐ мало'}</button>`;
      if(!maxed&&canAfford){
        div.querySelector('.skill-btn').onclick=(e)=>{
          e.stopPropagation();
          if(mastery>=nextCost){
            mastery-=nextCost;
            skillLevels[skill.key]=lvl+1;
            hp=Math.min(hp,getSkillEffects().maxHp);
            renderSkills();updateUI();
            showMessage(`🧬 ${skill.name} → ур.${lvl+1}`,1500);
          }
        };
      }
      body.appendChild(div);
    });
  });
}

// АДМИН
function openAdmin(){document.getElementById('admin').style.display='flex';renderAdmin();}
function closeAdmin(){document.getElementById('admin').style.display='none';}
function renderAdmin(){
  const masksList=document.getElementById('admin-masks-list');
  masksList.innerHTML='';
  Object.values(MASKS).forEach(m=>{
    const b=document.createElement('button');
    b.className='admin-btn';
    b.style.borderColor=m.color;
    b.textContent=m.name;
    b.onclick=()=>adminGiveMask(m.id);
    masksList.appendChild(b);
  });
  const suitsList=document.getElementById('admin-suits-list');
  suitsList.innerHTML='';
  Object.values(SUITS).forEach(s=>{
    const b=document.createElement('button');
    b.className='admin-btn';
    b.style.borderColor=s.color;
    b.textContent=s.name;
    b.onclick=()=>adminGiveSuit(s.id);
    suitsList.appendChild(b);
  });
  const citiesList=document.getElementById('admin-cities-list');
  citiesList.innerHTML='';
  CITIES.forEach((city,i)=>{
    const b=document.createElement('button');
    b.className='admin-btn';
    b.style.borderColor=city.color;
    b.textContent=city.name;
    b.onclick=()=>adminTravel(i);
    citiesList.appendChild(b);
  });
}
function adminGiveMask(maskId){maskInventory.push({maskId,rotten:false});checkDollStatus();updateUI();showMessage(`👑 ${MASKS[maskId].name}`,1200);}
function adminGiveSuit(suitId){suitInventory.push({suitId,rotten:false});updateUI();showMessage(`👑 ${SUITS[suitId].name}`,1200);}
function adminGiveMoney(){const v=parseInt(document.getElementById('admin-money-input').value)||1000;money+=v;updateUI();showMessage(`👑 +${v}💰`,1200);}
function adminGiveAllRes(){money+=10000;medkits+=100;ippCount+=100;tarenCount+=100;updateUI();showMessage('👑 +10000💰 +100🩹 +100💊 +100💉',1500);}
function adminGiveTools(){ownedTools=TOOLS.map(t=>t.id);equippedTool=11;updateUI();showMessage('👑 Все инструменты',1200);}
function adminFullHeal(){hp=getSkillEffects().maxHp;radiation=0;updateUI();showMessage('👑 Полное лечение',1200);}
function adminGiveMastery(){const v=parseInt(document.getElementById('admin-mastery-input').value)||100;addMastery(v);showMessage(`👑 +${v}⭐ мастерства`,1200);}
function adminResetMastery(){mastery=0;updateUI();showMessage('👑 Мастерство сброшено',1200);}
function adminTravel(idx){currentCityIndex=idx;scene='city';currentShelter=null;generateCity();updateUI();closeAdmin();showMessage(`🏙️ ${CITIES[idx].name}`,1500);}

function die(reason){
  gameOver=true;
  const msg=document.getElementById('message');
  document.getElementById('message-text').innerHTML=`${reason}<br><br>💰${money} 😷${maskInventory.length} 🥋${suitInventory.length}<br>⭐${mastery}${isDoll?'<br>🧸 КУКЛА':''}`;
  msg.style.color='#ff4444';
  msg.style.display='block';
  document.getElementById('restart-btn').style.display='inline-block';
}
function showMessage(text,duration=2000){
  const msg=document.getElementById('message');
  document.getElementById('message-text').innerHTML=text;
  msg.style.color='#fff';
  msg.style.display='block';
  if(messageTimeout)clearTimeout(messageTimeout);
  messageTimeout=setTimeout(()=>{if(!gameOver)msg.style.display='none';},duration);
}
function spawnParticles(tx,ty,color,count=8){
  for(let i=0;i<count;i++)
    particles.push({x:tx*TILE+TILE/2,y:ty*TILE+TILE/2,vx:(Math.random()-0.5)*6,vy:(Math.random()-0.5)*6-2,life:30,color});
}
function spawnFloatingText(tx,ty,text,color){
  floatingTexts.push({x:tx*TILE+TILE/2,y:ty*TILE+TILE/2,text,color,life:60});
}
function updateParticles(){
  particles.forEach(p=>{p.x+=p.vx;p.y+=p.vy;p.vy+=0.3;p.life--;});
  particles=particles.filter(p=>p.life>0);
  floatingTexts.forEach(f=>{f.y-=0.6;f.life--;});
  floatingTexts=floatingTexts.filter(f=>f.life>0);
}

function draw(){
  ctx.fillStyle='#0a0a12';ctx.fillRect(0,0,canvas.width,canvas.height);
  if(scene==='city')drawCity();
  else if(scene==='shelter')drawShelter();
  else if(scene==='l0')drawL0();
  particles.forEach(p=>{
    const sx=p.x-camera.x,sy=p.y-camera.y;
    if(sx<-10||sx>canvas.width+10||sy<-10||sy>canvas.height+10)return;
    ctx.globalAlpha=p.life/30;ctx.fillStyle=p.color;ctx.fillRect(sx,sy,4,4);
  });
  ctx.globalAlpha=1;
  floatingTexts.forEach(f=>{
    const sx=f.x-camera.x,sy=f.y-camera.y;
    if(sx<-50||sx>canvas.width+50||sy<-20||sy>canvas.height+20)return;
    ctx.globalAlpha=Math.min(1,f.life/30);ctx.fillStyle=f.color;ctx.font='bold 15px monospace';ctx.textAlign='center';ctx.fillText(f.text,sx,sy);
  });
  ctx.globalAlpha=1;
  drawPlayer();
  if(isDoll){
    ctx.fillStyle='rgba(255,155,179,0.3)';ctx.fillRect(8,8,100,22);
    ctx.strokeStyle='#ff9bb3';ctx.lineWidth=2;ctx.strokeRect(8,8,100,22);
    ctx.fillStyle='#ff9bb3';ctx.font='bold 12px monospace';ctx.textAlign='left';ctx.fillText('🧸 КУКЛА',14,24);
  }
}

function drawCity(){
  const startX=Math.max(0,Math.floor(camera.x/TILE));
  const startY=Math.max(0,Math.floor(camera.y/TILE));
  const endX=Math.min(MAP_COLS,startX+VIEW_COLS+2);
  const endY=Math.min(MAP_ROWS,startY+VIEW_ROWS+2);
  ctx.fillStyle='#3a3a4d';ctx.fillRect(0,0,canvas.width,canvas.height);
  for(let y=startY;y<endY;y++){
    for(let x=startX;x<endX;x++){
      const tile=cityMap[y][x];
      const px=x*TILE-camera.x,py=y*TILE-camera.y;
      if(tile===GROUND){
        ctx.fillStyle='#3a3a4d';ctx.fillRect(px,py,TILE,TILE);
        ctx.strokeStyle='rgba(255,255,255,0.05)';ctx.lineWidth=1;ctx.strokeRect(px,py,TILE,TILE);
      }else if(tile===BUILDING){
        ctx.fillStyle='#6b6b7d';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#5a5a6a';ctx.fillRect(px+2,py+2,TILE-4,TILE-4);
        ctx.fillStyle='rgba(255,220,100,0.3)';
        ctx.fillRect(px+6,py+6,5,5);ctx.fillRect(px+18,py+6,5,5);ctx.fillRect(px+6,py+18,5,5);ctx.fillRect(px+18,py+18,5,5);
      }else if(tile===DOOR){
        const topWall=y>0&&cityMap[y-1][x]===BUILDING;
        const bottomWall=y<MAP_ROWS-1&&cityMap[y+1][x]===BUILDING;
        const leftWall=x>0&&cityMap[y][x-1]===BUILDING;
        ctx.fillStyle='#3a3a4d';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#8b5a2b';
        if(topWall&&!bottomWall)ctx.fillRect(px+6,py+TILE-18,20,18);
        else if(bottomWall&&!topWall)ctx.fillRect(px+6,py,20,18);
        else if(leftWall)ctx.fillRect(px+TILE-18,py+6,18,20);
        else ctx.fillRect(px,py+6,18,20);
      }else if(tile===L0_ENTRANCE){
        ctx.fillStyle='#1a1a22';ctx.fillRect(px,py,TILE,TILE);
        const pulse=0.5+Math.sin(Date.now()/250)*0.4;
        ctx.fillStyle=`rgba(255,50,50,${pulse})`;
        ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,14,0,Math.PI*2);ctx.fill();
        ctx.strokeStyle='#ff2222';ctx.lineWidth=2;
        ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,14,0,Math.PI*2);ctx.stroke();
        ctx.fillStyle='#fff';ctx.font='bold 13px monospace';ctx.textAlign='center';
        ctx.fillText('Л0',px+TILE/2,py+TILE/2+5);
      }else if(tile===SHELTER_ENTRANCE||tile===SHELTER_ENTRANCE_HIGH){
        const lvl=(cityMap._shelterLevels&&cityMap._shelterLevels[`${y},${x}`])||1;
        const cfg=SHELTER_LEVELS[lvl]||SHELTER_LEVELS[1];
        ctx.fillStyle='#3a3a4d';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#555';ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,12,0,Math.PI*2);ctx.fill();
        ctx.strokeStyle=cfg.color;ctx.lineWidth=2;ctx.stroke();
        const glow=0.4+Math.sin(Date.now()/300)*0.3;
        ctx.globalAlpha=glow;ctx.strokeStyle=cfg.color;ctx.lineWidth=3;
        ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,14,0,Math.PI*2);ctx.stroke();
        ctx.globalAlpha=1;
        ctx.fillStyle=cfg.color;ctx.font='bold 13px monospace';ctx.textAlign='center';
        ctx.fillText('L'+lvl,px+TILE/2,py+TILE/2+5);
      }else if(tile===RUBBLE){
        ctx.fillStyle='#4a4a5d';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#6a6a7d';
        ctx.fillRect(px+6,py+10,7,7);ctx.fillRect(px+18,py+6,6,6);ctx.fillRect(px+12,py+22,8,5);
      }else if(tile===RAD_ZONE){
        const pulse=0.3+Math.sin(Date.now()/200)*0.2;
        ctx.fillStyle=`rgba(143,255,63,${pulse})`;ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#000';ctx.font='bold 18px monospace';ctx.textAlign='center';
        ctx.fillText('☢',px+TILE/2,py+TILE/2+7);
      }
    }
  }
  if(!gameOver){
    const tile=cityMap[player.y][player.x];
    if(tile===L0_ENTRANCE){
      const sx=player.px-camera.x+TILE/2,sy=player.py-camera.y-20;
      ctx.fillStyle='rgba(0,0,0,0.85)';ctx.fillRect(sx-70,sy-14,140,22);
      ctx.fillStyle='#ff4444';ctx.font='bold 11px monospace';ctx.textAlign='center';
      ctx.fillText('⚠ Л0 (охрана!)',sx,sy);
    }else if(tile===SHELTER_ENTRANCE||tile===SHELTER_ENTRANCE_HIGH){
      const lvl=(cityMap._shelterLevels&&cityMap._shelterLevels[`${player.y},${player.x}`])||1;
      const toolData=TOOLS.find(t=>t.id===equippedTool);
      const canOpen=toolData&&toolData.level>=lvl;
      const sx=player.px-camera.x+TILE/2,sy=player.py-camera.y-20;
      ctx.fillStyle='rgba(0,0,0,0.8)';ctx.fillRect(sx-55,sy-14,110,22);
      ctx.fillStyle=canOpen?'#8fff3f':'#ff6b6b';ctx.font='bold 11px monospace';ctx.textAlign='center';
      ctx.fillText(canOpen?`⚡ Взлом ур.${lvl}`:`🔒 Нужен ур.${lvl}`,sx,sy);
    }
  }
  drawMinimap('city');
}

function drawMinimap(type){
  const miniW=90,miniH=68;
  const miniX=canvas.width-miniW-8,miniY=8;
  ctx.fillStyle='rgba(0,0,0,0.6)';ctx.fillRect(miniX,miniY,miniW,miniH);
  ctx.strokeStyle='rgba(255,255,255,0.3)';ctx.lineWidth=1;ctx.strokeRect(miniX,miniY,miniW,miniH);
  const sx=miniW/MAP_COLS,sy=miniH/MAP_ROWS;
  const map=type==='city'?cityMap:(type==='shelter'?shelterMap:l0Map);
  for(let y=0;y<MAP_ROWS;y++){
    for(let x=0;x<MAP_COLS;x++){
      const t=map[y][x];
      if(type==='city'){
        if(t===BUILDING){ctx.fillStyle='#555';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+0.5,sy+0.5);}
        else if(t===L0_ENTRANCE){ctx.fillStyle='#ff2222';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+1,sy+1);}
        else if(t===SHELTER_ENTRANCE||t===SHELTER_ENTRANCE_HIGH){
          const lvl=(cityMap._shelterLevels&&cityMap._shelterLevels[`${y},${x}`])||1;
          ctx.fillStyle=(SHELTER_LEVELS[lvl]||SHELTER_LEVELS[1]).color;
          ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+1,sy+1);
        }else if(t===RAD_ZONE){ctx.fillStyle='#ff4444';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx,sy);}
      }else if(type==='shelter'){
        if(t===FLOOR_INDOOR){ctx.fillStyle='#5a5a6a';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+0.5,sy+0.5);}
        else if(t===EXIT){ctx.fillStyle='#8fff3f';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+1,sy+1);}
        else if(t===HERMODVER){ctx.fillStyle='#ffaa00';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+1,sy+1);}
        else if(t===GASMASK_ITEM){ctx.fillStyle='#88cc44';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+1,sy+1);}
      }else if(type==='l0'){
        if(t===L0_FLOOR){ctx.fillStyle='#3a3a4a';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+0.5,sy+0.5);}
        else if(t===L0_EXIT){ctx.fillStyle='#8fff3f';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+1,sy+1);}
        else if(t===L0_HERMODVER){ctx.fillStyle='#ffaa00';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+1,sy+1);}
        else if(t===L0_SENSOR){ctx.fillStyle='#ffaa00';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx,sy);}
        else if(t===L0_TERMINAL){ctx.fillStyle='#00ccff';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+1,sy+1);}
        else if(t===L0_SUIT_ITEM){ctx.fillStyle='#66ff99';ctx.fillRect(miniX+x*sx,miniY+y*sy,sx+1,sy+1);}
      }
    }
  }
  if(type==='l0'&&l0State){
    l0State.guards.forEach(g=>{
      ctx.fillStyle='#ff2222';
      ctx.fillRect(miniX+g.x*sx-1,miniY+g.y*sy-1,sx+2,sy+2);
    });
  }
  ctx.fillStyle='#ffd700';ctx.fillRect(miniX+player.x*sx-1,miniY+player.y*sy-1,sx+2,sy+2);
}

function drawShelter(){
  const startX=Math.max(0,Math.floor(camera.x/TILE));
  const startY=Math.max(0,Math.floor(camera.y/TILE));
  const endX=Math.min(MAP_COLS,startX+VIEW_COLS+2);
  const endY=Math.min(MAP_ROWS,startY+VIEW_ROWS+2);
  ctx.fillStyle='#1a1a22';ctx.fillRect(0,0,canvas.width,canvas.height);
  for(let y=startY;y<endY;y++){
    for(let x=startX;x<endX;x++){
      const tile=shelterMap[y][x];
      const px=x*TILE-camera.x,py=y*TILE-camera.y;
      if(tile===WALL_INDOOR){
        ctx.fillStyle='#3a3a4a';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#2a2a3a';ctx.fillRect(px+2,py+2,TILE-4,TILE-4);
        ctx.strokeStyle='rgba(0,0,0,0.3)';ctx.lineWidth=1;
        ctx.beginPath();ctx.moveTo(px,py+TILE/2);ctx.lineTo(px+TILE,py+TILE/2);ctx.stroke();
      }else if(tile===FLOOR_INDOOR){
        ctx.fillStyle='#4a4a5a';ctx.fillRect(px,py,TILE,TILE);
        ctx.strokeStyle='rgba(0,0,0,0.15)';ctx.lineWidth=1;ctx.strokeRect(px,py,TILE,TILE);
      }else if(tile===EXIT){
        ctx.fillStyle='#4a4a5a';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#5a4a2a';ctx.fillRect(px+6,py+4,20,26);
        ctx.fillStyle='#8fff3f';ctx.font='bold 12px monospace';ctx.textAlign='center';
        ctx.fillText('↑',px+TILE/2,py+20);
      }else if(tile===HERMODVER){
        ctx.fillStyle='#5a5a6a';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#666';ctx.fillRect(px+4,py+4,TILE-8,TILE-8);
        ctx.strokeStyle='#ffaa00';ctx.lineWidth=2;
        ctx.strokeRect(px+6,py+6,TILE-12,TILE-12);
        ctx.fillStyle='#ffaa00';ctx.font='bold 16px monospace';ctx.textAlign='center';
        ctx.fillText('🚪',px+TILE/2,py+TILE/2+6);
      }else if(tile===GASMASK_ITEM){
        const mid=(shelterMap._maskIds&&shelterMap._maskIds[`${x},${y}`])||'cloth';
        drawMaskIcon(px,py,MASKS[mid]);
      }else if(tile===SUIT_ITEM){
        const sid=(shelterMap._suitIds&&shelterMap._suitIds[`${x},${y}`])||'cloth_suit';
        drawSuitIcon(px,py,SUITS[sid]);
      }else if(tile===MEDKIT_ITEM)drawMedkitIcon(px,py);
      else if(tile===BOX_ITEM)drawBoxIcon(px,py);
      else if(tile===IPP_BOX)drawIppBoxIcon(px,py);
      else if(tile===SUPPLY){
        ctx.fillStyle='#4a4a5a';ctx.fillRect(px,py,TILE,TILE);
        const glow=0.5+Math.sin(Date.now()/300+y)*0.3;
        ctx.fillStyle=`rgba(255,215,0,${glow})`;ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,12,0,Math.PI*2);ctx.fill();
        ctx.fillStyle='#8b5a2b';ctx.fillRect(px+8,py+10,16,14);
        ctx.fillStyle='#ffd700';ctx.font='bold 12px monospace';ctx.textAlign='center';
        ctx.fillText('💰',px+TILE/2,py+TILE/2+4);
      }
    }
  }
  ctx.fillStyle='rgba(0,0,0,0.7)';ctx.fillRect(0,0,canvas.width,22);
  const cfg=SHELTER_LEVELS[currentShelter.level]||SHELTER_LEVELS[1];
  ctx.fillStyle=cfg.color;ctx.font='bold 14px monospace';ctx.textAlign='center';
  ctx.fillText(`🏚️ Ур.${currentShelter.level} • Комнат: ${currentShelter.rooms.length}`,canvas.width/2,15);
}

function drawL0(){
  const startX=Math.max(0,Math.floor(camera.x/TILE));
  const startY=Math.max(0,Math.floor(camera.y/TILE));
  const endX=Math.min(MAP_COLS,startX+VIEW_COLS+2);
  const endY=Math.min(MAP_ROWS,startY+VIEW_ROWS+2);
  ctx.fillStyle='#0a0a12';ctx.fillRect(0,0,canvas.width,canvas.height);
  for(let y=startY;y<endY;y++){
    for(let x=startX;x<endX;x++){
      const tile=l0Map[y][x];
      const px=x*TILE-camera.x,py=y*TILE-camera.y;
      if(tile===L0_WALL){
        ctx.fillStyle='#22222a';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#181820';ctx.fillRect(px+2,py+2,TILE-4,TILE-4);
      }else if(tile===L0_FLOOR){
        ctx.fillStyle='#2a2a3a';ctx.fillRect(px,py,TILE,TILE);
        ctx.strokeStyle='rgba(255,255,255,0.05)';ctx.lineWidth=1;ctx.strokeRect(px,py,TILE,TILE);
      }else if(tile===L0_EXIT){
        ctx.fillStyle='#2a2a3a';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#5a4a2a';ctx.fillRect(px+6,py+4,20,26);
        ctx.fillStyle='#8fff3f';ctx.font='bold 12px monospace';ctx.textAlign='center';
        ctx.fillText('↑',px+TILE/2,py+20);
      }else if(tile===L0_HERMODVER){
        ctx.fillStyle='#3a3a4a';ctx.fillRect(px,py,TILE,TILE);
        ctx.fillStyle='#555';ctx.fillRect(px+4,py+4,TILE-8,TILE-8);
        ctx.strokeStyle='#ff2222';ctx.lineWidth=2;
        ctx.strokeRect(px+6,py+6,TILE-12,TILE-12);
        ctx.fillStyle='#ff2222';ctx.font='bold 16px monospace';ctx.textAlign='center';
        ctx.fillText('🚪',px+TILE/2,py+TILE/2+6);
      }else if(tile===L0_SENSOR){
        ctx.fillStyle='#2a2a3a';ctx.fillRect(px,py,TILE,TILE);
        const pulse=0.4+Math.sin(Date.now()/400+x)*0.3;
        ctx.fillStyle=`rgba(255,170,0,${pulse})`;
        ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,8,0,Math.PI*2);ctx.fill();
        ctx.fillStyle='#000';ctx.font='bold 12px monospace';ctx.textAlign='center';
        ctx.fillText('📡',px+TILE/2,py+TILE/2+4);
      }else if(tile===L0_TERMINAL){
        ctx.fillStyle='#2a2a3a';ctx.fillRect(px,py,TILE,TILE);
        const pulse=0.5+Math.sin(Date.now()/300)*0.3;
        ctx.fillStyle=`rgba(0,200,255,${pulse})`;
        ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,10,0,Math.PI*2);ctx.fill();
        ctx.fillStyle='#000';ctx.font='bold 12px monospace';ctx.textAlign='center';
        ctx.fillText('💻',px+TILE/2,py+TILE/2+4);
      }else if(tile===L0_GASMASK_ITEM){
        const mid=(l0Map._maskIds&&l0Map._maskIds[`${x},${y}`])||'cloth';
        drawMaskIcon(px,py,MASKS[mid]);
      }else if(tile===L0_SUIT_ITEM){
        const sid=(l0Map._suitIds&&l0Map._suitIds[`${x},${y}`])||'cloth_suit';
        drawSuitIcon(px,py,SUITS[sid]);
      }else if(tile===SUPPLY){
        ctx.fillStyle='#2a2a3a';ctx.fillRect(px,py,TILE,TILE);
        const glow=0.5+Math.sin(Date.now()/300+y)*0.3;
        ctx.fillStyle=`rgba(255,215,0,${glow})`;ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,12,0,Math.PI*2);ctx.fill();
        ctx.fillStyle='#8b5a2b';ctx.fillRect(px+8,py+10,16,14);
        ctx.fillStyle='#ffd700';ctx.font='bold 12px monospace';ctx.textAlign='center';
        ctx.fillText('💰',px+TILE/2,py+TILE/2+4);
      }
    }
  }
  if(l0State){
    l0State.guards.forEach(g=>{
      const gx=g.px-camera.x,gy=g.py-camera.y;
      ctx.fillStyle=l0State.alerted?'rgba(255,0,0,0.15)':'rgba(255,200,0,0.08)';
      ctx.beginPath();ctx.arc(gx+TILE/2,gy+TILE/2,g.range*TILE,0,Math.PI*2);ctx.fill();
      ctx.fillStyle=l0State.alerted?'#ff2222':'#cc4444';
      ctx.fillRect(gx+8,gy+12,16,18);
      ctx.fillStyle='#c9b38a';
      ctx.beginPath();ctx.arc(gx+TILE/2,gy+10,7,0,Math.PI*2);ctx.fill();
      ctx.fillStyle='#222';
      ctx.fillRect(gx+10,gy+6,12,6);
    });
  }
  ctx.fillStyle='rgba(0,0,0,0.85)';ctx.fillRect(0,0,canvas.width,22);
  ctx.fillStyle=l0State.alerted?'#ff2222':'#ff8800';
  ctx.font='bold 14px monospace';ctx.textAlign='center';
  ctx.fillText(l0State.alerted?'🚨 ТРЕВОГА! 🚨':'🏭 Л0 — РАБОЧЕЕ УБЕЖИЩЕ',canvas.width/2,15);
  drawMinimap('l0');
}

function drawMedkitIcon(px,py){
  ctx.fillStyle='#4a4a5a';ctx.fillRect(px,py,TILE,TILE);
  const glow=0.5+Math.sin(Date.now()/300+px*0.1)*0.3;
  ctx.fillStyle=`rgba(255,155,179,${glow})`;ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,13,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#d8d0c8';ctx.fillRect(px+7,py+9,18,14);
  ctx.fillStyle='#e91e63';ctx.fillRect(px+14,py+11,4,10);ctx.fillRect(px+11,py+14,10,4);
}
function drawBoxIcon(px,py){
  ctx.fillStyle='#4a4a5a';ctx.fillRect(px,py,TILE,TILE);
  const glow=0.5+Math.sin(Date.now()/280+px*0.1)*0.3;
  ctx.fillStyle=`rgba(255,204,102,${glow})`;ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,14,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#b8885a';ctx.fillRect(px+5,py+8,22,16);
  ctx.fillStyle='#7a3a00';ctx.font='bold 12px monospace';ctx.textAlign='center';
  ctx.fillText('?',px+TILE/2,py+TILE/2+6);
}
function drawIppBoxIcon(px,py){
  ctx.fillStyle='#4a4a5a';ctx.fillRect(px,py,TILE,TILE);
  const glow=0.5+Math.sin(Date.now()/320+px*0.1)*0.3;
  ctx.fillStyle=`rgba(255,170,102,${glow})`;ctx.beginPath();ctx.arc(px+TILE/2,py+TILE/2,14,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#f5f5f5';ctx.fillRect(px+5,py+8,22,16);
  ctx.fillStyle='#ff4444';ctx.fillRect(px+14,py+10,4,12);ctx.fillRect(px+10,py+14,12,4);
}
function drawMaskIcon(px,py,mask){
  if(!mask)mask=MASKS.cloth;
  ctx.fillStyle='#4a4a5a';ctx.fillRect(px,py,TILE,TILE);
  const rc=RARITY_INFO[mask.rarity].color;
  const glow=0.4+Math.sin(Date.now()/300+px*0.1)*0.25;
  const grd=ctx.createRadialGradient(px+TILE/2,py+TILE/2,2,px+TILE/2,py+TILE/2,16);
  grd.addColorStop(0,hexToRgba(mask.color,glow*1.2));
  grd.addColorStop(1,hexToRgba(mask.color,0));
  ctx.fillStyle=grd;ctx.fillRect(px,py,TILE,TILE);
  const cx=px+TILE/2,cy=py+TILE/2;
  ctx.fillStyle=mask.color;ctx.beginPath();ctx.ellipse(cx,cy,11,9,0,0,Math.PI*2);ctx.fill();
  ctx.strokeStyle='#222';ctx.lineWidth=1.5;ctx.stroke();
  ctx.fillStyle='#111';
  ctx.beginPath();ctx.arc(cx-4.5,cy-1,2.5,0,Math.PI*2);ctx.arc(cx+4.5,cy-1,2.5,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#88cc44';
  ctx.beginPath();ctx.arc(cx-4.5,cy-1,1.2,0,Math.PI*2);ctx.arc(cx+4.5,cy-1,1.2,0,Math.PI*2);ctx.fill();
  const stars={common:1,uncommon:2,rare:3,epic:4,legendary:5,mythic:6,exotic:7,ancient:8,godlike:9,divine:10,cosmic:11};
  ctx.fillStyle=rc;ctx.font='bold 6px monospace';ctx.textAlign='center';
  ctx.fillText('★'.repeat(Math.min(stars[mask.rarity]||1,11)),cx,py+TILE-2);
}
function drawSuitIcon(px,py,suit){
  if(!suit)suit=SUITS.cloth_suit;
  ctx.fillStyle='#4a4a5a';ctx.fillRect(px,py,TILE,TILE);
  const glow=0.4+Math.sin(Date.now()/300+px*0.1)*0.25;
  const grd=ctx.createRadialGradient(px+TILE/2,py+TILE/2,2,px+TILE/2,py+TILE/2,16);
  grd.addColorStop(0,hexToRgba(suit.color,glow*1.2));
  grd.addColorStop(1,hexToRgba(suit.color,0));
  ctx.fillStyle=grd;ctx.fillRect(px,py,TILE,TILE);
  const cx=px+TILE/2,cy=py+TILE/2;
  ctx.fillStyle=suit.color;
  ctx.fillRect(cx-8,cy-4,16,14);
  ctx.beginPath();ctx.arc(cx,cy-8,6,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#111';ctx.beginPath();ctx.arc(cx,cy-8,3.5,0,Math.PI*2);ctx.fill();
  ctx.fillStyle='#88cc44';ctx.beginPath();ctx.arc(cx,cy-8,1.5,0,Math.PI*2);ctx.fill();
  const rc=RARITY_INFO[suit.rarity].color;
  const stars={common:1,uncommon:2,rare:3,epic:4,legendary:5,mythic:6,exotic:7,ancient:8,godlike:9,divine:10,cosmic:11};
  ctx.fillStyle=rc;ctx.font='bold 6px monospace';ctx.textAlign='center';
  ctx.fillText('★'.repeat(Math.min(stars[suit.rarity]||1,11)),cx,py+TILE-2);
}
function hexToRgba(hex,a){
  const r=parseInt(hex.slice(1,3),16),g=parseInt(hex.slice(3,5),16),b=parseInt(hex.slice(5,7),16);
  return`rgba(${r},${g},${b},${a})`;
}

function drawPlayer(){
  const sx=player.moving?player.px:player.x*TILE;
  const sy=player.moving?player.py:player.y*TILE;
  const dx=sx-camera.x,dy=sy-camera.y;
  const grad=ctx.createRadialGradient(dx+TILE/2,dy+TILE/2,5,dx+TILE/2,dy+TILE/2,50);
  grad.addColorStop(0,'rgba(255,240,150,0.25)');
  grad.addColorStop(1,'rgba(255,240,150,0)');
  ctx.fillStyle=grad;ctx.beginPath();ctx.arc(dx+TILE/2,dy+TILE/2,50,0,Math.PI*2);ctx.fill();
  if(isDoll){
    const dg=ctx.createRadialGradient(dx+TILE/2,dy+TILE/2,8,dx+TILE/2,dy+TILE/2,35);
    dg.addColorStop(0,'rgba(255,155,179,0.35)');dg.addColorStop(1,'rgba(255,155,179,0)');
    ctx.fillStyle=dg;ctx.beginPath();ctx.arc(dx+TILE/2,dy+TILE/2,35,0,Math.PI*2);ctx.fill();
  }
  const suit=getEquippedSuit();
  ctx.fillStyle=suit?suit.color:'#6a8c5a';
  ctx.fillRect(dx+8,dy+12,16,18);
  ctx.fillStyle='#c9b38a';
  ctx.beginPath();ctx.arc(dx+TILE/2,dy+10,7,0,Math.PI*2);ctx.fill();
  const mask=getEquippedMask();
  if(mask){
    ctx.fillStyle=mask.color;
    ctx.beginPath();ctx.ellipse(dx+TILE/2,dy+10,9,7,0,0,Math.PI*2);ctx.fill();
    ctx.fillStyle='#111';
    ctx.beginPath();ctx.arc(dx+TILE/2-3,dy+9,1.8,0,Math.PI*2);ctx.arc(dx+TILE/2+3,dy+9,1.8,0,Math.PI*2);ctx.fill();
  }else{
    ctx.fillStyle='#000';ctx.fillRect(dx+12,dy+8,2,2);ctx.fillRect(dx+18,dy+8,2,2);
  }
  if(suit){
    ctx.strokeStyle=suit.color;ctx.lineWidth=1.5;
    ctx.beginPath();ctx.arc(dx+TILE/2,dy+10,10,0,Math.PI*2);ctx.stroke();
  }
  ctx.fillStyle='#ffd700';
  const ddx=player.dir==='left'?-1:player.dir==='right'?1:0;
  const ddy=player.dir==='up'?-1:player.dir==='down'?1:0;
  ctx.fillRect(dx+TILE/2-2+ddx*10,dy+TILE/2-2+ddy*10,4,4);
}

function updateMovement(){
  if(!player.moving)return;
  const dx=player.targetX-player.px,dy=player.targetY-player.py;
  const dist=Math.sqrt(dx*dx+dy*dy);
  if(dist<player.speed){player.px=player.targetX;player.py=player.targetY;player.moving=false;}
  else{player.px+=(dx/dist)*player.speed;player.py+=(dy/dist)*player.speed;}
  updateCamera();
}

function updateUI(){
  document.getElementById('money').textContent=money;
  document.getElementById('gasmasks').textContent=maskInventory.length;
  document.getElementById('medkits').textContent=medkits;
  document.getElementById('ipp').textContent=ippCount;
  document.getElementById('taren').textContent=tarenCount;
  document.getElementById('hp').textContent=Math.max(0,hp);
  document.getElementById('rad').textContent=Math.floor(radiation);
  const t=TOOLS.find(x=>x.id===equippedTool);
  document.getElementById('tool').textContent=t?`${t.icon}${t.level}`:'—';
  document.getElementById('city').textContent=CITIES[currentCityIndex].name;
  document.getElementById('mastery').textContent=mastery;
}

const heldDirections={up:false,down:false,left:false,right:false};
let holdTimer=null,repeatInterval=null,currentHeldDir=null;
function startHolding(dx,dy,dir){
  stopHolding();
  currentHeldDir=dir;heldDirections[dir]=true;
  tryMove(dx,dy);
  holdTimer=setTimeout(()=>{
    repeatInterval=setInterval(()=>{if(heldDirections[dir])tryMove(dx,dy);},130);
  },300);
}
function stopHolding(){
  if(holdTimer){clearTimeout(holdTimer);holdTimer=null;}
  if(repeatInterval){clearInterval(repeatInterval);repeatInterval=null;}
  if(currentHeldDir)heldDirections[currentHeldDir]=false;
  currentHeldDir=null;
}
function bindHoldButton(id,dx,dy,dir){
  const el=document.getElementById(id);
  let isDown=false;
  const press=(e)=>{if(e.cancelable)e.preventDefault();if(isDown)return;isDown=true;el.classList.add('pressed');startHolding(dx,dy,dir);};
  const release=(e)=>{if(e.cancelable)e.preventDefault();if(!isDown)return;isDown=false;el.classList.remove('pressed');stopHolding();};
  el.addEventListener('touchstart',press,{passive:false});
  el.addEventListener('touchend',release,{passive:false});
  el.addEventListener('touchcancel',release,{passive:false});
  el.addEventListener('mousedown',press);
  el.addEventListener('mouseup',release);
  el.addEventListener('mouseleave',release);
  el.addEventListener('contextmenu',(e)=>e.preventDefault());
}
bindHoldButton('up',0,-1,'up');
bindHoldButton('down',0,1,'down');
bindHoldButton('left',-1,0,'left');
bindHoldButton('right',1,0,'right');

function bindTapButton(id,action){
  const el=document.getElementById(id);
  el.addEventListener('click',(e)=>{e.preventDefault();action();});
  el.addEventListener('touchstart',(e)=>{e.preventDefault();action();},{passive:false});
}
bindTapButton('action',interact);
bindTapButton('shop-open',openShop);
bindTapButton('inv-open',openInventory);
bindTapButton('med-use',useMedkit);
bindTapButton('admin-open',openAdmin);
bindTapButton('skills-open',openSkills);

document.getElementById('shop-exit').addEventListener('click',closeShop);
document.getElementById('inv-exit').addEventListener('click',closeInventory);
document.getElementById('admin-exit').addEventListener('click',closeAdmin);
document.getElementById('skills-exit').addEventListener('click',closeSkills);
document.getElementById('restart-btn').addEventListener('click',initGame);

let touchStartX=0,touchStartY=0,touchStartTime=0,touchMoved=false;
canvas.addEventListener('touchstart',(e)=>{
  e.preventDefault();
  const t=e.touches[0];
  touchStartX=t.clientX;touchStartY=t.clientY;
  touchStartTime=Date.now();touchMoved=false;
},{passive:false});
canvas.addEventListener('touchmove',(e)=>{
  e.preventDefault();
  if(touchMoved)return;
  const t=e.touches[0];
  const dx=t.clientX-touchStartX,dy=t.clientY-touchStartY;
  if(Math.abs(dx)<24&&Math.abs(dy)<24)return;
  touchMoved=true;
  if(Math.abs(dx)>Math.abs(dy))tryMove(dx>0?1:-1,0);
  else tryMove(0,dy>0?1:-1);
},{passive:false});
canvas.addEventListener('touchend',(e)=>{
  e.preventDefault();
  if(!touchMoved&&Date.now()-touchStartTime<300)interact();
},{passive:false});

const keyMap={
  'arrowup':'up','w':'up','ц':'up',
  'arrowdown':'down','s':'down','ы':'down',
  'arrowleft':'left','a':'left','ф':'left',
  'arrowright':'right','d':'right','в':'right'
};
document.addEventListener('keydown',(e)=>{
  const key=e.key.toLowerCase();
  if(key==='p'){openAdmin();return;}
  if(key==='r'){initGame();return;}
  if(key==='e'||key===' '||key==='enter'){interact();return;}
  if(key==='m'){openShop();return;}
  if(key==='i'){openInventory();return;}
  if(key==='h'){useMedkit();return;}
  if(key==='f'){useIPP();return;}
  if(key==='g'){useTaren();return;}
  if(key==='n'){openSkills();return;}
  if(key==='escape'){closeShop();closeInventory();closeAdmin();closeSkills();return;}
  const dir=keyMap[key];
  if(dir){keysPressed[dir]=true;startMoveLoop();}
});
document.addEventListener('keyup',(e)=>{
  const key=e.key.toLowerCase();
  const dir=keyMap[key];
  if(dir){
    keysPressed[dir]=false;
    if(!keysPressed.up&&!keysPressed.down&&!keysPressed.left&&!keysPressed.right)stopMoveLoop();
  }
});

function resizeCanvas(){
  const wrap=document.getElementById('canvas-wrap');
  const maxW=wrap.clientWidth,maxH=wrap.clientHeight;
  const aspect=640/480;
  let w=maxW,h=w/aspect;
  if(h>maxH){h=maxH;w=h*aspect;}
  canvas.style.width=w+'px';
  canvas.style.height=h+'px';
}
window.addEventListener('resize',resizeCanvas);
window.addEventListener('orientationchange',()=>setTimeout(resizeCanvas,100));

let l0Tick=0;
function gameLoop(){
  updateMovement();
  updateParticles();
  if(scene==='l0'&&l0State){
    l0Tick++;
    if(l0Tick%10===0)updateL0();
  }
  draw();
  requestAnimationFrame(gameLoop);
}

initGame();
resizeCanvas();
gameLoop();
</script>
</body>
</html>
