3. WRITTEN RESPONSES (CREATED INDEPENDENTLY)

Submit your responses to prompts 3a – 3d, which are described below. Your
response to all prompts combined must not exceed 750 words (program code
is not included in the word count). Collaboration is not allowed on the written
responses. Instructions for submitting your written responses are available on
the AP Computer Science Principles Exam Page on AP Central.

-----------------------------------------------------------------------
3a. Provide a written response that does all three of the following:
Approx. 150 words (for all subparts of 3a combined)

i. Describes the overall purpose of the program
- The overall purpose of our program is to make a fun and creative game where users are prompted to identify the logo of a sports team and chose the option of the logo that corresponds with the team. Also allows the user to learn more about the various sports teams competing around the nation, getting the user more familiar in the realm of sports.

ii. Describes what functionality of the program is demonstrated in
the video
- The functionality of the program that is demonstrated is the randomizer function which shuffles the array and makes it so the quiz is in a random order each time. It uses the Math.random import which uses random numbers to assign random indexes to each of the questions. 

iii. Describes the input and output of the program demonstrated in
the video
- The input would be when the user clicks on a specific logo that they think corresponds to the sports team. The user uses clicks from their mouse to put in their input. The output demonstrated in the program would be the total score out of 10 that they received. It gives visual feedback to how well they chose the logos that correspond to the team.

----------------------------------------------------------------------
3b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program. Approx. 200 words (for all subparts of 3b combined, exclusive of
program code)

i. The first program code segment must show how data have been
stored in the list. 
- Data is being stored in the list, in the form of questions for the user. Stored in a variable called questions. 
```
 var questions = [
        new Question("Which is the logo for the Los Angeles Lakers?", ["grizzlies", "lakers", "heat", "bucks"], "lakers"),
        new Question("Which is the logo for the Portland Trailblazers?", ["blazers", "cardinals", "patriots", "golden knights"], "blazers"),
        new Question("Which is the logo for Arsenal?", ["tottenham", "falcons", "stars", "arsenal"], "arsenal"),
        new Question("Which is the logo for the Anaheim Ducks?", ["eagles", "ducks", "falcons", "ravens"], "ducks"),
        new Question("Which is the logo for the Miami Heat?", ["heat", "stars", "lakers", "patriots"], "heat"),
        new Question("Which is the logo for FC Barcelona?", ["real madrid", "tottenham", "barcelona", "arsenal"], "barcelona"),
        new Question("Which is the logo for New England Patriots?", ["patriots", "blue jackets", "heat", "bulls"], "patriots"),
        new Question("Which is the logo for the Jacksonville Jaguars?", ["stars", "ravens", "jaguars", "hornets"], "jaguars"),
        new Question("Which is the logo for the Dallas Stars?", ["golden knights", "stars", "yankees", "real madrid"], "stars"),
        new Question("SIUUUU?", ["siu", "lebron", "antonio brown", "mbappe"], "siu")
    ];

```

ii. The second program code segment must show the data in the
same list being used, such as creating new data from the existing
data or accessing multiple elements in the list, as part of fulfilling
the program’s purpose. 
- In this segment, we manipulated the list to grab random elements in the list and then switch them with the i element in the array. This way, each time the user opens the quiz, there will be a new random order of questions being displayed. The function is called immediately after to apply the shuffle to the list in order to ensure that the random order. 

```
   function shuffleArray(array) {
        for (var i = array.length - 1; i > 0; i--) {
            var j = Math.floor(Math.random() * (i + 1));
            var temp = array[i];
            array[i] = array[j];
            array[j] = temp;
        }
    }
    shuffleArray(questions)

```

iii. Identifies the name of the list being used in this response.
- The name of the list being used in this response is titled "questions".

iv. Describes what the data contained in the list represent in your program.
- The data contained in the list represents the question that prompts the user to choose the logo of the team, the choices, and the answers to each of the questions.  

v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list. 
- Without this list, their would be no way to store the questions that would be asked and would therefore not work. If we did not use that list, we could hard code the questions in but that would create extra length and complexities within our program. The list also acts as a place for the options and answers so there would be absolutely zero functionality in our program without it.

-----------------------------------------------------------------------
3c. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure. 
Approx. 200 words (for all subparts of 3c combined, exclusive of program code)

