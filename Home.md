<!DOCTYPE html>
<html><head>
		<link rel="shortcut icon" href="./Logo.png">
		<title>ElectricAuto | Home</title>
		<style>
			html{
				-webkit-scroll-behavior:smooth;
				scroll-behavior:smooth;
			}
			body{
				background-color:#000000;
				font-family:Dungeon;
				color:#ffffff;
				cursor:url(./Cursors/Default.png),none;
				overflow-x:hidden;
				zoom:.8;
			}
			img{
				opacity:.3249;
				height:100px;
				transition:.57s;
				cursor:url(./Cursors/Default.png),none;
			}
			img:hover{
				transform:scale(1.075);
				opacity:1;
			}
			a{
				text-decoration:none;
			}
			scrollbar{
				width:5.7px;
			}
			scrollbar-thumb{
				width:100%;
				background:linear-gradient(#000000,purple,darkblue,darkcyan,orange,red,#000000);
			}
			::-webkit-scrollbar{
				width:5.7px;
			}
			::-webkit-scrollbar-thumb{
				width:100%;
				background:linear-gradient(#000000,cyan,darkblue,#b300b3,#000000);
			}
			#scrollIndicator{
				top:5px;
				left:0px;
				z-index:1;
				height:1px;
				width:100%;
				position:fixed;
				background:#09090e;
			}
			#scrollIndicatorThumb{
				height:100%;
				width:00%;
				transition:width .75s;
				background:linear-gradient(90deg,cyan,darkblue,#b300b3);
				animation: change .75s infinite alternate-reverse;
			}
			#allOthers{
				max-height:600px;
				margin-top:35px;
			}
			#topNav{
				width:100%;
				background-color:#000000;
				background-attachment:fixed;
				display:inline-block;
				position:relative;
				opacity:.75;
				top:00px;
				transition:.75s;
			}
			#fullHam{
				width:100%;
			}
			#hamMenu{
				top:-200px;
				width:100%;
				height:00px;
				display:block;
				opacity:0;
				z-index:57;
				position:absolute;
				padding-top:75px;
				pointer-events:all;
				transition:.75s;
				text-align:center;
				justify-content:center;
				cursor:url(./Cursors/Default.png),none;
				background:radial-gradient(rgba(0,0,0,0),rgba(0,0,0,0) 75%,#09090e 75%,#09090e 100%);
			}
			#hamButton{
				top:20px;
				left:20px;
				z-index:57;
				width:75px;
				height:31px;
				transition:.75s;
				cursor:url(./Cursors/Default.png),none;
			}
			#hamButton:hover{
				transform:scale(1.075);
			}
			#line{
				height:1px;
				background:linear-gradient(to right,cyan,darkblue,#b300b3)
			}
			#blank{
				height:9px;
				background:rgba(0,0,0,0);
			}
			#topButton{
				top:500px;
				margin-left:20px;
				z-index:57;
				width:31px;
				height:31px;
				position:fixed;
				transition:.75s;
				border-radius:100px;
				cursor:url(./Cursors/Default.png),none;
			}
			#homeButton{
				top:0;
				padding-left:57px;
				width:100px;
				font-size:75px;
				display:block;
				border-radius:100px;
				background:linear-gradient(90deg,cyan,darkblue,#b300b3);
				-webkit-text-fill-color:transparent;
				-webkit-background-clip:text;
				background-clip:text;
				text-decoration:underline overline;
				text-transform:uppercase;
				font-family:Digital-7 Mono;
				transition:.75s;
				border:none;
			}
			#homeButton:hover{
				transform:scale(1.075);
				border:2px cyan;
			}
			#home{
				background:url(Techno.gif);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				height:600px;
				width:100%;
				z-index:-1;
				margin-top:35px;
				padding-bottom:200px;
				font-size:200px;
				opacity:0.75;
				height:600px;
				transition:.75s;
			}
			#heading{
				margin-top:200px;
				position:absolute;
				text-align:center;
				width:100%;
				z-index:1;
				transition:.75s;
				opacity:1;
				font-family:Century Gothic;
				background:linear-gradient(-7.5deg,#000000,cyan,darkblue,#b300b3,#000000);
				-webkit-text-fill-color:transparent;
				-webkit-background-clip:text;
				background-clip:text;
			}
			.head{
				text-transform:uppercase;
				text-decoration:underline overline;
				font-weight:bold;
				font-size:100px;
				left:300px;
			}
			.content{
				top:100px;
				text-transform:uppercase;
				text-decoration:overline;
				font-size:50px;
			}
			#teslaMain{
				height:700px;
				background:url(TeslaBackground.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				padding-top:250px;
				text-align:center;
				transition:.75s;
			}
			#gmMain{
				height:700px;
				background:url(GeneralBackground.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				padding-top:250px;
				text-align:center;
				transition:.75s;
			}
			#mercedesMain{
				height:700px;
				background:url(MercedesBackground.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				padding-top:250px;
				text-align:center;
				transition:.75s;
			}
			#audiMain{
				height:700px;
				background:url(AudiBackground.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				padding-top:250px;
				text-align:center;
				transition:.75s;
			}
			#teslaDiv{
				background-attachment:fixed;
				width:100%;
				opacity:1;
				font-size:50px;
				font-weight:bold;
				text-transform:uppercase;
				text-shadow:5px #ffffff;
			}
			#teslaHome{
				height:700px;
				background-image:url(TeslaBackground.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				padding-top:250px;
				align-content:center;
				font-size:50px;
				transition:.75s;
			}
			#modelS{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(ModelS.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#modelY{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(ModelY.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#model3{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(Model3.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#modelX{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(ModelX.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#roadster{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(Roadster.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#cyberTruck{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(CyberTruck.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#semi{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(Semi.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#gmDiv{
				background-attachment:fixed;
				width:100%;
				opacity:1;
				font-size:50px;
				font-weight:bold;
				text-transform:uppercase;
				text-shadow:5px #ffffff;
			}
			#gmHome{
				height:700px;
				background-image:url(GeneralBackground.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				padding-top:250px;
				align-content:center;
				font-size:50px;
				transition:.75s;
			}
			#hummerEV{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(HummerEV.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#mercedesHome{
				height:700px;
				background-image:url(MercedesBackground.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				padding-top:250px;
				align-content:center;
				font-size:50px;
				transition:.75s;
			}
			#theEQS{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(TheEQS.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#theEQC{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(TheEQC.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#audiHome{
				height:700px;
				background-image:url(AudiBackground.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				padding-top:250px;
				align-content:center;
				font-size:50px;
				transition:.75s;
			}
			#eTron{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(E-tron.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#eTronSportback{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(E-tronSportback.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			#eTronGT{
				height:700px;
				padding-left:100px;
				padding-top:150px;
				background:url(E-tronGT.png);
				background-attachment:fixed;
				background-position:center;
				background-repeat:no-repeat;
				width:100%;
				opacity:1;
				align-content:left;
				color:#000000;
				transition:.75s;
			}
			@keyframes change {
				from{background-position:0% 50%;}
				to{background-position:100% 50%;}
			}
		</style>
	</head>
	<body onload="homeFunction()">
		<div id="allOthers">
			<div id="mainDiv" style="display: block;">
				<div id="scrollIndicator">
					<div id="scrollIndicatorThumb"></div>
				</div>
				<div id="fullHam">
					<div id="topNav">
						<button id="homeButton" onclick="homeFunction()">
							<div id="hamButton" onclick="showMenu()">
								<div id="line"></div>
								<div id="blank"></div>
								<div id="line"></div>
								<div id="blank"></div>
								<div id="line"></div>
								<div id="blank"></div>
								<div id="line"></div>
							</div>
						</button>
					</div>
				</div>
				<div id="hamMenu">
					<a href="#">
						<img src="./ham/Home.png" alt="HOME" onclick="hideMenu()">
					</a>
					<a href="#teslaMain">
						<img src="./ham/Tesla.png" alt="TESLA" onclick="hideMenu()">
					</a>
					<a href="#gmMain">
						<img src="./ham/GM.png" alt="GM" onclick="hideMenu()">
					</a>
					<a href="#mercedesMain">
						<img src="./ham/Mercedes-Benz.png" alt="MERCEDES_BENZ" onclick="hideMenu()">
					</a>
					<a href="#audiMain">
						<img src="./ham/Audi.png" alt="AUDI" onclick="hideMenu()">
					</a>
				</div>
				<div id="home" onclick="hideMenu()">
					<div id="heading">
						Electric<br>Auto
					</div>
				</div>
				<div id="teslaMain" onclick="teslaFunction()" background="./Tesla./TeslaBackground.png">

				</div>
				<div id="gmMain" onclick="gmFunction()">

				</div>
				<div id="mercedesMain" onclick="mercedesFunction()">

				</div>
				<div id="audiMain" onclick="audiFunction()">

				</div>
			</div>
			<div id="teslaDiv" style="display: none;">
				<div id="topNav">
					<div id="homeButton" onclick="homeFunction()">
						⇐
					</div>
				</div>
				<div id="teslaHome" onclick="hideMenu()">

				</div>
				<div id="modelS">
					<div class="head">model s</div><br>
					<div class="content">
						acceleration(0-60 m/h) | 1.99 seconds<br>
						range | 390 miles<br>
						top speed | 200 m/h<br>
					</div>
				</div>
				<div id="modelY">
					<div class="head">model y</div><br>
					<div class="content">
						acceleration(0-60 m/h) | 3.5 seconds<br>
						range | 303 miles<br>
						top speed | 155 m/h<br>
					</div>
				</div>
				<div id="model3">
					<div class="head">model 3</div><br>
					<div class="content">
						acceleration(0-60 m/h) | 3.1 seconds<br>
						range | 353 miles<br>
						top speed | 130 m/h<br>
					</div>
				</div>
				<div id="modelX">
					<div class="head">model x</div><br>
					<div class="content">
						acceleration(0-60 m/h) | 2.5 seconds<br>
						range | 340 miles<br>
						top speed | 163 m/h<br>
					</div>
				</div>
				<div id="roadster">
					<div class="head">roadster</div><br>
					<div class="content">
						acceleration(0-60 m/h) | 1.9 seconds<br>
						range | 620 miles<br>
						top speed | 250+ m/h<br>
					</div>
				</div>
				<div id="cyberTruck">
					<div class="head">cybertruck</div><br>
					<div class="content">
						acceleration(0-60 m/h) | &lt;2.9 seconds<br>
						range | 500+ miles<br>
						top speed | 130 m/h<br>
					</div>
				</div>
				<div id="semi">
					<div class="head">semi</div><br>
					<div class="content">
						acceleration(0-60 m/h without load) | 5 seconds<br>
						acceleration(0-60 m/h with 80,000 lb) | 20 seconds<br>
						range | 300-500 miles<br>
					</div>
				</div>
			</div>
			<div id="gmDiv" style="display: none;">
				<div id="topNav">
					<div id="homeButton" onclick="homeFunction()">
						⇐
					</div>
				</div>
				<div id="gmHome" onclick="hideMenu()">

				</div>
				<div id="hummerEV">
					<div class="head">gmc hummer ev</div><br>
					<div class="content">
						acceleration(0-60 m/h) | 3 seconds<br>
						range | 350+ miles<br>
						power | 1000 hp<br>
					</div>
				</div>
			</div>
			<div id="mercedesDiv" style="display: none;">
				<div id="topNav">
					<div id="homeButton" onclick="homeFunction()">
						⇐
					</div>
				</div>
				<div id="mercedesHome" onclick="hideMenu()">

				</div>
				<div id="theEQS">
					<div class="head">the eqs</div><br>
					<div class="content">
						acceleration(0-60 m/h) | 3.98 seconds<br>
						range | 478 miles<br>
						power | 107.8 kW<br>
					</div>
				</div>
				<div id="theEQC">
					<div class="head">the eqc</div><br>
					<div class="content">
						acceleration(0-60 m/h) | 5.1 seconds<br>
						range | 370-414 miles<br>
						power | 300 kW<br>
					</div>
				</div>
			</div>
			<div id="audiDiv" style="display: none;">
				<div id="topNav">
					<div id="homeButton" onclick="homeFunction()">
						⇐
					</div>
				</div>
				<div id="audiHome" onclick="hideMenu()">

				</div>
				<div id="eTron">
					<div class="head">e-tron</div><br>
					<div class="content">
						acceleration(0-62 m/h in boost mode) | 5.7 seconds<br>
						range | 222 miles<br>
						power | 300 kW<br>
					</div>
				</div>
				<div id="eTronSportback">
					<div class="head">e-tron sportback</div><br>
					<div class="content">
						acceleration(0-62 m/h in boost mode) | 5.7 seconds<br>
						range | 218 miles<br>
						power | 300 kW<br>
					</div>
				</div>
				<div id="eTronGT">
					<div class="head">rs e-tron gt</div><br>
					<div class="content">
						acceleration(0-60 m/h) | 3.5 seconds<br>
						range | 238 miles<br>
						power | 440 kW<br>
					</div>
				</div>
			</div>
		</div>
		<script>
			window.onscroll = function() {scrollChange()};
			function showMenu(){
				document.getElementById('hamMenu').style.top = "00px";
				document.getElementById('hamMenu').style.height = "200px";
				document.getElementById('hamMenu').style.opacity = "1";
				document.getElementById('home').style.opacity = ".27";
				document.getElementById('home').style.filter = "blur(7.5px)";
				document.getElementById('hamButton').style.opacity = "00";
			}
			function hideMenu(){
				document.getElementById('hamMenu').style.top = "-200px";
				document.getElementById('hamMenu').style.height = "00px";
				document.getElementById('hamMenu').style.opacity = "00";
				document.getElementById('home').style.opacity = "1";
				document.getElementById('home').style.filter = "blur(0px)";
				document.getElementById('hamButton').style.opacity = "1.0";
			}
			function homeFunction(){
				document.getElementById('mainDiv').style.display = "block";
				document.getElementById('teslaDiv').style.display = "none";
				document.getElementById('gmDiv').style.display = "none";
				document.getElementById('mercedesDiv').style.display = "none";
				document.getElementById('audiDiv').style.display = "none";
				document.body.style.overflow = "hidden";
				document.documentElement.scrollTop = 0;
				document.body.scrollTop = 0;
			}
			function teslaFunction(){
				document.getElementById('mainDiv').style.display = "none";
				document.getElementById('teslaDiv').style.display = "block";
				document.getElementById('gmDiv').style.display = "none";
				document.getElementById('mercedesDiv').style.display = "none";
				document.getElementById('audiDiv').style.display = "none";
				document.body.style.overflow = "visible";
				document.documentElement.scrollTop = 0;
				document.body.scrollTop = 0;
			}
			function gmFunction(){
				document.getElementById('mainDiv').style.display = "none";
				document.getElementById('teslaDiv').style.display = "none";
				document.getElementById('gmDiv').style.display = "block";
				document.getElementById('mercedesDiv').style.display = "none";
				document.getElementById('audiDiv').style.display = "none";
				document.body.style.overflow = "visible";
				document.documentElement.scrollTop = 0;
				document.body.scrollTop = 0;
			}
			function mercedesFunction(){
				document.getElementById('mainDiv').style.display = "none";
				document.getElementById('teslaDiv').style.display = "none";
				document.getElementById('gmDiv').style.display = "none";
				document.getElementById('mercedesDiv').style.display = "block";
				document.getElementById('audiDiv').style.display = "none";
				document.body.style.overflow = "visible";
				document.documentElement.scrollTop = 0;
				document.body.scrollTop = 0;
			}
			function audiFunction(){
				document.getElementById('mainDiv').style.display = "none";
				document.getElementById('teslaDiv').style.display = "none";
				document.getElementById('gmDiv').style.display = "none";
				document.getElementById('mercedesDiv').style.display = "none";
				document.getElementById('audiDiv').style.display = "block";
				document.body.style.overflow = "visible";
				document.documentElement.scrollTop = 0;
				document.body.scrollTop = 0;
			}
			function scrollChange(){
				if (document.body.scrollTop > 100 || document.documentElement.scrollTop > 100){
					document.getElementById('heading').style.fontSize = "00px"
					document.getElementById('scrollIndicatorThumb').style.width = "20%"
				}else{
					document.getElementById('heading').style.fontSize = "200px"
					document.getElementById('scrollIndicatorThumb').style.width = "00%"
				}
				if (document.body.scrollTop > 300 || document.documentElement.scrollTop > 300){
					document.getElementById('home').style.opacity = "0"
					document.getElementById('teslaHome').style.opacity = "0"
					document.getElementById('gmHome').style.opacity = "0"
					document.getElementById('mercedesHome').style.opacity = "0"
					document.getElementById('audiHome').style.opacity = "0"
					document.getElementById('scrollIndicatorThumb').style.width = "40%"
				}else{
					document.getElementById('home').style.opacity = "1"
					document.getElementById('teslaHome').style.opacity = "1"
					document.getElementById('gmHome').style.opacity = "1"
					document.getElementById('mercedesHome').style.opacity = "1"
					document.getElementById('audiHome').style.opacity = "1"
				}
				if (document.body.scrollTop > 1200 || document.documentElement.scrollTop > 1200){
					document.getElementById('teslaMain').style.opacity = "0"
					document.getElementById('modelS').style.opacity = "0"
					document.getElementById('hummerEV').style.opacity = "0"
					document.getElementById('theEQS').style.opacity = "0"
					document.getElementById('eTron').style.opacity = "0"
					document.getElementById('scrollIndicatorThumb').style.width = "60%"
				}else{
					document.getElementById('teslaMain').style.opacity = "1"
					document.getElementById('modelS').style.opacity = "1"
					document.getElementById('hummerEV').style.opacity = "1"
					document.getElementById('theEQS').style.opacity = "1"
					document.getElementById('eTron').style.opacity = "1"
				}
				if (document.body.scrollTop > 2100 || document.documentElement.scrollTop > 2100){
					document.getElementById('gmMain').style.opacity = "0"
					document.getElementById('modelY').style.opacity = "0"
					document.getElementById('theEQC').style.opacity = "0"
					document.getElementById('eTronSportback').style.opacity = "0"
					document.getElementById('scrollIndicatorThumb').style.width = "80%"
				}else{
					document.getElementById('gmMain').style.opacity = "1"
					document.getElementById('modelY').style.opacity = "1"
					document.getElementById('theEQC').style.opacity = "1"
					document.getElementById('eTronSportback').style.opacity = "1"
				}
				if (document.body.scrollTop > 3000 || document.documentElement.scrollTop > 3000){
					document.getElementById('mercedesMain').style.opacity = "0"
					document.getElementById('model3').style.opacity = "0"
					document.getElementById('eTronGT').style.opacity = "0"
					document.getElementById('scrollIndicatorThumb').style.width = "100%"
				}else{
					document.getElementById('mercedesMain').style.opacity = "1"
					document.getElementById('model3').style.opacity = "1"
					document.getElementById('eTronGT').style.opacity = "1"
				}
				if (document.body.scrollTop > 3900 || document.documentElement.scrollTop > 3900){
					document.getElementById('audiMain').style.opacity = "0"
					document.getElementById('modelX').style.opacity = "0"
				}else{
					document.getElementById('audiMain').style.opacity = "1"
					document.getElementById('modelX').style.opacity = "1"
				}
				if (document.body.scrollTop > 4800 || document.documentElement.scrollTop > 4800){
					document.getElementById('roadster').style.opacity = "0"
				}else{
					document.getElementById('roadster').style.opacity = "1"
				}
				if (document.body.scrollTop > 5700 || document.documentElement.scrollTop > 5700){
					document.getElementById('cyberTruck').style.opacity = "0"
				}else{
					document.getElementById('cyberTruck').style.opacity = "1"
				}
				if (document.body.scrollTop > 6600 || document.documentElement.scrollTop > 6600){
					document.getElementById('semi').style.opacity = "0"
				}else{
					document.getElementById('semi').style.opacity = "1"
				}
			}
		</script>
	
</body></html>