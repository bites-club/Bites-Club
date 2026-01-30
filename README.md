[index.html](https://github.com/user-attachments/files/24971339/index.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Bites Club</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">

<style>
/* --- ALL YOUR CSS (unchanged) --- */
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:'DM Sans',sans-serif;overflow:hidden;background:#000;color:#fff}
.app-container{width:100vw;height:100vh;position:relative;overflow:hidden;touch-action:pan-y}
.video-container{width:100%;height:100%;position:relative}
.video-background{width:100%;height:100%;object-fit:cover;filter:brightness(.8)}
.header{position:absolute;top:0;left:0;right:0;z-index:20;padding:16px 20px;background:linear-gradient(to bottom,rgba(0,0,0,.7),transparent)}
.logo{font-family:'Syne';font-size:28px;font-weight:800}
.logo-accent{width:8px;height:8px;background:#FF6B5A;border-radius:50%;display:inline-block;margin-left:6px}
.restaurant-overlay{position:absolute;bottom:0;left:0;right:0;padding:24px 20px 32px;background:linear-gradient(to top,rgba(0,0,0,.95),transparent)}
.restaurant-name{font-family:'Syne';font-size:32px;font-weight:800;cursor:pointer}
.dishes-list{display:flex;gap:8px;flex-wrap:wrap;margin:12px 0}
.dish-tag{background:rgba(255,255,255,.1);padding:6px 14px;border-radius:16px}
.cta-button{width:100%;background:#FF6B5A;border:none;padding:18px;border-radius:16px;font-size:18px;font-weight:700;color:#fff;cursor:pointer}
.side-actions{position:absolute;right:16px;bottom:160px;display:flex;flex-direction:column;gap:16px}
.action-btn{background:rgba(255,255,255,.15);border:none;color:#fff;padding:12px;border-radius:50%;cursor:pointer}
.action-btn.active{background:rgba(255,107,90,.3);color:#FF6B5A}
.search-modal,.detail-modal{position:fixed;inset:0;background:#000;z-index:100;display:none}
.search-modal.active,.detail-modal.active{display:block}
.close-btn{background:#333;border:none;color:#fff;padding:10px;border-radius:10px}
</style>
</head>

<body>
<div class="app-container">

  <div class="header">
    <div class="logo">BITES CLUB <span class="logo-accent"></span></div>
  </div>

  <div class="video-container">
    <img id="videoImage" class="video-background">
    
    <div class="restaurant-overlay">
      <div id="restaurantName" class="restaurant-name"></div>
      <div id="caption"></div>
      <div id="dishes" class="dishes-list"></div>
      <button class="cta-button" onclick="book()">Book a Table</button>
    </div>

    <div class="side-actions">
      <button id="likeBtn" class="action-btn">❤️</button>
      <button id="saveBtn" class="action-btn">🔖</button>
    </div>
  </div>

  <!-- Search -->
  <div id="searchModal" class="search-modal">
    <input placeholder="Search..." style="width:80%;padding:14px;margin:20px">
    <button class="close-btn" onclick="toggleSearch()">Close</button>
  </div>

  <!-- Detail -->
  <div id="detailModal" class="detail-modal">
    <button class="close-btn" onclick="toggleDetail()">Close</button>
    <h1 id="detailTitle"></h1>
  </div>

</div>

<script>
const videos = [
 {
  id:1,
  videoUrl:"https://images.unsplash.com/photo-1567620905732-2d1ec7ab7445?w=1200",
  caption:"Best dumplings in Dublin",
  dishes:["Dumplings","Bao","Char Siu"],
  bookingUrl:"https://opentable.com",
  restaurant:{name:"Hang Dai"}
 },
 {
  id:2,
  videoUrl:"https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=1200",
  caption:"Wood fired pizza",
  dishes:["Pizza","Burrata"],
  bookingUrl:"https://resy.com",
  restaurant:{name:"Fire Restaurant"}
 }
];

let index=0;
let liked=new Set();
let saved=new Set();

const img=document.getElementById("videoImage");
const nameEl=document.getElementById("restaurantName");
const captionEl=document.getElementById("caption");
const dishesEl=document.getElementById("dishes");

function render(){
 const v=videos[index];
 img.src=v.videoUrl;
 nameEl.textContent=v.restaurant.name;
 captionEl.textContent=v.caption;
 dishesEl.innerHTML=v.dishes.map(d=>`<span class="dish-tag">${d}</span>`).join("");
}

function book(){
 window.open(videos[index].bookingUrl,"_blank");
}

document.getElementById("likeBtn").onclick=()=>{
 const id=videos[index].id;
 liked.has(id)?liked.delete(id):liked.add(id);
 document.getElementById("likeBtn").classList.toggle("active");
}

document.getElementById("saveBtn").onclick=()=>{
 const id=videos[index].id;
 saved.has(id)?saved.delete(id):saved.add(id);
 document.getElementById("saveBtn").classList.toggle("active");
}

// swipe
let startY=0;
window.addEventListener("touchstart",e=>startY=e.touches[0].clientY);
window.addEventListener("touchend",e=>{
 let diff=startY-e.changedTouches[0].clientY;
 if(diff>50 && index<videos.length-1) index++;
 if(diff<-50 && index>0) index--;
 render();
});

// modals
function toggleSearch(){
 document.getElementById("searchModal").classList.toggle("active");
}
function toggleDetail(){
 document.getElementById("detailModal").classList.toggle("active");
 document.getElementById("detailTitle").textContent=videos[index].restaurant.name;
}

nameEl.onclick=toggleDetail;

render();
</script>
</body>
</html>
