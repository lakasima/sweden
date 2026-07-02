<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>북유럽 영유아교육 연수 동선 · 스톡홀름 → 헬싱키</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css"/>
<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink:#132530;--ink-soft:#4a606c;--mist:#eef2f4;--paper:#f8fafb;--line:#d5dee2;--sea:#0e3a53;
    --d2:#E0A32E;--d3:#D97B29;--d4:#C0562A;--d5:#3E8FB0;--d6:#2B6E96;--d7:#1C4E6B;--ferry:#5a7d8c;
  }
  *{box-sizing:border-box;margin:0;padding:0}
  html,body{height:100%}
  body{font-family:'Inter',system-ui,-apple-system,sans-serif;color:var(--ink);background:var(--mist);display:flex;flex-direction:column;height:100vh;overflow:hidden}
  header{background:var(--sea);color:#fff;padding:14px 22px;display:flex;align-items:baseline;gap:16px;flex-wrap:wrap;box-shadow:0 1px 0 rgba(0,0,0,.15);z-index:1200}
  header .mark{font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:11px;letter-spacing:.32em;text-transform:uppercase;color:var(--d2)}
  header h1{font-family:'Space Grotesk',sans-serif;font-weight:600;font-size:19px;letter-spacing:-.01em}
  header .sub{font-size:12.5px;color:#a9c2ce;font-weight:400}
  header .sub b{color:#e4edf1;font-weight:500}
  .shell{flex:1;display:flex;min-height:0}
  .panel{width:352px;flex:none;background:var(--paper);border-right:1px solid var(--line);display:flex;flex-direction:column;min-height:0}
  .tabs{display:flex;flex-wrap:wrap;gap:6px;padding:14px 16px 12px;border-bottom:1px solid var(--line)}
  .tab{font-family:'Space Grotesk',sans-serif;font-weight:600;font-size:12.5px;border:1px solid var(--line);background:#fff;color:var(--ink-soft);padding:6px 11px;border-radius:999px;cursor:pointer;transition:.15s;line-height:1}
  .tab:hover{border-color:var(--ink-soft)}
  .tab[aria-pressed="true"]{background:var(--ink);color:#fff;border-color:var(--ink)}
  .tab.all[aria-pressed="true"]{background:var(--sea);border-color:var(--sea)}
  .listwrap{overflow-y:auto;flex:1;padding:6px 0 24px}
  .daygroup{padding:14px 16px 2px}
  .dayhead{display:flex;align-items:center;gap:9px;margin-bottom:8px}
  .daydot{width:11px;height:11px;border-radius:3px;flex:none}
  .daytitle{font-family:'Space Grotesk',sans-serif;font-weight:600;font-size:13.5px}
  .daymeta{font-size:11.5px;color:var(--ink-soft);margin-left:auto}
  .stop{display:grid;grid-template-columns:26px 1fr;gap:10px;align-items:start;padding:8px 16px;cursor:pointer;border-left:3px solid transparent;transition:background .12s}
  .stop:hover{background:var(--mist)}
  .stop.active{background:var(--mist);border-left-color:var(--ink)}
  .num{width:26px;height:26px;border-radius:50%;color:#fff;font-family:'Space Grotesk',sans-serif;font-weight:600;font-size:12.5px;display:flex;align-items:center;justify-content:center;margin-top:1px}
  .num.hotel,.num.transport{border-radius:7px}
  .stop .name{font-weight:600;font-size:13.5px;line-height:1.3}
  .stop .desc{font-size:12px;color:var(--ink-soft);margin-top:2px;line-height:1.35}
  .stop .time{font-family:'Space Grotesk',sans-serif;font-size:11px;color:var(--ink-soft);font-weight:500}
  .tag{display:inline-block;font-size:10px;font-weight:600;letter-spacing:.02em;padding:1px 6px;border-radius:4px;margin-right:5px;vertical-align:1px}
  .tag.edu{background:#e7f0e9;color:#2f6b45}
  .tag.food{background:#f4ecdf;color:#8a6321}
  .tag.culture{background:#e6eef4;color:#2b5a80}
  .tag.transport{background:#eceff1;color:#4a606c}
  .tag.hotel{background:#efe9f2;color:#6a4a80}
  #map{flex:1;min-width:0;background:#dfe7ea}
  .leaflet-container{font-family:'Inter',sans-serif}
  .pin{display:flex;align-items:center;justify-content:center;font-family:'Space Grotesk',sans-serif;font-weight:600;font-size:13px;color:#fff;width:28px;height:28px;border-radius:50%;border:2.5px solid #fff;box-shadow:0 1px 4px rgba(0,0,0,.4)}
  .pin.sq{border-radius:8px}
  .leaflet-popup-content-wrapper{border-radius:10px}
  .leaflet-popup-content{margin:13px 15px;font-size:13px;line-height:1.45}
  .pop-day{font-family:'Space Grotesk',sans-serif;font-size:10.5px;font-weight:600;letter-spacing:.08em;text-transform:uppercase}
  .pop-name{font-weight:600;font-size:15px;margin:3px 0 4px}
  .pop-desc{color:#4a606c;font-size:12.5px}
  .pop-link{display:inline-block;margin-top:8px;font-size:12px;font-weight:600;text-decoration:none;color:var(--sea)}
  .pop-link:hover{text-decoration:underline}
  .legend-note{position:absolute;left:12px;bottom:12px;z-index:1000;background:rgba(248,250,251,.94);border:1px solid var(--line);border-radius:9px;padding:9px 12px;font-size:11px;color:var(--ink-soft);max-width:230px;line-height:1.5;backdrop-filter:blur(3px)}
  .legend-note b{color:var(--ink);font-weight:600}
  .ferry-key{display:inline-block;width:22px;border-top:2px dashed var(--ferry);vertical-align:3px;margin-right:5px}
  @media(max-width:760px){
    .shell{flex-direction:column}
    .panel{width:100%;max-height:44%;border-right:none;border-bottom:1px solid var(--line)}
    #map{min-height:56%}
    header{padding:11px 16px}
    header h1{font-size:16px}
    .legend-note{display:none}
  }
</style>
</head>
<body>
<header>
  <span class="mark">ECEC Study Tour</span>
  <h1>북유럽 영유아교육 연수 동선</h1>
  <span class="sub"><b>스웨덴 스톡홀름</b> → 실자라인 크루즈 → <b>핀란드 헬싱키</b> · 2026.09.28–10.03</span>
</header>
<div class="shell">
  <aside class="panel">
    <div class="tabs" id="tabs"></div>
    <div class="listwrap" id="list"></div>
  </aside>
  <div id="map">
    <div class="legend-note">번호는 <b>방문 순서</b>, 색은 <b>일자</b>를 뜻합니다. 따뜻한 색은 스톡홀름(DAY2–4), 차가운 색은 헬싱키(DAY5–7) 구간입니다. <span class="ferry-key"></span>는 발트해 크루즈 항로입니다.</div>
  </div>
</div>
<script>
const DAYS=[
  {id:2,date:"09.28 (월)",city:"스톡홀름",color:"#E0A32E",label:"도착·숲교육 프리스쿨"},
  {id:3,date:"09.29 (화)",city:"스톡홀름",color:"#D97B29",label:"나카시 교육행정·문화체험"},
  {id:4,date:"09.30 (수)",city:"스톡홀름",color:"#C0562A",label:"과학체험관·크루즈 승선"},
  {id:5,date:"10.01 (목)",city:"헬싱키",color:"#3E8FB0",label:"헬싱키 도착·필케 유아반"},
  {id:6,date:"10.02 (금)",city:"헬싱키",color:"#2B6E96",label:"ICEC 영아반·디자인 지구"},
  {id:7,date:"10.03 (토)",city:"헬싱키",color:"#1C4E6B",label:"전문가 특강·귀국"},
];
const TAGTEXT={edu:"교육",food:"식사",culture:"문화",transport:"이동",hotel:"숙박"};
const STOPS=[
  {day:2,n:1,type:"edu",name:"오르 오흐 프리스쿨 (I Ur & Skur)",time:"10:30",desc:"숲교육 특화 프리스쿨① · 놀이중심 교육 참관",lat:59.2509233,lng:18.1780836,url:"https://maps.google.com/?cid=14145197212601160949"},
  {day:2,n:2,type:"food",name:"펠리칸 (Pelikan)",time:"13:30",desc:"스웨덴 전통식 중식 (1904년)",lat:59.3105951,lng:18.0762457,url:"https://maps.google.com/?cid=16720244894218062023"},
  {day:2,n:3,type:"culture",name:"감라스탄 구시가지",time:"15:00",desc:"왕궁·광장·골목길 시민문화 관찰",lat:59.3256954,lng:18.0718675,url:"https://maps.google.com/?cid=2738468898257406737"},
  {day:2,n:4,type:"culture",name:"스톡홀름 시청",time:"16:30",desc:"외관 관람 · 멜라렌 호수 전망",lat:59.327789,lng:18.0551787,url:"https://maps.google.com/?cid=12587500543629563072"},
  {day:2,n:5,type:"food",name:"덴 귤데네 프레덴",time:"18:30",desc:"환영 만찬 (1722년)",lat:59.3231727,lng:18.0737898,url:"https://maps.google.com/?cid=10005645876850141349"},
  {day:2,n:6,type:"hotel",name:"호보 호텔 스톡홀름",time:"숙박",desc:"4성급 · 1·2박",lat:59.3308202,lng:18.0668655,url:"https://maps.google.com/?cid=15322259592373557168"},
  {day:3,n:1,type:"edu",name:"나카시청 (Nacka kommun)",time:"09:00",desc:"교육행정기관 · 지방자치 지원체계 벤치마킹",lat:59.3092328,lng:18.2705343,url:"https://maps.google.com/?cid=4243095090868330062"},
  {day:3,n:2,type:"food",name:"울라 빈블라드 (Ulla Winbladh)",time:"12:00",desc:"현지식 중식",lat:59.32807,lng:18.09984,url:"https://maps.google.com/?cid=8920765846814783538"},
  {day:3,n:3,type:"culture",name:"유니바켄 (Junibacken)",time:"13:30",desc:"아스트리드 린드그렌 동화 체험 · 아동문화",lat:59.3295295,lng:18.0896431,url:"https://maps.google.com/?cid=18081353623053479936"},
  {day:3,n:4,type:"culture",name:"스칸센 (Skansen)",time:"15:15",desc:"세계 최초 야외박물관 · 전통생활 체험",lat:59.3263227,lng:18.1058583,url:"https://maps.google.com/?cid=3185653315203925297"},
  {day:4,n:1,type:"edu",name:"톰 티츠 과학체험관",time:"09:30",desc:"체험형 STEAM 융합교육 (쇠데르텔리에)",lat:59.2002344,lng:17.6237313,url:"https://maps.google.com/?cid=3131331212142122116"},
  {day:4,n:2,type:"food",name:"레스토랑 트라디션 (Tradition)",time:"12:30",desc:"스웨덴 전통식 중식",lat:59.3259527,lng:18.0738534,url:"https://maps.google.com/?cid=11854635041538093026"},
  {day:4,n:3,type:"transport",name:"버르타함넨 페리 터미널",time:"16:45",desc:"실자라인 크루즈 승선 → 헬싱키 (선상 1박)",lat:59.3513813,lng:18.1116392,url:"https://maps.google.com/?cid=3956410145359589918"},
  {day:5,n:1,type:"hotel",name:"소코스 호텔 프레지덴티",time:"11:30",desc:"4성급 · 짐 보관·휴식",lat:60.1706895,lng:24.9323809,url:"https://maps.google.com/?cid=3824736974211603794"},
  {day:5,n:2,type:"food",name:"사보타