i. The first program code segment must be a student-developed
procedure that:

□ Defines the procedure’s name and return type (if necessary)

□ Contains and uses one or more parameters that have an effect
on the functionality of the procedure

□ Implements an algorithm that includes sequencing, selection,
and iteration 
```
function populate() {
        if (quiz.isEnded()) {
            showScores();
        } else {
            var element = document.getElementById("question");
            element.innerHTML = quiz.getQuestionIndex().text;

            var choices = quiz.getQuestionIndex().choices;
            for (var i = 0; i < choices.length; i++) {
                var element = document.getElementById("choice" + i);
                element.innerHTML = images[choices[i]]? '<img src="'+images[choices[i]]+'"/>':choices[i];
                guess("btn" + i, choices[i]);
            }

            showProgress();
        }
    };

    function showProgress() {
        var currentQuestionNumber = quiz.questionIndex + 1;
        var element = document.getElementById("progress");
        element.innerHTML = "Question " + currentQuestionNumber + " of " + quiz.questions.length;
    };

    function showScores() {
        var gameOverHTML = "<h1>Result</h1>";
        gameOverHTML += "<h2 id='score'> Your score: " + quiz.score + "</h2>";
        var element = document.getElementById("quiz");
        element.innerHTML = gameOverHTML;
    };
```

ii. The second program code segment must show where your
student-developed procedure is being called in your program.
```
    function guess(id, guess) {
        var button = document.getElementById(id);
        button.onclick = function() {
            quiz.guess(guess);
            populate();
        }
    };
```

iii. Describes in general what the identified procedure does and how it
contributes to the overall functionality of the program
- There are three functions shown in this first procedure which all work together, the very first function "populate" calling the next two functions. In the populate function, the procedure first uses an if statement to check if the quiz has been completed and if it has, it will call the function "showScores()". This function will then display the score that the user has achieved. If the quiz is not finished however, the procedure gets the next question and uses a for loop to loop through the possible answers and display them in the form of a button. Then, it calls the "showProgress()" function which displays which question the user is on. In the second procedure, the function guess takes in two parameters, id and guess. It then assigns button to that id and then makes it an option that the user can click. It lastly calls "populate()" which begins the quiz process. 

iv. Explains in detailed steps how the algorithm implemented in the
identified procedure works. Your explanation must be detailed
enough for someone else to recreate it.
- In this particular algorithm, an if statement is used to check whether or not the quiz has ended or not. This is done by calling another function, isEnded() which checks whether or not the quiz is completed or not. If the if statement is true, then showScores() is called and the score will be displayed as feedback for the user. However, if the if statement is false, it moves on to the else, where the questions in the list are displayed in order by initializing the questions and its choices using a for loop and displaying them. Then, the showProgress() function is called which shows which question the user is on at the bottom of the page.

-----------------------------------------------------------------------
3d. Provide a written response that does all three of the following:
Approx 200 words (for all subparts of 3d combined)

i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.

First call: In the procedure, if the correct QuestionIndex() is matched with isCorrectAnswer(), the score will increase by one. Then, the questionIndex adds one moving on to the next question. 
```
    Quiz.prototype.guess = function(answer) {
        if (this.getQuestionIndex().isCorrectAnswer(answer)) {
            this.score++;
        }

        this.questionIndex++;
    }
```

Second call: In the checkAnswer procedure, if the option variable gets an argument with the wrong answer, it will not change the score, but goes onto the next question. 
```
if (quiz.isEnded()) {
            showScores();
}
function showScores() {
    var gameOverHTML = "<h1>Result</h1>";
    gameOverHTML += "<h2 id='score'> Your score: " + quiz.score + "</h2>";
    var element = document.getElementById("quiz");
    element.innerHTML = gameOverHTML;
};
```
ii. Describes what condition(s) is being tested by each call to the
procedure

Condition(s) tested by the first call: If the user's response matches up with the correct answer inside of the question's variable, the score increases by one.

Condition(s) tested by the second call: If the quiz has ended, then the showScores() function will be called to display the scores to the user.


iii. Identifies the result of each call

Result of the first call: Score variable increases, index number increases and the quiz moves onto the next question

Result of the second call: Score of the user is shown through the function showScores() if it has been recognized that the quiz is over.

---------------------------------------------------------------
END OF WRITTEN RESPONSES