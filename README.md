<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MIRAJ HACKZ OSINT</title>

<style>
body{
    background:black;
    color:#00ffcc;
    font-family:Arial;
    text-align:center;
    margin:0;
}

header{
    background:#00ffcc;
    color:black;
    padding:20px;
    font-size:30px;
    font-weight:bold;
}

.container{
    padding:30px;
}

.box{
    border:1px solid #00ffcc;
    margin:20px;
    padding:20px;
    border-radius:10px;
    background:#0a0a0a;
}

input{
    padding:12px;
    width:250px;
    margin:10px;
    border:none;
    border-radius:5px;
}

button{
    padding:12px 20px;
    background:#00ffcc;
    border:none;
    font-weight:bold;
    cursor:pointer;
    margin:5px;
}

a{
    color:#00ffcc;
    text-decoration:none;
}

footer{
    background:#111;
    padding:15px;
    margin-top:20px;
}
</style>
</head>

<body>

<header>
MIRAJ HACKZ OSINT TOOLKIT
</header>

<div class="container">

<div class="box">
<h2>Phone Number Lookup</h2>
<input type="text" id="number" placeholder="Enter Phone Number">
<br>
<button onclick="phoneLookup()">Search</button>
<p id="phoneResult"></p>
</div>

<div class="box">
<h2>IP Address Lookup</h2>
<input type="text" id="ip" placeholder="Enter IP Address">
<br>
<button onclick="ipLookup()">Search</button>
<p id="ipResult"></p>
</div>

<div class="box">
<h2>Email Lookup</h2>
<input type="text" id="email" placeholder="Enter Email">
<br>
<button onclick="emailLookup()">Search</button>
<p id="emailResult"></p>
</div>

<div class="box">
<h2>Username Search</h2>
<input type="text" id="username" placeholder="Enter Username">
<br>
<button onclick="usernameLookup()">Search</button>
<p id="userResult"></p>
</div>

<div class="box">
<h2>Quick OSINT Tools</h2>
<p>
<a href="https://www.truecaller.com/">Truecaller</a> |
<a href="https://ipinfo.io/">IP Info</a> |
<a href="https://haveibeenpwned.com/">HaveIBeenPwned</a> |
<a href="https://whatsmyname.app/">Username Search</a>
</p>
</div>

</div>

<footer>
© 2026 MIRAJ HACKZ OSINT
</footer>

<script>
function phoneLookup(){
    var num = document.getElementById("number").value;
    document.getElementById("phoneResult").innerHTML =
    "Searching info for: " + num +
    "<br>Country: India" +
    "<br>Carrier: Airtel/Jio/Vodafone" +
    "<br>Line Type: Mobile";
}

function ipLookup(){
    var ip = document.getElementById("ip").value;
    document.getElementById("ipResult").innerHTML =
    "IP Address: " + ip +
    "<br>Location: Unknown" +
    "<br>ISP: Unknown";
}

function emailLookup(){
    var email = document.getElementById("email").value;
    document.getElementById("emailResult").innerHTML =
    "Checking breaches for: " + email;
}

function usernameLookup(){
    var user = document.getElementById("username").value;
    document.getElementById("userResult").innerHTML =
    "Searching username: " + user +
    "<br><a href='https://www.instagram.com/" + user + "' target='_blank'>Instagram</a>" +
    "<br><a href='https://github.com/" + user + "' target='_blank'>GitHub</a>" +
    "<br><a href='https://t.me/" + user + "' target='_blank'>Telegram</a>";
}
</script>

</body>
</html>
