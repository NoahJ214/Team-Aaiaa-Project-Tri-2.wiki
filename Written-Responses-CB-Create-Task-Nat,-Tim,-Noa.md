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
```

ii. The second program code segment must show where your
student-developed procedure is being called in your program.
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

    function Question(text, choices, answer) {
        this.text = text;
        this.choices = choices;
        this.answer = answer;
    }

    Question.prototype.isCorrectAnswer = function(choice) {
        return this.answer === choice;
    }


    function Quiz(questions) {
        this.score = 0;
        this.questions = questions;
        this.questionIndex = 0;
    }

    Quiz.prototype.getQuestionIndex = function() {
        return this.questions[this.questionIndex];
    }

    Quiz.prototype.guess = function(answer) {
        if (this.getQuestionIndex().isCorrectAnswer(answer)) {
            this.score++;
        }

        this.questionIndex++;
    }

    Quiz.prototype.isEnded = function() {
        return this.questionIndex === this.questions.length;
    }

    // creating the quiz
    var quiz = new Quiz(questions);

    // displaying the quiz
    populate();
```

iii. Describes in general what the identified procedure does and how it
contributes to the overall functionality of the program
- There are two separate procedures in this code segment, however, both of them are utilized together. In the first procedure, the function moves to the next Question given the answer choice, using document.getElementById, taking the paramater of index. In the second procedure, iteration, sequencing, and selection are used with the foreach loops, if statements, and code sequence. This procedure in particular checks if the user has inputted a correct answer and redirects them to the proper prompt. 

iv. Explains in detailed steps how the algorithm implemented in the
identified procedure works. Your explanation must be detailed
enough for someone else to recreate it.
- In this particular algorithm of checking the answer, variables are created to store the currentquestion and the answer to that currentquestion, as well as a variable for the answer options. To begin, the answer starts off at null, but changes depending on the variable option, or what the user inputs. For the correct option, the score value goes up by 1, the index value goes up by 1, and the question number goes up by 1. Otherwise, if a wrong option is inputted, the score does not increase, the index number goes up by 1, and the wrong attempt constant goes up by 1, as well as the question number. This function is now called in the NextQ function in which the user is directed to the next question, and the process starts all over again. 

-----------------------------------------------------------------------
3d. Provide a written response that does all three of the following:
Approx 200 words (for all subparts of 3d combined)

i. Describes two calls to the procedure identified in written response 3c. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.

First call: In the checkAnswer procedure, if the option variable gets an argument with the correct answer, it will increase the score and go onto the next question. 
```
options.forEach((option) => {
                if (option.value === currentQuestionAnswer) {
                    Answer = option.labels[0].id
                }
            })

            if (options[0].checked === false && options[1].checked === false && options[2].checked === false && options[3].checked == false) {
                document.getElementById('option-modal').style.display = "flex"
            }
```

Second call: In the checkAnswer procedure, if the option variable gets an argument with the wrong answer, it will not change the score, but goes onto the next question. 
```
options.forEach((option) => {
                if (option.checked === true && option.value === currentQuestionAnswer) {
                    document.getElementById(Answer).style.backgroundColor = "green"
                    score++
                    indexNumber++
                    setTimeout(() => {
                        questionNumber++
                    }, 1000)
                }

                else if (option.checked && option.value !== currentQuestionAnswer) {
                    const wrongLabelId = option.labels[0].id
                    document.getElementById(wrongLabelId).style.backgroundColor = "red"
                    document.getElementById(Answer).style.backgroundColor = "green"
                    wrongAttempt++ //adds 1 to wrong attempts
                    indexNumber++
                    //set to delay question number till when next question loads
                    setTimeout(() => {
                        questionNumber++
                    }, 1000)
                }
            })
        }
```
ii. Describes what condition(s) is being tested by each call to the
procedure

Condition(s) tested by the first call: Answer is correct by user input (true condition)

Condition(s) tested by the second call: If answer is not correct by user input (false condition)


iii. Identifies the result of each call

Result of the first call: Score variable increases, index number increases, moves onto next question

Result of the second call: Score variable stays the same, index number increases, question number increases, wrong attempt variable increases

---------------------------------------------------------------
END OF WRITTEN RESPONSES