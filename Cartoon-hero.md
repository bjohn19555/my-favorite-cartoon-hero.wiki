<!DOCTYPE html>
<html>
<head>
    <title>Wreck-It Ralph</title># ## # ## ### 
    <link rel="icon" href="img/ralph.jpeg">
    <link rel="stylesheet" type="text/css" href="hero.css">
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap" rel="stylesheet">

</head>    
<body>
    <!--header elements-->
        <header>
           <img src="ralph.jpeg">
            <h1>Wreck-it Ralph</h1> 
        </header>

   <!--Main element-->     
    <main>
        <h2>About Ralph</h2>
        <p>Ralph is awesome He is an 8 bit videogame bad guy who travels the legnth of the arcade to proove that he is a good guy</p>
        <img src="friends.jpg">
        <p> Ralph and his friends</p>
        <p class="caption">Ralph and his friends</p>
        <!-- Characteristics -->
        <h2>Ralphs characteristics</h2>
        <ol>
           <li>hes got big hands</li> 
           <li>Hes treated as bad</li>
           <li>Hes trying to be a good guy</li>
        </ol>
        <!-- Friends  -->
        <h2>Ralphs friends</h2>
        <p>I think his best friend is Glitch. Shes awesome. click on ther links below to read more about them:</p>
        <ul>
            <li><a href="https://en.wikipedia.org/wiki/Pac-Man">Pac-Man</a></li>
            <li><a href="https://en.wikipedia.org/wiki/Mario">Mario</a></li>
            <li><a href="https://en.wikipedia.org/wiki/Luigi">Luiigi</a></li>
            <li><a href="https://wreckitralph.fandom.com/wiki/Vanellope_von_Schweetz">Venellope Von Scwetz A.K.A Glitch</a></li>
        </ul>
    </main>

    <!-- Footer element -->
    <footer>
        <p>This site was created during a <a href="httpss://taptapkaboom.com"> Tap Tap Kaboom</a> tap kaboom class.&copy; Brandon</p>

    </footer>
</body>
</html>

__________________________________________________________________
body{
   margin: 0;
   font-family: Helvitica, Arial, sans-serif;
   font-size: 20px;
   line-height: 30px;
}

header{
    background-color: #146351 ;
    text-align: center;
    padding-top: 50px;
    padding-bottom: 50px;

}
h1, h2{
    font-family: 'Press Start 2P', cursive;
}
header h1{
    color: seashell;
    font-size: 50px;
    
}
/* header styles */
/* I know how to do this now */
header img{
    border-radius: 150px;
    width: 300px; 
    border: 20px solid white;
}
main{
    max-width: 800px;
    margin: 0 auto;
    padding: 20 20px;
}
main img{
    max-width: 100%;
}
h2{
    font-size: 30px;
    color: #e70c19;
    margin: 40px 0 10px;
}
a{
    color: #e70c19;
}
a:hover{
    color: white;
    background-color: blue;
}
footer{
    background-color: #146351 ;
    text-align: center;
    color: white;
    padding: 50px;
}
footer p{
    margin: 0;

}
    
}
footer a:hover{
    opacity: .5;
    background-color: transparent;
}
p.caption{
color: #999;
font-style: italic;
margin-top: 0;
}
