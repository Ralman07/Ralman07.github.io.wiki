Welcome to the Ralman07.github.io wiki!
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Инвестор</title>
  <link rel="stylesheet" href="style.css">
 <style>
   .round {
    border-radius: 50%;
   }
  </style>
</head>
<body>
  <header class="header">
    <h2 class="header__title">Привет,<br>инвестор!</h2>
  </header>
<ul class="main-ul">
 

 <li><a href="https://quote.rbc.ru"><span>Новости инвестиций</span></a></li>
 <li><a href="https://school.moex.com/put-investora/module/6/6"><span>Финграммотность</span></a></li>
 <li><a href="https://finova.ru/knigi-pro-investitsii-dlya-novichkov"><span>Книги по инвестициям</span></a></li>
 <li><a href="https://calcus.ru"><span>Калькулятор инвестора</span></a></li>
</ul>
  <article class="article article_whitebg article_first">
    <div align="center"><h2 class="white">Сайты инвестора</h2>
<div class="image">
<div align="center"><div class="text-block"><table width="100"> 
 <tr>
   <th><h3 style="color:black">Tradernet.kz</h3></th>
   <th><h3 style="color:black">Tradernet.global</h3></th>
   <th><h3 style="color:black">Freedom24.kz</h3></th>
   <th><h3 style="color:black">Binance</h3></th>
</tr>
<tr>
<td><a href="https://tradernet.kz"><img src="https://play-lh.googleusercontent.com/1o7zCw9FJtMJ7wBioNeYN3u_FF9-gIWzhegeUDDQcbUR8MuWdRGc_Uc5d2fDNuv8Iw" title="Tradernet.KZ" alt="Tradernet.KZ" class="round" width="250" height="240"></a><br>
</td>
<td><a href="https://tradernet.global"><img src="https://is4-ssl.mzstatic.com/image/thumb/Purple126/v4/ca/2f/68/ca2f6876-bff2-9d1b-a0ea-66b27dc614cf/source/256x256bb.jpg" title="Tradernet.Global" alt="Tradernet.Global" class="round" width="250" height="240"></a><br></td>
<td><a href="https://freedom24.kz"><img src="https://play-lh.googleusercontent.com/ycV5PNarlHOBFlKpS-xIiI65vCv-4ewWbhTPcGfIi2mKgojJpGMqjzWNJZYLteNMdOMm" title="Freedom 24" alt="Freedom 24" class="round" width="250" height="240"><br></td>
<td><a href="https://binance.com"><img src="https://public.bnbstatic.com/20190405/eb2349c3-b2f8-4a93-a286-8f86a62ea9d8.png" title="Binance.com" alt="Binance.com" class="round" width="250" height="240"><br></td>
</tr></div>
</table>
    <p class="white"><i>Опирайтесь не на беспочвенные мечтания, а на здравый смысл <br>и придерживайтесь хорошего плана!</i></p></div>
<div align="center"><div class="text-block"><table width="100"> 
<tr>
<td> <a href="https://www.whatsapp.com"><img src="https://play-lh.googleusercontent.com/bYtqbOcTYOlgc6gqZ2rwb8lptHuwlNE75zYJu6Bn076-hTmvd96HH-6v7S0YUAAJXoJN" title="WhatsApp" alt="WhatsApp" class="round" width="60" height="50"></a><br></a></li></td>
<td><a href="https://www.vk.com"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f3/VK_Compact_Logo_%282021-present%29.svg/800px-VK_Compact_Logo_%282021-present%29.svg.png" title="Вконтакте" alt="Вконтакте" class="round" width="60" height="50"></a><br></a></li></td>
<td><a href="https://web.telegram.org"><img src="https://web.telegram.org/img/logo_share.png" title="Telegram" alt="Telegram" class="round" width="60" height="50"></a><br></a></li></td>
<td><a href="https://www.instagram.com"><img src="https://play-lh.googleusercontent.com/h9jWMwqb-h9hjP4THqrJ50eIwPekjv7QPmTpA85gFQ10PjV02CoGAcYLLptqd19Sa1iJ" title="Instagram" alt="Instagram" class="round" width="60" height="50"></a><br></a></li></td>
</tr>
</table>
 </article>


