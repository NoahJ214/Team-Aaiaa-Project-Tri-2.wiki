Create Task Guidelines
-----------------------------------------------------

1) Program Code (PDF)

a) Instructions for input from one of the following:
- the user (including user actions that trigger events)
- a device
- an online data stream
- a file

```
<div class="next-button-container">
            <button onclick="NextQ()">Next Question</button>
        </div>
```
Possible brainstorming for this idea could be using user input (the user), in a sports quiz, as implemented on our PBL project. I would take user input when the user clicks on the quiz answer, which specifically meets this requirement. Another alternative to this would be implementing an upload tool in which the user adds a file to the site, and it uploads.


b) Use of at least one list (or other collection type) to represent a collection of data that is stored and used to manage program complexity and help fulfill the program's purpose
```
const questions = [
            {
                question: "How many NBA championships have the Lakers won?",
                A: "17 chips",
                B: "7 chips",
                C: "25 chips",
                D: "33 chips",
                Answer: "A"
            },

            {
                question: "How many seasons has Tom Brady played in the NFL?",
                A: "10 seasons",
                B: "20 seasons",
                C: "17 seasons",
                D: "19 seasons",
                Answer: "B"
            },

            {
                question: "Who has the fastest serve in Tennis?",
                A: "Nathan Shih",
                B: "Rafael Nadal",
                C: "Roger Federer",
                D: "Sam Groth",
                Answer: "D"
            },

            {
                question: "Who is the best Golf player below?",
                A: "Tyreek Hill",
                B: "Tiger Woods",
                C: "Jeremy Lin",
                D: "Fernando Tatis Jr",
                Answer: "B"
            },

            {
                question: "How long is an NBA game, without overtimes?",
                A: "49 minutes",
                B: "47 minutes",
                C: "50 minutes",
                D: "48 minutes",
                Answer: "D"
            },

            {
                question: "How many people watched the Super Bowl last year {2021}?",
                A: "67 million",
                B: "252 million",
                C: "96 million",
                D: "87 million",
                Answer: "C"
            },

            {
                question: "Which team finished at the top of the NFC in the 2021-2022 season?",
                A: "Arizona Cardinals",
                B: "Dallas Cowboys",
                C: "Green Bay Packers",
                D: "Brooklyn Nets",
                Answer: "C"
            },

            {
                question: "How many points is a field goal worth in American football?",
                A: "3",
                B: "4",
                C: "1",
                D: "67",
                Answer: "A"
            },

            {
                question: "In American football, how many minutes is a quarter?",
                A: "16",
                B: "23",
                C: "7",
                D: "15",
                Answer: "D"
            },

            {
                question: "How many basketball teams are there in the NBA?",
                A: "23",
                B: "32",
                C: "31",
                D: "30",
                Answer: "D"
            },

            {
                question: "Where are the Knicks located?",
                A: "New York",
                B: "California",
                C: "New Jersey",
                D: "Los Angeles",
                Answer: "A"
            },


            {
                question: "Who was the NBA MVP in 2020?",
                A: "Giannis Antetokounmpo",
                B: "LeBron James",
                C: "Kevin Durant",
                D: "Kyrie Irving",
                Answer: "A"
            },

            {
                question: "Which of the following is a tennis player?",
                A: "Roger Federer",
                B: "LeBron James",
                C: "Leonard Fournette",
                D: "Tom Brady",
                Answer: "A"
            }

        ]

```

Possible brainstorming for this idea could be using the list of questions, in the sports quiz already implemented on our PBL. More questions could be added, thus expanding the project and meeting this requirement pretty directly.

c) At least one procedure that contributes to the program's intended purpose, where you have defined
- the procedure's name
- the return type (if necessary)
- one or more parameters

Possible brainstorming for this idea would once again be the idea of the sports quiz, which has a procedure in it's own javascript code which would display the questions and initialize all the variables needed, like the score and number of questions answered. Specific functions (procedures) that would be used and called would include the checkAnswer, nextQuestion, and endGame functions. 

d) An algorithm that includes sequencing, selection, and iteration that is in the body of the selected procedure

Possible brainstorming for this idea would be the quiz, which would have a proper code sequence, and functions that include if statements and for loops, properly meeting these requirements.

```
function checkForAnswer() {
            const currentQuestion = shuffledQ[indexNumber]
            const currentQuestionAnswer = currentQuestion.Answer
            const options = document.getElementsByName("option");
            let Answer = null

            options.forEach((option) => {
                if (option.value === currentQuestionAnswer) {
                    Answer = option.labels[0].id
                }
            })

            if (options[0].checked === false && options[1].checked === false && options[2].checked === false && options[3].checked == false) {
                document.getElementById('option-modal').style.display = "flex"
            }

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
e) Calls to your student-developed procedure
```
function NextQ() {
            checkForAnswer() //check if player picked right or wrong option
            unCheckRadioButtons()
```
This should be pretty easy, just utilize the function that I've already created in the code so that the program actually produces.


2) Video (independent)

Submit one video file that demonstrates the running of your program as described below. Your video must demonstrate your program running, including

- Input to your program
- At least one aspect of the functionality of your program
- Output produced by your program

Your video may NOT contain
- Any distinguishing information about yourself
- Voice narration (though text captions are encouraged)

Your video must be
- Either .mp4, .vmv, .avi, or .mov, not more than 1 min, no more than 30 MB

The sports quiz will be able to meet all these requirements. To start things off, input to the program will be done through a demo of the actual code running. The output produced by the program will already be taken care of by the actual program of the sports quiz, as at the end there is a clear message. For one aspect of the functionality of the program, I can display how the sports quiz has a proper background, has 4 clear choices (A, B, C, D) or how it gives you a different message each time the score is counted (diff message for diff score). Voice narration (as mentioned above) can be used through captions, to explain what the code actually does. And of course upload as an .mp4 file.

3) Written Responses (independent)



For all of these Response Questions, they will be answered as I continue to finalize my sports quiz, and should all be incorporated so that I have code for each of them.

