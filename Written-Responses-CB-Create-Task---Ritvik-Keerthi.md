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
- The purpose of this program is to act as a sports quiz. It is to give the user more information on different sports, such as but not limited to tennis, golf, basketball, football, and baseball. 

ii. Describes what functionality of the program is demonstrated in
the video
- The functionality of the program demonstrated in the video would be the ability to have correct answers highlighted in green (on user click) and incorrect answers highlighted in red (on user click). 

iii. Describes the input and output of the program demonstrated in
the video
- The input would be when the user clicks on a specific answer choice, with there being 4 options. The output would be the score, grade, and message that the user receives after the completion of the quiz. 

----------------------------------------------------------------------
3b. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program. Approx. 200 words (for all subparts of 3b combined, exclusive of
program code)

i. The first program code segment must show how data have been
stored in the list. 
- Data is being stored in the list, in the form of questions for the user. In this case, it is formed using a constant, titled Questions. 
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

ii. The second program code segment must show the data in the
same list being used, such as creating new data from the existing
data or accessing multiple elements in the list, as part of fulfilling
the program’s purpose. 
- In this code segment, the questions are being shuffled in random order, as there are > 10 questions in the constant. Only 10 questions are used (randomnly) for this program at once. 
```
let shuffledQ = []

        function handleQuestions() {
            while (shuffledQ.length <= 9) {
                const random = questions[Math.floor(Math.random() * questions.length)]
                if (!shuffledQ.includes(random)) {
                    shuffledQ.push(random)
                }
            }
        }
```

iii. Identifies the name of the list being used in this response.
- The list name being used in this response is titled "questions"

iv. Describes what the data contained in the list represent in your program.
- The data contained in the list represents the question bank that can be prompted to the user in order for them to answer. 

v. Explains how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list. 
- This program would not be able to be written without this list, as a quiz always requires a question and an answer. The only other way to do this would be to manually write out every question with every possible answer, which proves to be extremely inefficient. Overall, this list is necessary for the program to be functioning, making it an integral part of the code. 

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
function NextQuestion(index) {
            handleQuestions()
            const currentQuestion = shuffledQ[index]
            document.getElementById("QNum").innerHTML = questionNumber
            document.getElementById("current-score").innerHTML = score
            document.getElementById("display-question").innerHTML = currentQuestion.question;
            document.getElementById("option-1").innerHTML = currentQuestion.A;
            document.getElementById("option-2").innerHTML = currentQuestion.B;
            document.getElementById("option-3").innerHTML = currentQuestion.C;
            document.getElementById("option-4").innerHTML = currentQuestion.D;

        }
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
                    wrongAttempt++
                    indexNumber++
                    setTimeout(() => {
                        questionNumber++
                    }, 1000)
                }
            })
        }
```

ii. The second program code segment must show where your
student-developed procedure is being called in your program.
```
function NextQ() {
            checkForAnswer() //check if player picked right or wrong option
            unCheckRadioButtons()
            setTimeout(() => {
                if (indexNumber <= 9) {
                    NextQuestion(indexNumber)
                }
                else {
                    EndGame()
                }
                resetBackground()
            }, 1000);
        }
```