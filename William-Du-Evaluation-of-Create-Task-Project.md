[Design Idea](https://github.com/NoahJ214/Team-Aaiaa-Project-Tri-2/wiki/Create-Task-Description-Outline-William-Du)

[Final Program Code](https://drive.google.com/file/d/1iV7pnINW1LMPgwSh6ZyAGmxxId9iYSJ-/view?usp=sharing)

[Demonstration Video](https://drive.google.com/file/d/12OTtEZyJ-MlOzwODcYCgHx7iHca9JVuQ/view?usp=sharing)


**WRITTEN RESPONSES**

Describes the overall purpose of the program:
The purpose of the program is to display the current players on an NBA team.

Describes what functionality of the program is demonstrated in the video:
The functionality of the program demonstrated in the video would be the ability to input a team for example the lakers inside the video then the list of players for the lakers would come up.

Describes the input and output of the program demonstrated in the video:
The input in the video would be the nba team which was the lakers. Then the output would be the list of players and the teams theme color as the background.


The first program code segment must show how data have been stored in the list:

```
    var dict={

        "76ers":["Brown Jr., Charlie","Bassey, Charles","Cauley-Stein, Willie","Embiid, Joel","Green, Danny","Harris, Tobias","Harden, James","Joe, Isaiah","Korkmaz, Furkan","Maxey, Tyrese","Millsap, Paul","Milton, Shake","Niang, Georges","Powell, Myles","Reed, Paul","Springer, Jaden","Thybulle, Matisse"],
        "bucks":["Allen, Grayson","Antetokounmpo, Thanasis","Antetokounmpo, Giannis","Bembry, DeAndre","Carter, Jevon","Connaughton, Pat","Holiday, Jrue","Hill, George","Ibaka, Serge","Lopez, Brook","Middleton, Khris","Matthews, Wesley","Mamukelashvili, Sandro","Nwora, Jordan","Portis, Bobby","Wigginton, Lindell"],
        "bulls":["Bradley, Tony","Brown Jr., Troy","Ball, Lonzo","Caruso, Alex","Cook, Tyler","Dosunmu, Ayo","DeRozan, DeMar","Green, Javonte","Hill, Malcolm","Jones Jr., Derrick","LaVine, Zach","Simonovic, Marko","Thompson, Tristan","Thomas, Matt","Vucevic, Nikola","Williams, Patrick","White, Coby"],
        "cavaliers":["Allen, Jarrett","Davis, Ed","Goodwin, Brandon","Garland, Darius","LeVert, Caris","Love, Kevin","Markkanen, Lauri","Mobley, Evan","Nembhard Jr., RJ","Okoro, Isaac","Osman, Cedi","Rondo, Rajon","Stevens, Lamar","Sexton, Collin","Wade, Dean","Windler, Dylan"],
        "celtics":["Brown, Jaylen","Fitts, Malik","Hauser, Sam","Horford, Al","Kornet, Luke","Martin, Kelan","Nesmith, Aaron","Pritchard, Payton","Smart, Marcus","Thomas, Brodric","Theis, Daniel","Tatum, Jayson","Williams, Grant","Williams III, Robert","White, Derrick"],
        "clippers":["Boston Jr., Brandon","Batum, Nicolas","Covington, Robert","Coffey, Amir","George, Paul","Hartenstein, Isaiah","Hood, Rodney","Jackson, Reggie","Kennard, Luke","Leonard, Kawhi","Mann, Terance","Morris Sr., Marcus","Ojeleye, Semi","Powell, Norman","Preston, Jason","Scrubb, Jay","Zubac, Ivica"],
        "grizzlies":["Adams, Steven","Aldama, Santi","Anderson, Kyle","Brooks, Dillon","Bane, Desmond","Culver, Jarrett","Clarke, Brandon","Jones, Tyus","Jackson Jr., Jaren","Konchar, John","Melton, De Anthony","Morant, Ja","Pons, Yves","Tillman, Xavier","Tillie, Killian","Terry, Tyrell","Williams, Ziaire"],
        "hawks":["Bogdanovic, Bogdan","Cooper, Sharife","Capela, Clint","Collins, John","Dieng, Gorgui","Gallinari, Danilo","Huerter, Kevin","Hunter, De Andre","Johnson, Jalen","Knox II, Kevin","Luwawu-Cabarrot, Timothe","Mays, Skylar","Okongwu, Onyeka","Wright, Delon","Williams, Lou","Young, Trae"],
        "heat":["Adebayo, Bam","Butler, Jimmy","Dedmon, Dewayne","Guy, Kyle","Herro, Tyler","Haslem, Udonis","Lowry, Kyle","Martin, Caleb","Morris, Markieff","Oladipo, Victor","Robinson, Duncan","Strus, Max","Smart, Javonte","Tucker, P.J.","Vincent, Gabe","Yurtseven, Omer"],
        "hornets":["Bridges, Miles","Bouknight, James","Ball, LaMelo","Harrell, Montrezl","Hayward, Gordon","Jones, Kai","Kulboka, Arnoldas","Lewis, Scottie","McDaniels, Jalen","Martin, Cody","Oubre Jr., Kelly","Plumlee, Mason","Richards, Nick","Rozier, Terry","Thor, JT","Washington, P.J."],
        "jazz":["Azubuike, Udoka","Alexander-Walker, Nickeil","Butler, Jared","Bogdanovic, Bojan","Conley, Mike","Clarkson, Jordan","Forrest, Trent","Gobert, Rudy","Gay, Rudy","Hernangomez, Juancho","House Jr., Danuel","Mitchell, Donovan","Neale, Royce","Paschall, Eric","Sneed, Xavier","Whiteside, Hassan"],
        "kings":["Barnes, Harrison","DiVincenzo, Donte","Davis, Terence","Fox, Aaron","Holiday, Justin","Holmes, Richaun","Harkless, Maurice","Jones, Damian","Jackson, Josh","Len, Alex","Lamb, Jeremy","Lyles, Trey","Metu, Chimezie","Mitchell, Davion","Queta, Neemias","Sabonis, Domantas"],
        "knicks":["Ryan Arcidiacono ","Alec Burks ", "RJ Barrett ", "Evan Fournier ", "Quentin Grimes ", "Taj Gibson ", "Miles McBride ", "Nerlens Noel ", "Immanuel Quickley ", "Derrick Rose ", "Mitchell Robinson ", "Cam Reddish ", "Julius Randle ", "Jericho Sims ", "Luka Samanic ", "Obi Toppin ","Kemba Walker "],
        "lakers":["Ariza, Trevor","Anthony, Carmelo","Bradley, Avery","Bazemore, Kent","Doumbouya, Sekou","Davis, Anthony","Ellington, Wayne","Howard, Dwight","Horton-Tucker, Talen","Jordan, DeAndre","Jones, Mason","Johnson, Stanley","James, LeBron","Monk, Malik","Nunn, Kendrick","Reaves, Austin","Westbrook, Russell"],
        "magic":["Anthony, Cole","Brazdeikis, Ignas","Bamba, Mo","Bol, Bol","Carter Jr., Wendell","Fultz, Markelle","Harris, Gary","Hampton, R.J.","Isaac, Jonathan","Lopez, Robin","Okeke, Chuma","Ross, Terrence","Suggs, Jalen","Schofield, Admiral","Wagner, Franz","Wagner, Moritz"],
        "nets":["Aldridge, LaMarcus","Brown, Bruce","Curry, Seth","Claxton, Nic","Drummond, Andre","Duke Jr., David","Dragic, Goran","Durant, Kevin","Edwards, Kessler","Griffin, Blake","Harris, Joe","Irving, Kyrie","Johnson, James","Mills, Patty","Sharpe, Ron","Simmons, Ben","Thomas, Cam"],
        "pacers":["Brogdon, Malcolm","Brissett, Oshae","Bitadze, Goga","Duarte, Chris","Haliburton, Tyrese","Hield, Buddy","Jackson, Isaiah","McConnell, T.J.","Rubio, Ricky","Stephenson, Lance","Smith, Jalen","Sykes, Keifer","Taylor, Terry","Turner, Myles","Warren, T.J.","Washington Jr., Duane"],
        "pelicans":["Alvarado, Jose","Clark, Gary","Graham, Devonte","Hernangomez, Willy","Hayes, Jaxson","Ingram, Brandon","Jones, Herbert","Lewis Jr., Kira","McCollum, CJ","Marshall, Naji","Murphy III, Trey","Nance Jr., Larry","Snell, Tony","Temple, Garrett","Valanciunas, Jonas","Williamson, Zion"],
        "rockets":["Christopher, Josh","Fernando, Bruno","Gordon, Eric","Green, Jalen","Garuba, Usman","Mathews, Garrison","Martin Jr., Kenyon","Nwaba, David","Nix, Daishen","Porter Jr., Kevin","Queen, Trevelin","Schroder, Dennis","Sengun, Alperen","Tate, Sean","Wall, John","Wood, Christian"],
        "spurs":["Bates-Diop, Keita","Cacok, Devontae","Collins, Zach","Jones, Tre","Johnson, Keldon","Langford, Romeo","Landale, Jock","McDermott, Doug","Murray, Dejounte","Primo, Joshua","Poeltl, Jakob","Richardson, Josh","Satoransky, Tomas","Vassell, Devin","Walker IV, Lonnie","Wieskamp, Joe"],
        "suns":["Ayton, Deandre","Bridges, Mikal","Booker, Devin","Biyombo, Bismack","Craig, Torrey","Crowder, Jae","Holiday, Aaron","Johnson, Cameron","Kaminsky, Frank","McGee, JaVale","Paul, Chris","Payne, Cameron","Payton, Elfrid","Shamet, Landry","Saric, Dario","Wainright, Ish"],
        "timberwolves":["Beasley, Malik","Bolmaro, Leandro","Beverley, Patrick","Edwards, Anthony","Knight, Nathan","Layman, Jake","McLaughlin, Jordan","McDaniels, Jaden","Nowell, Jaylen","Okogie, Josh","Prince, Taurean","Russell, Angelo","Reid, Naz","Towns, Karl-Anthony","Vanderbilt, Jarred","Wright IV, McKinley"],
        "trail blazers":["Brown III, Greg","Blevins, Keljin","Bledsoe, Eric","Elleby, CJ","Eubanks, Drew","Hart, Josh","Hughes, Elijah","Ingles, Joe","Johnson, Keon","Little, Nassir","Lillard, Damian","Louzada, Didi","McLemore, Ben","Nurkic, Jusuf","Simons, Anfernee","Winslow, Justise","Williams, Brandon","Watford, Trendon"],
        "warriors":["Bjelica, Nemanja","Curry, Stephen","Chiozza, Chris","Green, Draymond","Iguodala, Andre","Kuminga, Jonathan","Lee, Damion","Looney, Kevon","Moody, Moses","Porter Jr., Otto","Poole, Jordan","Payton II, Gary","Toscano-Anderson, Juan","Thompson, Klay","Wiseman, James","Weatherspoon, Quinndary","Wiggins, Andrew"],
        "wizards":["Avdija, Deni","Ayayi, Joel","Bryant, Thomas","Beal, Bradley","Caldwell-Pope, Kentavious","Carey Jr., Vernon","Gill, Anthony","Gafford, Daniel","Hachimura, Rui","Kuzma, Kyle","Kispert, Corey","Neto, Raul","Porzingis, Kristaps","Smith, Ish","Todd, Isaiah","Winston, Cassius"]


    };
```

The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose:

```
    function myFunction() {
        let color = "red"
        let color1 = "orange"
        let color2 = "yellow"
        let color3 = "green"
        let color4 = "blue"
        let color5 = "purple"



        // get the value of what we typed into the search box
        let sportTeam = document.getElementById('form').value;

        let sportsTeam = sportTeam.toLowerCase();

        let players = dict[sportsTeam];


        if (sportsTeam in dict) {
            document.write("<h1>" + players + "</h1>" + "<style> body {text-align: center;} </style> ");



            if (sportsTeam == "jazz") {
                document.write("<style>" + "body {background-color: " + color3 + ";}" + "</style>");
            }
            else if (sportsTeam == "kings"){
                document.write("<style>" + "body {background-color: " + color2 + ";}" + "</style>");

            }
            if (sportsTeam == "knicks") {
                document.write("<style>" + "body {background-color: " + color1 + ";}" + "</style>");
            }
            else if (sportsTeam == "lakers"){
                document.write("<style>" + "body {background-color: " + color2 + ";}" + "</style>");

            }
            if (sportsTeam == "magic") {
                document.write("<style>" + "body {background-color: " + color2 + ";}" + "</style>");
            }
            else if (sportsTeam == "clippers"){
                document.write("<style>" + "body {background-color: " + color4 + ";}" + "</style>");

            }
            if (sportsTeam == "grizzlies") {
                document.write("<style>" + "body {background-color: " + color2 + ";}" + "</style>");
            }
            else if (sportsTeam == "hawks"){
                document.write("<style>" + "body {background-color: " + color4 + ";}" + "</style>");

            }
            if (sportsTeam == "heat") {
                document.write("<style>" + "body {background-color: " + color3 + ";}" + "</style>");
            }
            else if (sportsTeam == "hornets"){
                document.write("<style>" + "body {background-color: " + color5 + ";}" + "</style>");
            }
            else if (sportsTeam == "jazz"){
                document.write("<style>" + "body {background-color: " + color + ";}" + "</style>");

            }
            if (sportsTeam == "kings") {
                document.write("<style>" + "body {background-color: " + color2 + ";}" + "</style>");
            }
            else if (sportsTeam == "knicks"){
                document.write("<style>" + "body {background-color: " + color4 + ";}" + "</style>");

            }
            if (sportsTeam == "lakers") {
                document.write("<style>" + "body {background-color: " + color2 + ";}" + "</style>");
            }
            else if (sportsTeam == "magic"){
                document.write("<style>" + "body {background-color: " + color + ";}" + "</style>");
            }
            else if (sportsTeam == "nets"){
                document.write("<style>" + "body {background-color: " + color4 + ";}" + "</style>");

            }
            if (sportsTeam == "pacers") {
                document.write("<style>" + "body {background-color: " + color2 + ";}" + "</style>");
            }
            else if (sportsTeam == "pelicans"){
                document.write("<style>" + "body {background-color: " + color4 + ";}" + "</style>");

            }
            if (sportsTeam == "rockets") {
                document.write("<style>" + "body {background-color: " + color5 + ";}" + "</style>");
            }
            else if (sportsTeam == "spurs"){
                document.write("<style>" + "body {background-color: " + color5 + ";}" + "</style>");

            }

            else if (sportsTeam == "trail blazers"){
                document.write("<style>" + "body {background-color: " + color2 + ";}" + "</style>");

            }
            if (sportsTeam == "suns") {
                document.write("<style>" + "body {background-color: " + color5 + ";}" + "</style>");
            }
            else if (sportsTeam == "trail blazers"){
                document.write("<style>" + "body {background-color: " + color4 + ";}" + "</style>");

            }
            if (sportsTeam == "wizards") {
                document.write("<style>" + "body {background-color: " + color2 + ";}" + "</style>");
            }


        }
        else {
            alert("No such team exists, please search again");
        }


    }

</script>
```


Identifies the name of the list being used in this response:
The name of the list would be "dict" as that is the variable for the list.


Describes what the data contained in the list represent in your program:
In my list the data sets would be a list of teams and in the list of teams there would be the list of players.


Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list:
The code could have been different if I had used an API to return the list of players.



The first program code segment must be a student-developed procedure that:

□ Defines the procedure’s name and return type (if necessary)

□ Contains and uses one or more parameters that have an effect
on the functionality of the procedure

□ Implements an algorithm that includes sequencing, selection,
and iteration 

```
    function myFunction() {
        let color = "red"
        let color1 = "orange"
        let color2 = "yellow"
        let color3 = "green"
        let color4 = "blue"
        let color5 = "purple"



        // get the value of what we typed into the search box
        let sportTeam = document.getElementById('form').value;

        let sportsTeam = sportTeam.toLowerCase();

        let players = dict[sportsTeam];


        if (sportsTeam in dict) {
            document.write("<h1>" + players + "</h1>" + "<style> body {text-align: center;} </style> ");

        else {
            alert("No such team exists, please search again");
        }


    }

</script>
```


Describes in general what the identified procedure does and how it contributes to the overall functionality of the program:
The code sets variable for the colors and uses if else statements. If a team is typed it will display the color and the list. Also if it not found it will say "No such team exists, please search again"


Explains in detailed steps how the algorithm implemented in theidentified procedure works. Your explanation must be detailed enough for someone else to recreate it:
You would simply use else if statements for each team in the list and if you would want a different color you can set it as a variable for example color10 = "black"



Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute:

The first call would be sent back to the list and see of the list can find it

The second call would be if it is not found it will display an error message.




