The user (including user actions that trigger events): When the user types in a sports team the list of players for that team will show up.


Use of at least one list (or other collection type) to represent a collection of data that is stored and used to manage program complexity and help fulfill the program’s purpose: I plan on adding a dictionary that has a list of the team and inside the list of the teams we have a list of the players.


One or more parameters: There will be three parameters one that the user inputs, one that finds that they are looking for, and list of players.


An algorithm that includes sequencing, selection, and iteration that is in the body of the selected procedure: There will be an algorithm that will make the page run without having an error. For example if the team is not found it will say "No such team exists, please search again" and also a button that clears everything so the user can search it again.


Calls to your student-developed procedure. It will call back the the team inputted by the user.


Instructions for output (tactile, audible, visual, or textual) based on input and program functionality: There will be a textual output for the teams roster.




```

<!-- Load icon library -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">

<!-- The form -->
<form class="example">
    <input type="text" id = "form" placeholder="Search.." name="search">

    <button onclick="myFunction()" type="submit"><i class="fa fa-search"></i>
    </button>
</form>
<script>

    var dict={

        "Cowboys":["player 1 ","player 2 ", "player 3 ", "player 4 "],
        "Chargers":["player 1 ","player 2 ", "player 3 ", "player 4 "],



    };

    function myFunction() {

        let sportsTeam = document.getElementById('form').value;
        let players = dict[sportsTeam];

        if (sportsTeam in dict) {
            document.write(players);
        }
        else {
            alert("No such team exists, please search again");
        }


    }

</script>

```