</body>
</html>

@import url("https://fonts.googleapis.com/css?family=Montserrat:700,900&subset=cyrillic");
@import url('https://fonts.googleapis.com/css?family=Open+Sans:300,300i,400,400i,700,700i&subset=cyrillic');

@keyframes header_anim {
  from {
    transform: translateX(-120%);
  }
  to {
    transform: translateX(0);
  }
}

body {
  margin: 0;
  padding: 0;
}

h1 {
  position: relative;
  font-family: "Montserrat", sans-serif;
  font-size: 8em;
  font-weight: 700;
}

h2 {
  position: relative;
  font-family: "Montserrat", sans-serif;
  font-size: 5em;
  font-weight: 700;
}

p {
  position: relative;
  font-family: 'Open Sans', sans-serif;
  font-size: 2em;
  font-weight: 300;
}

.header {
  display: flex;
  min-height: 100vh;
  padding: 8px 50px;
  background-color: #02f;
  background-image: url("https://kenest.com/wp-content/uploads/2020/09/invest.png");
  background-repeat: no-repeat;
  background-position: center center;
  background-size: cover;
}

.header__title {
  transform: translateX(0);
  animation-name: header_anim;
  animation-duration: 1s;
  animation-timing-function: cubic-bezier(0.68, -0.55, 0.265, 1.55);
  text-transform: uppercase;
  color: #fff;
  align-self: center;
}

.article {
  position: relative;
  min-height: 100vh;
  padding: 8px 50px;
}

.article_whitebg::before,
.article_bluebg::before {
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
  content:'';
}

.article_whitebg::before {
  background: rgba(255, 255, 255, 0.5);
}

.article_bluebg::before {
  background: rgba(0, 34, 255, 0.5);
}

.article_first,
.article_second {
  background-repeat: no-repeat;
  background-position: center center;
  background-size: cover;
}
.image {
    position: relative;
    width: 100%; /* для IE 6 */
    }
.article_first {
  background-image: url("https://kartinkin.net/uploads/posts/2021-04/thumbs/1617309126_6-p-sero-chernii-fon-6.jpg"); 
}


.article_second {
  background-image: url("file:///C:/Users/%D0%B0%D0%B4%D0%BC%D0%B8%D0%BD/Desktop/%D0%9A%D1%83%D1%80%D1%81/second_bg.jpg");
}

.form {
  position: relative;
  width: 500px;
  margin: 0 auto;
  text-align: center;
}

.form_input,
.form_textarea {
  display: block;
  box-sizing: border-box;
  width: 100%;
  margin-bottom: 16px;
  padding: 8px 16px;
  transition: transform 0.3s ease-out;
  color: #02f;
  border: none;
  border-radius: 8px;
  outline: none;
  background-color: #fff;
  font-family: 'Open Sans', sans-serif;
  font-size: 1.5em;
  font-weight: 300;
}

.form_input::-webkit-input-placeholder,
.form_textarea::-webkit-input-placeholder {
  opacity: 0.6;
  color: #02f;
}

.form_input:focus,
.form_textarea:focus {
  transition: transform 0.3s ease-out;
  transform: scale(1.02, 1.02);
}

.form_textarea {
  resize: none;
}

.form_button {
  display: inline-block;
  padding: 12px 32px;
  transition: all 0.3s ease-out;
  text-transform: uppercase;
  color: #fff;
  border: none;
  border-radius: 8px;
  outline: none;
  background-color: #02f;
  background-clip: border-box;
  font-family: 'Montserrat', sans-serif;
  font-size: 1.5em;
  font-weight: 700;
}

.form_button:hover {
  transition: all 0.3s ease-out;
  transform: scale(1.02, 1.02);
  box-shadow: rgba(255, 255, 255, 0.3) 0 0 16px 2px;
}

.black {
  color: #000;
}

.white {
  color: #fff;
}
	
ol, ul { list-style: none; }
.main-ul li {
 float:left;
 position:relative;
 width:25%;
 text-align:center;
 }
