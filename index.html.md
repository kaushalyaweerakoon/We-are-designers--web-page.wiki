<!DOCTYPE html>
<html>
<head>

	<meta charset="utf-8" />
	<meta name="viewport" content="width=device-width, initial-scale=1.0">
	<meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no" /> 
	<meta http-equiv="X-UA-Compatible" content="IE=edge" />
	<link rel="stylesheet" href="css/homepage.css" />
	<link rel="stylesheet" href="css/search-bar.css" />
	<link rel="stylesheet" type="text/css" href="css/bootstrap.css" />
	<link href="css/style.css" rel="stylesheet" />
	<link href="css/thirdnav.css" rel="stylesheet" />
	<link href="css/why.css" rel="stylesheet" />
	<link href="css/fournav.css" rel="stylesheet" />
	<link href="css/buyone.css" rel="stylesheet" />
	<link href="css/phone.css" rel="stylesheet" />
	<link href="css/buy.css" rel="stylesheet" />
	<link href="css/footer.css" rel="stylesheet" />
	<link rel="stylesheet" type="text/css" href="css/buyone.css" />
	<link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/OwlCarousel2/2.3.4/assets/owl.carousel.min.css" />
	<link href="css/font-awesome.min.css" rel="stylesheet" />
	<script src="https://kit.fontawesome.com/f6dcf461c1.js" crossorigin="anonymous"></script>
	<script src="https://kit.fontawesome.com/13608576bb.js" crossorigin="anonymous"></script>
	<script src="js/app.js"></script>
	

	<body>

		<section id="header">
			<a href="#"><img src="img/logo.jpeg" class="logo" alt="" /></a>
			<div>
				<ul id="navbar">
					<li><a href="#">Support & Downloads</a></li> | 
					<li><a href="#">Store location</a></li> | 
					<li><a href="#">Hello,sign in</a></li>
					<li>
						<a href="#"><i class="fa-solid fa-bell"></i></a>
					</li>
					<li>
						<a href="#"><i class="fa-solid fa-cart-plus"></i></a>
					</li>
				</ul>
			</div>
		</section>







		<ul class="search-bar" style="text-align: center">
			<li class="item"><img src="img/logotwo.jpeg" class="logo" alt="logo" /></li>
			<li class="item">
				<div class="category-dropdown">
					<button class="dropbtn" onclick="toggleDropdown()">
						Shop By Category
						<i class="fa fa-caret-down"></i>
					</button>
					<ul class="dropdown-content hidden">
						<li class="category">Link 1</li>
						<li class="category">Link 2</li>
						<li class="category">Link 3</li>
					</ul>
				</div>
				<form class="search-form" action="/action_page.php">
					<input type="text" placeholder="Search.." name="search2" />
					<button type="submit" class="submit-btn"><i class="fa fa-search"></i> Search</button>
				</form>
			</li>
			<li class="item">
				<a class="contact-btn" href="#"><i class="fa fa-phone"></i> Contact Us</a>
			</li>
		</ul>

		<section class= "thirdnav">
			<nav>
				<ul id="main">
					<li>About Us</li>
					<li>Careers</li>
					<li><a href="#">Deal zone</a></li>
					<li>News & Events</li>
					<li>Contact us</li>
					<div id="marker"></div>
				</ul>
			</nav>
		</section>


		<section class="about_section layout_padding">
			<div class="container  ">
				<div class="row">
					<div class="col-md-6 col-lg-5 ">
						<div class="img-box">
							<img src="img/laptop.jpg" alt="">
						</div>
					</div>
					<div class="col-md-6 col-lg-7">
						<div class="detail-box">
							<div class="heading_container">
								<h3>
									Laptop
								</h3>
								<h1>
									DELL INSPIRON 3580
								</h1>
							</div>
							<p>
								Lorem ipsum dolor sit amet, consectetur adipisicing
								elit,sed do eiusmod tempor incididunt ut labore et
								dolore magna aliqua.
							</p>
							<br>
							<h2>
								77,000.00 LKR
							</h2>
							<a href="">
								Buy Now
							</a>
						</div>
					</div>
				</div>
			</div>
		</section>

		<section class = "why">

			<a href="#"><img src="img/why.jpg" class="why" alt="" align="left" /></a>
			<div class = "whyone" align="right">
				<br>
				<br>
				<br>

				<h1 style= "color:black">
					<b>Refresh your space</b>
				</h1>
				<p>
					Home Store
					<br>
					<br>
					Lorem ipsum dolor sit ament, consectetur adipisicing elit, sed do eiusmodte<br>
					tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim<br>
					veniam, quis nostrud excitation ullamco laboris nisi ut aliquip ex ea<br>
					commodo consequat. Duis aute irure dolor in reprehenderit in valuptate<br>
					velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat<br>
					cupiadatat non proidnt, sunt in culpa qui officia deserunt mollit anim id set<br>
					laborum. Donec elementum ligula eu sapien consequat eleifind.<br>
				</p>
				<br>
				<br>
				<br>
				<a href="">
					Read More
				</a>
			</div>
		</section>

		<section class= "fournav">
			<nav>
				<ul id="four">
					<li><a href="#">Featured items</a></li>
					<li>Best seller</li>
					<li>Special</li>
					<div id="marke"></div>
				</ul>
			</nav>
		</section>


		<section id="featured">

			<p style ="text-align:center">Lorem ipsum dolor sit ament, consectetur adipiscing elit, sed do eiusmod tempor incididubt ut labore et dolore<br>
				magna aliqua. Ut enim ad minim veniam
			</p>

			<div class="row mx-auto contanier-fluid">
				<div class="product text-center col-lg-3 col-md-4 col-12">
					<img class="img-fluid mb-3" src="img/hyper.jpg" alt="">
					<h5 class="p-name">Headphones<br>
					HyperX cloud Alpha Headset</h5>
					<div class="btns">
						<Button onclick="Toggle1()" id="btnh1" class="btn"><i class="fas fa-heart"></i></Button>
					</div>

					<button class="buy-btn">Add to Cart</button>
				</div>
				<div class="product text-center col-lg-3 col-md-4 col-12">
					<img class="img-fluid mb-3" src="img/mouse.jpg" alt="">
					<h5 class="p-name">Computer Mouse<br>
					HyperX pulsefire Surge</h5>
					<div class="btns">
						<Button onclick="Toggle2()" id="btnh2" class="btn"><i class="fas fa-heart"></i></Button>
					</div>

					<button class="buy-btn">Add to Cart</button>
				</div>
				<div class="product text-center col-lg-3 col-md-4 col-12">
					<img class="img-fluid mb-3" src="img/jbl.jpg" alt="">
					<h5 class="p-name">Speakers<br>
					JBL charge 3</h5>
					<div class="btns">
						<Button onclick="Toggle3()" id="btnh3" class="btn"><i class="fas fa-heart"></i></Button>
					</div>

					<button class="buy-btn">Add to Cart</button>
				</div>
				<div class="product text-center col-lg-3 col-md-4 col-12">
					<img class="img-fluid mb-3" src="img/moniter.jpg" alt="">
					<h5 class="p-name">Moniter<br>
					Acer Gaming moniter</h5>
					<div class="btns">
						<Button onclick="Toggle4()" id="btnh4" class="btn"><i class="fas fa-heart"></i></Button>
					</div>

					<button class="buy-btn">Add to Cart</button>
				</div>

			</div>
		</section>


		<section class="phone_section phone_padding">
			<div class="container  ">
				<div class="row">
					<div class="col-md-6 col-lg-5 ">
						<div class="img-box">
							<img src="img/phone.jpg" alt="">
						</div>
					</div>
					<div class="col-md-6 col-lg-7">
						<div class="detail-box">
							<div class="heading_container" style="color:white">

								<h4>
									Phones
								</h4>
								<h1 > <b>GET YOUR BEST <br>
								PHONE DEALS</b></h1>

							</div>
							<p>
								Lorem ipsum dolor sit amet,consectetur adipiscing elit,sed do eiusmod
								tempor incididunt ut labore etdolore magna aliqua. Ut enim ad minim
								veniam, quis nostrud exercitation ullamco laboris nisi ut

							</p>
							<a href="">
								Buy Now
							</a>
						</div>
					</div>
				</div>
			</div>
		</section>

		<section class= "fournav">
			<nav>
				<ul id="four">
					<li><a href="#">Featured purchased items</a></li>
					<div id="marke"></div>
				</ul>
			</nav>
		</section>

		<section id="featured">

			<p style ="text-align:center">Lorem ipsum dolor sit ament, consectetur adipiscing elit, sed do eiusmod tempor incididubt ut labore et dolore<br>
				magna aliqua. Ut enim ad minim veniam
			</p>

			<div class="row mx-auto contanier-fluid">
				<div class="product text-center col-lg-3 col-md-4 col-12">
					<img class="img-fluid mb-3" src="img/hyper.jpg" alt="">
					<h5 class="p-name">Headphones<br>
					HyperX cloud Alpha Headset</h5>
					<div class="btns">
						<Button onclick="Toggle5()" id="btnh5" class="btn"><i class="fas fa-heart"></i></Button>
					</div>

					<button class="buy-btn">Add to Cart</button>
				</div>
				<div class="product text-center col-lg-3 col-md-4 col-12">
					<img class="img-fluid mb-3" src="img/mouse.jpg" alt="">
					<h5 class="p-name">Computer Mouse<br>
					HyperX pulsefire Surge</h5>
					<div class="btns">
						<Button onclick="Toggle6()" id="btnh6" class="btn"><i class="fas fa-heart"></i></Button>
					</div>

					<button class="buy-btn">Add to Cart</button>
				</div>
				<div class="product text-center col-lg-3 col-md-4 col-12">
					<img class="img-fluid mb-3" src="img/jbl.jpg" alt="">
					<h5 class="p-name">Speakers<br>
					JBL charge 3</h5>
					<div class="btns">
						<Button onclick="Toggle7()" id="btnh7" class="btn"><i class="fas fa-heart"></i></Button>
					</div>

					<button class="buy-btn">Add to Cart</button>
				</div>
				<div class="product text-center col-lg-3 col-md-4 col-12">
					<img class="img-fluid mb-3" src="img/moniter.jpg" alt="">
					<h5 class="p-name">Moniter<br>
					Acer Gaming moniter</h5>
					<div class="btns">
						<Button onclick="Toggle8()" id="btnh8" class="btn"><i class="fas fa-heart"></i></Button>
					</div>

					<button class="buy-btn">Add to Cart</button>
				</div>

			</div>
		</section>


		<!-- FOOTER -->
		<footer class="u-align-center u-clearfix u-footer u-grey-80 u-valign-bottom u-footer" id="sec-5871"><div class="u-clearfix u-expanded-width u-layout-wrap u-layout-wrap-1">
			<div class="u-layout">
				<div class="u-layout-row">
					<div class="u-container-style u-custom-color-1 u-layout-cell u-size-30 u-layout-cell-1">
						<div class="u-container-layout u-container-layout-1">
							<a href="https://nicepage.com/c/pricing-html-templates" class="u-image u-logo u-image-1" data-image-width="422" data-image-height="154">
								<img src="images/Homepage.jpg" class="u-logo-image u-logo-image-1">
							</a>
							<h3 class="u-text u-text-1">Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor&nbsp;<br>incididunt ut labore et dolore magna aliqua. Ut enum ad minim veniam, quis&nbsp;<br>nosturd exrcitation
							</h3>
							<p class="u-text u-text-2" style="color:white">Privacy&nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; Legal Agreement</p>
							<p class="u-text u-text-3" style="color:white">All Rights Reserved&nbsp; Yamaha (PVT) ltd. 2018</p>
						</div>
					</div>
					<div class="u-container-style u-custom-color-1 u-layout-cell u-size-30 u-layout-cell-2">
						<div class="u-border-1 u-border-no-bottom u-border-no-right u-border-no-top u-border-white u-container-layout u-container-layout-2">
							<h2 class="u-text u-text-4" style="color:white">Our Newsletter</h2>
							<p class="u-text u-text-5" style="color:white">
								<span style="font-size: 0.875rem;">Lorem ipsum d</span>
								<span style="font-size: 0.875rem;">olor sit amet, consctetur adipisicing elit lorem ipsum dolor&nbsp;<br>sit amet, consectetur adipiscing elit
								</span>
							</p>
							<div class="u-border-2 u-border-white u-container-style u-custom-color-1 u-group u-shape-rectangle u-group-1">
								<div class="u-container-layout u-container-layout-3">
									<p class="u-text u-text-6" style="color:white">Enter Your Email Here</p><span class="u-file-icon u-icon u-text-white u-icon-1"><img src="images/6.png" alt=""></span>
								</div>
							</div>
							<div class="row">
								<div class="col-md-6">&nbsp;</div>
								<div class="col-md-4"><p class="" style="color:white">Designed and Developed by</p></div>
								<div class="col-md-2"><img class="img-size" src="images/Homekpage.jpg"   data-image-height="68"></div>
							</div>
							 
							
							
						</div>
					</div>
				</div>
			</div>
		</div></footer>

	</body>
	</html>


	<script>


    //    First Like Button   
    var btnvar1 = document.getElementById('btnh1');

    function Toggle1(){
    	if (btnvar1.style.color =="red") {
    		btnvar1.style.color = "grey"
    	}
    	else{
    		btnvar1.style.color = "red"
    	}
    }
    var btnvar2 = document.getElementById('btnh2');

    function Toggle2(){
    	if (btnvar2.style.color =="red") {
    		btnvar2.style.color = "grey"
    	}
    	else{
    		btnvar2.style.color = "red"
    	}
    }
    var btnvar3 = document.getElementById('btnh3');

    function Toggle3(){
    	if (btnvar3.style.color =="red") {
    		btnvar3.style.color = "grey"
    	}
    	else{
    		btnvar3.style.color = "red"
    	}
    }
    var btnvar4 = document.getElementById('btnh4');

    function Toggle4(){
    	if (btnvar4.style.color =="red") {
    		btnvar4.style.color = "grey"
    	}
    	else{
    		btnvar4.style.color = "red"
    	}
    }

	       //    First Like Button   
	       var btnvar5 = document.getElementById('btnh5');

	       function Toggle5(){
	       	if (btnvar5.style.color =="red") {
	       		btnvar5.style.color = "grey"
	       	}
	       	else{
	       		btnvar5.style.color = "red"
	       	}
	       }
	       var btnvar6 = document.getElementById('btnh6');

	       function Toggle6(){
	       	if (btnvar6.style.color =="red") {
	       		btnvar6.style.color = "grey"
	       	}
	       	else{
	       		btnvar6.style.color = "red"
	       	}
	       }
	       var btnvar7 = document.getElementById('btnh7');

	       function Toggle7(){
	       	if (btnvar7.style.color =="red") {
	       		btnvar7.style.color = "grey"
	       	}
	       	else{
	       		btnvar7.style.color = "red"
	       	}
	       }
	       var btnvar8 = document.getElementById('btnh8');

	       function Toggle8(){
	       	if (btnvar8.style.color =="red") {
	       		btnvar8.style.color = "grey"
	       	}
	       	else{
	       		btnvar8.style.color = "red"
	       	}
	       }

	   </script>   