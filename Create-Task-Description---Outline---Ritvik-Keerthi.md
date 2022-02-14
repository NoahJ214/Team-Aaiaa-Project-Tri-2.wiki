Create Task Guidelines
-----------------------------------------------------

1) Program Code (PDF)

a) Instructions for input from one of the following:
- the user (including user actions that trigger events)
- a device
- an online data stream
- a file

Possible brainstorming for this idea could be using user input (the user), in a sports quiz, as implemented on our PBL project. I would take user input when the user clicks on the quiz answer, which specifically meets this requirement. Another alternative to this would be implementing an upload tool in which the user adds a file to the site, and it uploads.


b) Use of at least one list (or other collection type) to represent a collection of data that is stored and used to manage program complexity and help fulfill the program's purpose

Possible brainstorming for this idea could be using the list of questions, in the sports quiz already implemented on our PBL. More questions could be added, thus expanding the project and meeting this requirement pretty directly.

c) At least one procedure that contributes to the program's intended purpose, where you have defined
- the procedure's name
- the return type (if necessary)
- one or more parameters

Possible brainstorming for this idea would once again be the idea of the sports quiz, which has a procedure in it's own javascript code which would display the questions and initialize all the variables needed, like the score and number of questions answered. Specific functions (procedures) that would be used and called would include the checkAnswer, nextQuestion, and endGame functions. 

d) An algorithm that includes sequencing, selection, and iteration that is in the body of the selected procedure

Possible brainstorming for this idea would be the quiz, which would have a proper code sequence, and functions that include if statements and for loops, properly meeting these requirements.

e) Calls to your student-developed procedure

This should be pretty easy, just utilize the function that I've already created in the code so that the program actually produces.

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

3a) Provide a written response that does three of the following

i) Describes the overall purpose of the program

ii) Describes what functionality of the program is demonstrated in the video.

iii) Describes the input and output of the program demonstrated in the video.

3b. Capture and paste two program code segments you developed during the administration of this task that contain a list being used to manage complexity in your program

i)  The first program code segment must show how data have been
stored in the list.

ii) The second program code segment must show the data in the
same list being used, such as creating new data from the existing
data or accessing multiple elements in the list, as part of fulfilling
the program’s purpose. 

iii) Identifies the name of the list being used in this response

iv) Describes what the data contained in the list represent in your
program

v) Explains how the selected list manages complexity in your program
code by explaining why your program code could not be written, or
how it would be written differently, if you did not use the list 

3c) Capture and paste two program code segments you developed during
the administration of this task that contain a student-developed
procedure that implements an algorithm used in your program and a
call to that procedure.

i) The first program code segment must be a student-developed
procedure that:
□ Defines the procedure’s name and return type (if necessary)
□ Contains and uses one or more parameters that have an effect
on the functionality of the procedure
□ Implements an algorithm that includes sequencing, selection,
and iteration

ii) The second program code segment must show where your
student-developed procedure is being called in your program.

iii) Describes in general what the identified procedure does and how it
contributes to the overall functionality of the program

iv)Explains in detailed steps how the algorithm implemented in the
identified procedure works. Your explanation must be detailed
enough for someone else to recreate it

3d) Provide a written response that does all three of the following:

i) Describes two calls to the procedure identified in written response
3c. Each call must pass a different argument(s) that causes a
different segment of code in the algorithm to execute.

ii) Describes what condition(s) is being tested by each call to the
procedure
Condition(s) tested by the first call:

Condition(s) tested by the second call:

iii) Identifies the result of each call
Result of the first call:

Result of the second call:



For all of these Response Questions, they will be answered as I continue to finalize my sports quiz, and should all be incorporated so that I have code for each of them.

