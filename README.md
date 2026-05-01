<!DOCTYPE html>  <html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Movie Booking 🎬</title>  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>  <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>  <style>  
body {  
  margin: 0;  
  font-family: 'Segoe UI', sans-serif;  
  background: #0f0f0f;  
  color: #fff;  
}  
  
.container {  
  width: 95%;  
  max-width: 420px;  
  margin: auto;  
  padding: 15px;  
}  
  
/* HEADER */  
.header {  
  background: #111;  
  padding: 15px;  
  border-radius: 10px;  
  margin-bottom: 10px;  
}  
  
.header h2 {  
  margin: 0;  
  font-size: 18px;  
}  
  
.sub {  
  font-size: 12px;  
  opacity: 0.7;  
}  
  
/* THEATRE SWITCH */  
.switch {  
  display: flex;  
  gap: 10px;  
  margin-bottom: 10px;  
}  
  
.switch button {  
  flex: 1;  
  padding: 8px;  
  border-radius: 8px;  
  border: none;  
  background: #222;  
  color: white;  
}  
  
/* SCREEN */  
.screen {  
  text-align: center;  
  margin: 15px 0;  
  padding: 6px;  
  background: #222;  
  border-radius: 6px;  
  font-size: 11px;  
}  
  
/* SEATS */  
.seats {  
  display: grid;  
  grid-template-columns: repeat(5,1fr);  
  gap: 8px;  
}  
  
.seat {  
  padding: 10px;  
  background: #2a2a2a;  
  border-radius: 6px;  
  font-size: 12px;  
  text-align: center;  
  cursor: pointer;  
}  
  
.selected {  
  background: gold;  
  color: black;  
}  
  
/* BUTTON */  
button.main {  
  width: 100%;  
  padding: 14px;  
  margin-top: 15px;  
  border: none;  
  border-radius: 10px;  
  background: gold;  
  font-weight: bold;  
  cursor: pointer;  
}  
  
/* TICKET */  
.ticket {  
  background: #111;  
  border-radius: 12px;  
  padding: 20px;  
  border: 1px dashed gold;  
  margin-top: 15px;  
}  
  
.row {  
  display: flex;  
  justify-content: space-between;  
  margin: 6px 0;  
}  
  
#qrcode {  
  text-align: center;  
  margin-top: 15px;  
}  
</style>  </head>  <body>  <div class="container">  <!-- THEATRE SWITCH -->  <div class="switch">  
  <button onclick="setTheatre('sterling')">Sterling</button>  
  <button onclick="setTheatre('metro')">Metro</button>  
</div>  <!-- HEADER -->  <div class="header">  
  <h2>Bhoot Bangla 👻</h2>  
  <div class="sub" id="theatreName">Sterling Cinema, Fort • Screen 1</div>  
  <div class="sub">Weekday • 4:15 PM</div>  
</div>  <div class="screen">SCREEN THIS WAY</div>  <!-- SEATS -->  <div class="seats" id="seats"></div>  <button class="main" onclick="confirmSeats()">Confirm Seats</button>
<button class="main" onclick="openMaps()">📍 Open Location</button>

<!-- FINAL -->  <div id="final" style="display:none;">    <div class="ticket" id="ticket">  
    <div class="row"><span>Name</span><span>Batool</span></div>  
    <div class="row"><span>With</span><span>Yusuf</span></div>  
    <div class="row"><span>Movie</span><span>Bhoot Bangla</span></div>  
    <div class="row"><span>Theatre</span><span id="ticketTheatre"></span></div>  
    <div class="row"><span>Location</span><span id="ticketLocation"></span></div>  
    <div class="row"><span>Time</span><span>4:15 PM</span></div>  
    <div class="row"><span>Seats</span><span id="seatDisplay"></span></div>  <div id="qrcode"></div>

  </div>  <button class="main" onclick="downloadTicket()">Download Ticket</button>

</div>  </div>  <script>  
let theatre = "sterling";  
let rows = ["A","B","C"];  
let selectedSeats = [];  
let seatsContainer = document.getElementById("seats");  
  
// GENERATE SEATS  
rows.forEach(r=>{  
  for(let i=1;i<=5;i++){  
    let label = r+i;  
    let seat = document.createElement("div");  
    seat.className="seat";  
    seat.innerText=label;  
  
    if(label==="B2" || label==="B3"){  
      seat.classList.add("selected");  
      selectedSeats.push(label);  
    }  
  
    seat.onclick=()=>{  
      seat.classList.toggle("selected");  
  
      if(selectedSeats.includes(label)){  
        selectedSeats = selectedSeats.filter(s=>s!==label);  
      } else {  
        selectedSeats.push(label);  
      }  
    }  
  
    seatsContainer.appendChild(seat);  
  }  
});  
  
// THEATRE SWITCH  
function setTheatre(t){  
  theatre = t;  
  
  if(t==="sterling"){  
    document.getElementById("theatreName").innerText =  
      "Sterling Cinema, Fort • Screen 1";  
  }  
  
  if(t==="metro"){  
    document.getElementById("theatreName").innerText =  
      "Metro INOX, Marine Lines • Screen 2";  
  }  
}  
  
// CONFIRM  
function confirmSeats(){  
  if(selectedSeats.length===0){  
    alert("Select seats");  
    return;  
  }  
  
  document.getElementById("final").style.display="block";  
  
  let theatreName="", location="";  
  
  if(theatre==="sterling"){  
    theatreName="Sterling Cinema";  
    location="Fort";  
  }  
  
  if(theatre==="metro"){  
    theatreName="Metro INOX";  
    location="Marine Lines";  
  }  
  
  document.getElementById("ticketTheatre").innerText = theatreName;  
  document.getElementById("ticketLocation").innerText = location;  
  document.getElementById("seatDisplay").innerText = selectedSeats.join(", ");  
  
  new QRCode(document.getElementById("qrcode"), {  
    text: `Yusuf & Batool | Bhoot Bangla | ${theatreName} | Seats ${selectedSeats.join(", ")}`,  
    width: 120,  
    height: 120  
  });  
}  
  
// DOWNLOAD  
function downloadTicket(){  
  html2canvas(document.getElementById("ticket")).then(canvas=>{  
    let link = document.createElement("a");  
    link.download="ticket.png";  
    link.href=canvas.toDataURL();  
    link.click();  
  });  
}  
  
// MAPS  
function openMaps(){  
  if(theatre==="sterling"){  
    window.open("https://maps.google.com/?q=Sterling+Cinema+Fort+Mumbai");  
  } else {  
    window.open("https://maps.google.com/?q=Metro+INOX+Marine+Lines+Mumbai");  
  }  
}  
</script>  </body>  
</html> 
