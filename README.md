<!DOCTYPE html>  <html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Anime App (Safe)</title>  <style>  
body{  
  margin:0;  
  font-family:'Segoe UI';  
  background:#020617;  
  color:white;  
}  
  
/* HEADER */  
header{  
  position:fixed;  
  top:0;  
  width:100%;  
  background:#0f172a;  
  text-align:center;  
  padding:15px;  
  font-size:20px;  
  z-index:1000;  
}  
  
/* SEARCH */  
.search-box{  
  margin-top:70px;  
  padding:10px;  
  text-align:center;  
}  
  
.search-box input{  
  width:90%;  
  padding:10px;  
  border-radius:10px;  
  border:none;  
}  
  
/* GRID */  
.grid{  
  display:grid;  
  grid-template-columns:repeat(2,1fr);  
  gap:15px;  
  padding:15px;  
}  
  
.card{  
  background:#0f172a;  
  border-radius:15px;  
  overflow:hidden;  
  box-shadow:0 0 10px #000;  
}  
  
.card img{  
  width:100%;  
  height:200px;  
  object-fit:cover;  
}  
  
.card h4{  
  padding:8px;  
  text-align:center;  
  font-size:14px;  
}  
  
/* MODAL */  
.modal{  
  position:fixed;  
  top:0;  
  left:0;  
  width:100%;  
  height:100%;  
  background:#020617;  
  display:none;  
  z-index:2000;  
  overflow:auto;  
}  
  
.modal img{ width:100%; }  
  
.modal-content{ padding:15px; }  
  
button{  
  padding:10px;  
  margin:5px;  
  border:none;  
  border-radius:8px;  
  background:red;  
  color:white;  
}  
  
/* NAV */  
.nav{  
  position:fixed;  
  bottom:0;  
  width:100%;  
  background:#0f172a;  
  display:flex;  
  justify-content:space-around;  
  padding:10px;  
}  
  
.nav button{  
  background:none;  
  color:white;  
  font-size:18px;  
}  
  
/* LOADER */  
.loader{  
  text-align:center;  
  padding:30px;  
}  
</style>  </head>  <body>  <header>🎌 Safe Anime App</header>  <div class="search-box">  
  <input id="search" placeholder="Search anime...">  
</div>  <div class="grid" id="grid"></div>  <div class="modal" id="modal">  
  <div id="modalContent"></div>  
</div>  <div class="nav">  
  <button onclick="home()">🏠</button>  
  <button onclick="showFavorites()">❤️</button>  
  <button onclick="topAnime()">🔥</button>  
</div>  <script>  
const API="https://api.jikan.moe/v4/anime?q=";  
  
const grid=document.getElementById("grid");  
const search=document.getElementById("search");  
const modal=document.getElementById("modal");  
const modalContent=document.getElementById("modalContent");  
  
let favorites=JSON.parse(localStorage.getItem("favorites"))||[];  
let currentList=[];  
  
/* FETCH */  
async function fetchAnime(query="anime"){  
  grid.innerHTML="<div class='loader'>Loading...</div>";  
  
  try{  
    const res=await fetch(API+query);  
    const data=await res.json();  
  
    // 🔒 FILTER 18+ HERE  
    currentList = data.data.filter(a=>{  
      const title = (a.title || "").toLowerCase();  
      const rating = a.rating || "";  
  
      return (  
        rating !== "Rx - Hentai" &&  
        rating !== "R+ - Mild Nudity" &&  
        !title.includes("hentai") &&  
        !title.includes("ecchi") &&  
        !title.includes("adult")  
      );  
    });  
  
    render(currentList);  
  
  }catch{  
    grid.innerHTML="Error loading";  
  }  
}  
  
/* RENDER */  
function render(list){  
  grid.innerHTML="";  
  
  if(list.length===0){  
    grid.innerHTML="<div class='loader'>🔒 No safe anime found</div>";  
    return;  
  }  
  
  list.forEach(a=>{  
    const card=document.createElement("div");  
    card.className="card";  
  
    card.innerHTML=`  
      <img src="${a.images.jpg.image_url}">  
      <h4>${a.title}</h4>  
    `;  
  
    card.onclick=()=>details(a);  
    grid.appendChild(card);  
  });  
}  
  
/* DETAILS */  
function details(a){  
  const isFav=favorites.includes(a.mal_id);  
  
  modal.style.display="block";  
  
  modalContent.innerHTML=`  
    <img src="${a.images.jpg.image_url}">  
    <div class="modal-content">  
      <h2>${a.title}</h2>  
      <p>⭐ ${a.score||"N/A"}</p>  
      <p>${a.synopsis||"No description"}</p>  
  
      <button onclick="toggleFav(${a.mal_id})">  
        ${isFav?"💔 Remove":"❤️ Favorite"}  
      </button>  
  
      <button onclick="play('${a.trailer?.embed_url||""}')">  
        🎬 Trailer  
      </button>  
  
      <button onclick="closeModal()">⬅ Back</button>  
    </div>  
  `;  
}  
  
/* FAVORITES */  
function toggleFav(id){  
  if(favorites.includes(id)){  
    favorites=favorites.filter(f=>f!==id);  
  }else{  
    favorites.push(id);  
  }  
  
  localStorage.setItem("favorites",JSON.stringify(favorites));  
  alert("Updated ❤️");  
}  
  
function showFavorites(){  
  const fav=currentList.filter(a=>favorites.includes(a.mal_id));  
  render(fav);  
}  
  
/* TOP */  
function topAnime(){  
  fetchAnime("top");  
}  
  
/* HOME */  
function home(){  
  fetchAnime();  
}  
  
/* TRAILER */  
function play(url){  
  if(!url){  
    alert("No trailer");  
    return;  
  }  
  
  modalContent.innerHTML=`  
    <iframe width="100%" height="300" src="${url}"></iframe>  
    <button onclick="closeModal()">Back</button>  
  `;  
}  
  
/* CLOSE */  
function closeModal(){  
  modal.style.display="none";  
}  
  
/* SEARCH */  
search.oninput=()=>{  
  fetchAnime(search.value);  
};  
  
/* START */  
fetchAnime();  
</script>  </body>  
</html>