.main-ul li a {
 display:block;
 padding-bottom:20px;
 padding-right:10px;
 padding-top:10px;
 padding-left:10px;
 text-decoration:none;
 position: relative;
 z-index: 100;
 background-color: rgba(164, 164, 164, 0.2);
 -webkit-transition: all 1s;
 -moz-transition: all 1s;
 -o-transition: all 1s;
 transition: all 1s;
 }
.main-ul li a span{
 display:block;
 padding-top:10px;
 font-weight:700;
 font-size: 20px;
 color: rgba(120, 120, 120, 0.9);
 text-transform:uppercase;
 font-family: 'Kotta One', serif;
 }
.main-ul li:hover span{
 color: #fff;
}
.main-ul li:nth-child(1):hover a{
 background-color: rgba(175,54,55,0.8);
 -moz-transform: rotate(-3deg);
 -webkit-transform: rotate(-3deg);
 -o-transform: rotate(-3deg);
 transform: rotate(-3deg);
}
.main-ul li:nth-child(2):hover a{
 background-color: rgba(199, 204, 73, 0.8);
 -moz-transform: rotate(-3deg);
 -webkit-transform: rotate(-3deg);
 -o-transform: rotate(-3deg);
 transform: rotate(-3deg);
}
.main-ul li:nth-child(3):hover a{
 background-color: rgba(213, 135, 11, 0.8);
 -moz-transform: rotate(3deg);
 -webkit-transform: rotate(3deg);
 -o-transform: rotate(3deg);
 transform: rotate(3deg);
}
.main-ul li:nth-child(4):hover a{
 background-color: rgba(51, 143, 144, 0.8);
 -moz-transform: rotate(3deg);
 -webkit-transform: rotate(3deg);
 -o-transform: rotate(3deg);
 transform: rotate(3deg);
}
.main-ul li:nth-child(5):hover a{
 background-color: rgba(117,18,98,0.8);
 -moz-transform: rotate(-3deg);
 -webkit-transform: rotate(-3deg);
 -o-transform: rotate(-3deg);
 transform: rotate(-3deg);
}
.main-ul li:nth-child(6):hover a{
 background-color: rgba(33, 136, 215, 0.8);
 -moz-transform: rotate(-3deg);
 -webkit-transform: rotate(-3deg);
 -o-transform: rotate(-3deg);
 transform: rotate(-3deg);
}
.main-ul li:nth-child(7):hover a{
 background-color: rgba(109, 109, 109, 0.8);
 -moz-transform: rotate(3deg);
 -webkit-transform: rotate(3deg);
 -o-transform: rotate(3deg);
 transform: rotate(3deg);
}
.main-ul li:nth-child(8):hover a{
 background-color: rgba(152, 120, 92, 0.8);
 -moz-transform: rotate(3deg);
 -webkit-transform: rotate(3deg);
 -o-transform: rotate(3deg);
 transform: rotate(3deg);
}

/* Bordered form */
form {
    border: 3px solid #f1f1f1;
}

/* Full-width inputs */
input[type=text], input[type=password] {
    width: 100%;
    padding: 12px 20px;
    margin: 8px 0;
    display: inline-block;
    border: 1px solid #ccc;
    box-sizing: border-box;
}

/* Set a style for all buttons */
button {
    background-color: #4CAF50;
    color: white;
    padding: 14px 20px;
    margin: 8px 0;
    border: none;
    cursor: pointer;
    width: 100%;
}

/* Add a hover effect for buttons */
button:hover {
    opacity: 0.8;
}

/* Extra style for the cancel button (red) */
.cancelbtn {
    width: auto;
    padding: 10px 18px;
    background-color: #f44336;
}

/* Center the avatar image inside this container */
.imgcontainer {
    text-align: center;
    margin: 24px 0 12px 0;
}

/* Avatar image */
img.avatar {
    width: 40%;
    border-radius: 50%;
}

/* Add padding to containers */
.container {
    padding: 16px;
}

/* The "Forgot password" text */
span.psw {
    float: right;
    padding-top: 16px;
}

/* Change styles for span and cancel button on extra small screens */
@media screen and (max-width: 300px) {
    span.psw {
        display: block;
        float: none;
    }
    .cancelbtn {
        width: 100%;
    }
}
