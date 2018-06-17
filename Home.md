<html lang="en">
    <head>
        <title>Bootstrap Example</title>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-sacle=1">
        <link rel="stylesheet" href="assets/css/bootstrap.min.css">
        <link rel="stylesheet" href="assets/fonts/css/fontawesome.min.css" >
        <link href="https://fonts.googleapis.com/css?family=Montserrat" rel="stylesheet" type="text/css">
        <link href="https://fonts.googleapis.com/css?family=Lato" rel="stylesheet" type="text/css">
        <script src="assets/js/jquery-3.3.1.min.js"></script>
        <script src="assets/js/bootstrap.min.js"></script>
        <style>
            
        body{
            font: 400 15px Lato,sans-serif;
            line-height: 1.8;
            color: #7d8886
        }    

        h2{
            font-size: 24px;
            text-transform: uppercase;
            color:  #303030;
            font-weight: 600;
            margin-bottom: 30px;

        }

        h4{
            font-size: 19px;
            line-height: 1.375em;
            color: #303030;
            margin-bottom: 30px;
        }
        
        .jumbotron {
            background-color: #f4511e;
            color: #fff;
            padding: 100pxn 25px;
            font-family: Montserrat,sans-serif;

        }

        .container-fluid{
            padding: 60px 50px;

        }

        .bg-grey{
            background-color: #f6f6f6;

        }

        .logo-large{
            color:  #f4511e;
            font-size: 200px;
        }

        .thumbnail{
            padding: 0 0 15px 0;
            border: none;
            border-radius: 0;
        }

        .thumbnail img{
            width: 100;
            height: 100;
            margin-bottom: 10px;
        }

        .carousel-contol.right, .carousel-contol.left{
            background-image: none;
            color:  #f4511e;

        }

        .carousel-indicators li {
            border-color: #f4511e;
        }


        .carousel-indicators li.active {
            background-color: #f4511e;
        }
        

        .item h4{
            font-size: 19px;
            line-height: 1.375;
            font-weight: 400;
            font-style: italic;
            margin: 70px 0;

        }
        .jumbotron {
             background-color: #0c060ab8;
             color: #fff;
             padding: 100pxn 25px;
             font-family: Montserrat,sans-serif;
        }

        .item span{
            font-style: normal;
        }

        .panel:hover{
            box-shadow: 5px 0px 40px rgba(0,0,0,.2);
        }


        .panel-footer .btn:hover{
            border:1px solid #f4511e;
            background-color: #fff !important;
            color: #f4511e;
        }


        .panel-heading{
            color: #fff !important;
            background-color: #f4511e !important;
            padding: 25px;
            border-bottom: 1px solid transparent;
            border-top-left-radius: 0px;
            border-top-right-radius: 0px;
            border-bottom-left-radius: 0px;
            border-bottom-right-radius: 0px;
        }


        .panel-footer{
            background-color: white !important;
        }


        .panel-footer h3{
            font-size: 32px;
        }

         .panel-footer h4{
             color: #aaa;
             font-size: 14px;
        }


        .panel-footer .btn {
            margin: 15px 0;
            background-color: #f4511e;
            color: #fff;
        }


        .navbar{
            margin-bottom: 0;
            background-color: #21140f4d;
            z-index: 9999;
            border: 0;
            font-size: 12px !important;
            line-height: 1.42857143 !important;
            letter-spacing: 4px;
            border-radius: 0;
            font-family: Montserrat, sans-serif;

        }
        
        .navbar li a, .navbar .navbar-brand {
            color: #fff !important;
        }
        .navbar-nav li a:hover, .navbar-nav li.active a {
             color: rgb(226, 218, 218) !important;
             font-weight: 900;
             background-color: rgb(19, 16, 16) !important;
        }
       .navbar-default .navbar-toggle {
            border-color: transparent;
            color: rgb(19, 16, 16) !important;
        }
        footer .glyphicon {
            font-size: 20px;
            margin-bottom: 20px;
            color: #f4511e;
        }
        

        .slideanim {visibility:hidden;}
        .slide {
            animation-name: slide;
            -webkit-animation-name: slide;
            animation-duration: 1s;
            -webkit-animation-duration: 1s;
            visibility: visible;
        }
             @keyframes slide {
            0% {
             opacity: 0;
             transform: translateY(70%);
        } 
            100% {
                opacity: 1;
                transform: translateY(0%);
        }
        }
            @-webkit-keyframes slide {
            0% {
                opacity: 0;
                -webkit-transform: translateY(70%);
        } 
            100% {
                opacity: 1;
                -webkit-transform: translateY(0%);
        }
        }
            @media screen and (max-width: 768px) {
            .col-sm-4 {
                text-align: center;
                margin: 25px 0;
        }
            .btn-lg {
                width: 100%;
                margin-bottom: 35px;
        }
        }
            @media screen and (max-width: 480px) {
            .logo {
                font-size: 150px;
        }
        }

       </style>

    </head>

    <body id="myPage" data-spy="scroll" data-target=".navbar" data-offset="60">

     <nav class="navbar navbar-default navbar-fixed-top">
         <div class="container">
             <div class="navbar-header">
                 <button type="button" class="navbar-toggle" data-target="#myNavbar">
                     <span class="icon-bar"></span>
                     <span class="icon-bar"></span>
                     <span class="icon-bar"></span>  
                 </button>
                 <a class="navbar-brand" href="#myPage"><i class="glyphicon glyphicon-camera"></i></a>
             </div>
             <div class="collapse navbar-collapse" id="myNavbar">
                 <ul class="nav navbar-nav navbar-right">
                     <li ><a href="#about">HOME</a></li>
                     <li ><a href="#about">PORTFOLIO</a></li>
                     <li ><a href="#about">ABOUT</a></li>
                     <li ><a href="#about">CONTACT</a></li>
                     <li ><a href="#about">CLIENT ALBUM</a></li>
                 </ul>
             </div>

         </div>
     </nav>   
    </body>

    <div class="jumbotron text-center">
        <h1>PHOTOWALA</h1>
        <p>--Beyond Imagination--</p>
        <from>
            <div class="input-group" style="padding: 0px 237px 0px 264px">
                   
                <input type="email" class="form-control" size="30" placeholder="Email Address" required>
                <div class="input-group-btn">
                    <button type="button" class="btn btn-danger">subscribe</button>
                </div>
            </div>
        </from>

    </div>

    <div id="about" class="container-fluid">
        <div class="row">
            <div class="col-sm-8">
                <h2>About Us</h2><br>
                <h4>Photowala offers the best quality, royalty free stock photos, music and video for nearly any application. From illustrations to vectors, when you need the perfect image for your website or blog, we have you covered.
                     Our massive selection of stock footage and audio clips are the ideal choice to set the scene in your next short or feature film.</h4>
                
                <p>hotowala offers the best quality, royalty free stock photos, music and video for nearly any application. From illustrations to vectors, when you need the perfect image for your website or blog, we have you covered.
                        Our massive selection of stock footage and audio clips are the ideal choice to set the scene in your next short or feature film.</p>     

                <br><button class="btn btn-default btn-lg">Get in Touch</button>        
            </div>
            <div class="col-sm-4">
                    <img src="thumbnail.jpg" class="img-thumbnail" alt="Cinque Terre" width="360" height="300"> 
            </div>
        </div>
    </div>

    <div class="container-fluid bg-grey">
        <div class="row">
            <div class="col-sm-4">
                    <img src="WeddingphotographyMelbourne_04.jpg" class="img-circle" alt="Cinque Terre" width="304" height="236"> 
            </div>
            <div class="col-sm-8">
                <h2>Our Values</h2><br>
                <h4><strong>MISSION:</strong> Our mission lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</h4><br>
                  <p><strong>VISION:</strong> Our vision Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.
                                             Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.</p>
                
            </div>
        </div>
    </div>


    <!--container (service section)-->
    <div id="service" class="container-fluid text-center">
        <h2> SERVICES</h2>
        <h4>What we offer</h4>
        <br>
       
                

            <div class="row">  
                <div  class="card col-sm-3" style="width:300px" >
                    <img class="card-img-top" src="622d334eef9c4d1557609591e10dfff8.jpg" alt="Card image" style="width:100%">
                    <div class="card-body">
                        <h4 class="card-title">Wedding</h4>
                        <p class="card-text">Some example text some example text. John Doe is an architect and engineer</p>
                        <a href="#" class="btn btn-primary">See Album</a>
                    </div>
                </div>
                <div  class="card col-sm-3" style="width:300px" >
                        <img class="card-img-top" src="2.jpg" alt="Card image" style="width:100%">
                        <div class="card-body">
                            <h4 class="card-title">Baby</h4>
                            <p class="card-text">Some example text some example text. John Doe is an architect and engineer</p>
                            <a href="#" class="btn btn-primary">See Album</a>
                        </div>
                        
        
                </div>
    
                <div  class="card col-sm-3" style="width:300px" >
                    <img class="card-img-top" src="3.jpg" alt="Card image" style="width:100%">
                    <div class="card-body">
                        <h4 class="card-title">Portfolio</h4>
                        <p class="card-text">Some example text some example text. John Doe is an architect and engineer</p>
                        <a href="#" class="btn btn-primary">See Album</a>
                    </div>               
                </div>
    
                <div  class="card col-sm-3" style="width:300px" >
                    <img class="card-img-top" src="1.jpg" alt="Card image" style="width:100%">
                    <div class="card-body">
                    <h4 class="card-title">Personal</h4>
                    <p class="card-text">Some example text some example text. John Doe is an architect and engineer</p>
                    <a href="#" class="btn btn-primary">See Album</a>
                    </div>
                </div>
            </div>


            

            <div class="row"><br></div>
            <div class="row"><br></div>

            <div class="row">  
                        <div  class="card col-sm-3">
                            <img class="card-img-top" src="5.jpg" alt="Card image" style="width:100%">
                            <div class="card-body">
                                <h4 class="card-title">Hire Camera</h4>
                                <p class="card-text">Some example text some example text. John Doe is an architect and engineer</p>
                                <a href="#" class="btn btn-primary">See Profile</a>
                            </div>
                        </div>
                        <div  class="card col-sm-3">
                                <img class="card-img-top" src="4.jpg" alt="Card image" style="width:100%">
                                <div class="card-body">
                                    <h4 class="card-title">Food</h4>
                                    <p class="card-text">Some example text some example text. John Doe is an architect and engineer</p>
                                    <a href="#" class="btn btn-primary">See Album</a>
                                </div>
                        </div>
         
                     <div  class="card col-sm-3" style="width:300px" >
                         <img class="card-img-top" src="Elephant.jpg" alt="Card image" style="width:100%">
                         <div class="card-body">
                           <h4 class="card-title">Learn Wildlife</h4>
                           <p class="card-text">Some example text some example text. John Doe is an architect and engineer</p>
                           <a href="#" class="btn btn-primary">See Album</a>
                         </div>
                       
       
                 
     


                    
             </div>
         
             <div  class="card col-sm-3" style="width:300px" >
                 <img class="card-img-top" src="macro.jpg" alt="Card image" style="width:100%">
                 <div class="card-body">
                   <h4 class="card-title">Learn Macro</h4>
                   <p class="card-text">Some example text some example text. John Doe is an architect and engineer</p>
                   <a href="#" class="btn btn-primary">See Album</a>
            </div>
               

        </div>
    </div>
      

                <div class="row"><br></div>
                <div class="row"><br></div>

