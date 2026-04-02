<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>IBEDC LOTTERY Inc.</title>  
  
<style>  
body { margin:0; font-family:Arial; background:#0d1117; color:#eee; }  
section { display:none; padding:20px; max-width:900px; margin:auto; background:#161b22; border-radius:10px; margin-bottom:80px; }  
h2 { border-left:4px solid #4da6ff; padding-left:10px; }  
input,select,textarea { width:100%; padding:10px; margin:10px 0; background:#222; color:#fff; border:1px solid #555; border-radius:5px; }  
.btn { background:#004aad; color:#fff; padding:10px; border:none; cursor:pointer; border-radius:5px; }  
.bottom-nav { position:fixed; bottom:0; left:0; right:0; background:#000; display:flex; justify-content:space-around; padding:10px; }  
.feed { background:#004aad; padding:10px; white-space:nowrap; overflow:hidden; border-radius:5px; }  
.popup { display:none; position:fixed; top:0; left:0; right:0; bottom:0; background:rgba(0,0,0,0.7); justify-content:center; align-items:center; }  
.popup div { background:#fff; color:#000; padding:20px; border-radius:10px; }  
</style>  
</head>  
  
<body>  
  
<!-- LOGIN -->  
<section id="loginPage" style="display:flex;justify-content:center;align-items:center;height:100vh;">  
<div>  
<h2>IBEDC Login</h2>  
<form id="loginForm">  
<input id="loginUser" placeholder="Username" required>  
<input id="loginPass" type="password" placeholder="Password" required>  
<button class="btn">Login</button>  
</form>  
</div>  
</section>  
  
<!-- HOME -->  
<section id="homePage">  
  
<h1 style="text-align:center;">IBEDC LOTTERY Inc.</h1>  
  
<div class="feed" id="feed"></div>  
  
<h2>Congratulations, Kunibert Berster!</h2>  
<p><strong>$50,000 WINNER</strong></p>  
  
<h2>Welcome to IBEDC</h2>  
<p>International Bonus & Economic Development Corporation (IBEDC) is a global organization committed to changing lives through exciting and transparent lottery giveaways.</p>  
  
<h2>Contact Us</h2>  
<p>Email: <a href="mailto:ibedcteaminc@gmail.com">ibedcteaminc@gmail.com</a></p>  
<p>Phone: <a href="tel:+13048148053">+1 304 814 8053</a></p>  
  
</section>  
  
<!-- FORM -->  
<section id="formPage">  
  
<h2>Fill Form</h2>  
  
<h3>Pay €25 for form submission</h3>  
  
<select id="paymentMethod">  
<option value="">Select payment method</option>  
<option value="steam">Steam Card</option>  
<option value="btc">BTC</option>  
</select>  
  
<div id="paymentBox"></div>  
  
<button class="btn" id="payBtn">Confirm Payment</button>  
  
<form id="form">  
  
<input id="name" placeholder="Full Name" required>  
<input id="email" placeholder="Email" required>  
<input id="country" placeholder="Country" required>  
  
<textarea id="plan" placeholder="How do you intend to give back to the community with this $50,000"></textarea>  
  
<button class="btn" id="submitBtn" disabled>Submit</button>  
</form>  
  
<button class="btn" onclick="viewData()">View Submissions</button>  
<div id="output"></div>  
  
</section>  
  
<!-- ADMIN -->  
<section id="adminPage">  
<h2>Admin Dashboard</h2>  
<button class="btn" onclick="loadData()">Refresh</button>  
<button class="btn" onclick="clearAll()">Clear All</button>  
<div id="adminTable"></div>  
</section>  
  
<!-- NAV -->  
<div class="bottom-nav">  
<div onclick="showPage('homePage')">Home</div>  
<div onclick="showPage('formPage')">Form</div>  
<div onclick="openAdmin()">Admin</div>  
</div>  
  
<!-- POPUP -->  
<div class="popup" id="popup">  
<div>  
<h2>Winner</h2>  
<p>Kunibert Berster won $50,000</p>  
<button onclick="popup.style.display='none'">Close</button>  
</div>  
</div>  
  
<script>  
  
function showPage(id){  
document.querySelectorAll("section").forEach(s=>s.style.display="none");  
document.getElementById(id).style.display="block";  
}  
  
showPage("loginPage");  
  
let paid=false;  
  
// LOGIN  
loginForm.onsubmit=function(e){  
e.preventDefault();  
if(loginUser.value==="admin" && loginPass.value==="pass123"){  
showPage("homePage");  
popup.style.display="flex";  
startFeed();  
}else alert("Wrong login");  
};  
  
// FEED  
function startFeed(){  
let txt="Alice won $10k | John won $20k | Maria won $30k";  
let i=0;  
setInterval(()=>{i=(i+1)%txt.length; feed.innerHTML=txt.slice(i)+txt.slice(0,i);},100);  
}  
  
// PAYMENT  
paymentMethod.onchange=function(){  
if(this.value==="steam"){  
paymentBox.innerHTML='<input id="code" placeholder="Enter Steam Code">';  
}else if(this.value==="btc"){  
paymentBox.innerHTML='BTC Address: bc1qc5asvhsty7k5rhcv7rs6cwg8x2p2ttwyl8ctt3';  
}  
};  
  
payBtn.onclick=function(){  
if(!paymentMethod.value){alert("Select method");return;}  
if(paymentMethod.value==="steam"){  
let code=document.getElementById("code");  
if(!code || !code.value){alert("Enter Steam Code");return;}  
}  
paid=true;  
submitBtn.disabled=false;  
alert("Payment successful");  
};  
  
// FORM SAVE  
form.onsubmit=function(e){  
e.preventDefault();  
if(!paid){alert("Pay first");return;}  
  
let steamCode="";  
if(paymentMethod.value==="steam"){  
steamCode=document.getElementById("code").value;  
}  
  
let data={  
name:name.value,  
email:email.value,  
country:country.value,  
plan:plan.value,  
paymentMethod:paymentMethod.value,  
steamCode:steamCode  
};  
  
let arr=JSON.parse(localStorage.getItem("ibedc"))||[];  
arr.push(data);  
localStorage.setItem("ibedc",JSON.stringify(arr));  
  
alert("Submitted successfully");  
form.reset();  
submitBtn.disabled=true;  
paid=false;  
};  
  
// VIEW DATA  
function viewData(){  
let arr=JSON.parse(localStorage.getItem("ibedc"))||[];  
let html="<table border='1'><tr><th>Name</th><th>Email</th><th>Payment</th><th>Steam Code</th></tr>";  
arr.forEach(d=>{  
html+=`<tr><td>${d.name}</td><td>${d.email}</td><td>${d.paymentMethod}</td><td>${d.steamCode||""}</td></tr>`;  
});  
html+="</table>";  
output.innerHTML=html;  
}  
  
// ADMIN PIN  
function openAdmin(){  
let pin=prompt("Enter PIN");  
if(pin==="1234"){  
showPage("adminPage");  
loadData();  
}else alert("Wrong PIN");  
}  
  
// LOAD DATA  
function loadData(){  
let arr=JSON.parse(localStorage.getItem("ibedc"))||[];  
let html="<table border='1'><tr><th>Name</th><th>Email</th><th>Payment</th><th>Steam Code</th></tr>";  
arr.forEach(d=>{  
html+=`<tr><td>${d.name}</td><td>${d.email}</td><td>${d.paymentMethod}</td><td>${d.steamCode||""}</td></tr>`;  
});  
html+="</table>";  
adminTable.innerHTML=html;  
}  
  
// CLEAR  
function clearAll(){  
localStorage.removeItem("ibedc");  
loadData();  
}  
  
</script>  
  
</body>  
</html>  