<!-- Container (Portfolio Section) -->

            <div id="portfolio" class="container-fluid text-center bg-grey">
                 <h2>Portfolio</h2><br>
                 <h4>Meet Our Team</h4>
<div class="row">  
        <div  class="card col-sm-4">
            <img class="card-img-top" src="rathikaramasamy2.jpg" alt="Card image" style="width:100%" > 
            <div class="card-body">
                <h4 class="card-title">Rathia Ramasamy</h4>
                <p class="card-text">Rathika Ramasamy. Rathika Ramasamy is an Indian wildlife photographer. 
                                     She is based in New Delhi and operates as a freelance photographer.</p>
                <a href="#" class="btn btn-primary">See Profile</a>
            </div>
        </div>
          
        <div  class="card col-sm-4">
                <img class="card-img-top" src="dabbo.jpg" alt="Card image" style="width:100%">
                <div class="card-body">
                    <h4 class="card-title">Dabbu Ratnani</h4>
                    <p class="card-text">Ratnani is an Indian Fashion Photographer. He was born on 24 December 1967 in Mumbai, Maharashtra, India.
                          </p>
                    <a href="#" class="btn btn-primary">See Profile</a>
                </div>
        </div>
         
            <div  class="card col-sm-4">
                    <img class="card-img-top" src="raghu.jpg" alt="Card image" style="width:100% ">
                    <div class="card-body">
                        <h4 class="card-title">Raghu Ram</h4>
                        <p class="card-text">Raghu Rai (born 1942) is an Indian photographer and photojournalist. He was a protégé of Henri Cartier-Bresson</p>
                        <a href="#" class="btn btn-primary">See Profile</a>
                    </div>
             </div>

             
 </div>
                        
                    <div class="row"><br></div>
                    <div class="row"><br></div>
           
        
                <h2>--Winning Milestones--</h2>
                <div id="myCarousel" class="carousel slide" data-ride="carousel">
                <!-- Indicators -->
                <ol class="carousel-indicators">
                    <li data-target="#myCarousel" data-slide-to="0" class="active"></li>
                    <li data-target="#myCarousel" data-slide-to="1"></li>
                    <li data-target="#myCarousel" data-slide-to="2"></li>
                </ol>
            
                <!-- Wrapper for slides -->
                <div class="carousel-inner class="carousel slide"  margin: 0 auto">
            
                    <div class="item active">
                    <img src="monkey.jpg" alt="Los Angeles" style="width:100%;">
                    <div class="carousel-caption">
                        <h3>Los Angeles</h3>
                        <p>LA is always so much fun!</p>
                    </div>
                    </div>
            
                    <div class="item">
                    <img src="bird.jpg" alt="Chicago" style="width:100%;" >
                    <div class="carousel-caption">
                        <h3>Chicago</h3>
                        <p>Thank you, Chicago!</p>
                    </div>
                    </div>
                
                    <div class="item">
                    <img src="waterbird.jpg" alt="New York" style="width:100%;">
                    <div class="carousel-caption">
                        <h3>New York</h3>
                        <p>We love the Big Apple!</p>
                    </div>
                    </div>
                
                </div>
            
                <!-- Left and right controls -->
                <a class="left carousel-control" href="#myCarousel" data-slide="prev">
                    <span class="glyphicon glyphicon-chevron-left"></span>
                    <span class="sr-only">Previous</span>
                </a>
                <a class="right carousel-control" href="#myCarousel" data-slide="next">
                    <span class="glyphicon glyphicon-chevron-right"></span>
                    <span class="sr-only">Next</span>
                </a>
                </div>
            </div>


                    <!-- Container (Contact Section) -->
<div id="contact" class="container-fluid bg-grey">
        <h2 class="text-center">CONTACT</h2>
        <div class="row">
          <div class="col-sm-5">
            <p>Contact us and we'll get back to you within 24 hours.</p>
            <p><span class="glyphicon glyphicon-map-marker"></span> Jaipur, India</p>
            <p><span class="glyphicon glyphicon-phone"></span> +91 0141-2501334`    </p>
            <p><span class="glyphicon glyphicon-envelope"></span> myemail@something.com</p>
          </div>
          <div class="col-sm-7 ">
            <div class="row">
              <div class="col-sm-6 form-group">
                <input class="form-control" id="name" name="name" placeholder="Name" type="text" required>
              </div>
              <div class="col-sm-6 form-group">
                <input class="form-control" id="email" name="email" placeholder="Email" type="email" required>
              </div>
            </div>
            <textarea class="form-control" id="comments" name="comments" placeholder="Comment" rows="5"></textarea><br>
            <div class="row">
              <div class="col-sm-12 form-group">
                <button class="btn btn-default pull-right" type="submit">Send</button>
              </div>
            </div>
          </div>
        </div>
      </div>
      
            
            </body>
            </html>
      