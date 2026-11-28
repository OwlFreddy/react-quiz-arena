# React Quiz Arena: Answers

Name: Edrian Karl V. Cardoso
GitHub username: OwlFreddy

## Part B · Predict, then run
Write each answer BEFORE you run the code. Do not change an answer after you run it:
a wrong prediction with a correct explanation of what really happened still earns 1 point.

P1: B, because strict mode on main.jsx can run the useEffect twice in development, causing two fetch requests
actually: 2 requests appeared in the network tab because reactstrictmode triggered another effect in development

P2: B, because of the misspelling of the file direction.
actually: since there is no 'question.jsx' (without the s), the app could not find it and immediately pivots to the error message, which is "Could not load the questions."

P3: C, because of the misspelling, the file doesn't know what the type if effect it should run. Causing it to go blank.
actually: because it's not one of the functions that are listen under quizReducers functions, it defaults immediately to the default, which is the error handling.

P4: A, because we clicked the wrong option, using the if else statement, it adds our score (0), onto the scoreboard as well as change the color of all the answers, unpicked 'wrong' answers fade out (still visible) and if the correct answer was unpicked, would be highlighted green always.
actually: given this if statement "if (i === answer) return 'border-red-500 bg-red-50'" when we choose the wrong answer, regardless which option it is, as long as it's not the CORRECT answer it will return a red highlight.

P5: B, because nextref.current is already being called.
actually: the error is being called because nextRef.current is null, when we click an answer, react hasn't rendered in the next button yet which is why nextRef.current.focus() might execute while nextref.current may still be null.

P6: B, when finishing before the timer, the timer is gets cleared and shows the same finish screen with the scores and play again button. Basically cleaning up the effect.
actually: because it has a function built in, it clears by itself either when the timer hits zero or when the user finishes before the alloted time.

P7: B, just like in p1, because of strict mode, it runs the effect twice in development, causing timers useeffect to run twice.
actually: because of restrictmode the effect ran twice causing it to run twice as fast.

P8: B, because each state is it's own state. 
actually: because even if they have the same storage their react states are separate meaning one doesn't update the other automatically right away.

P9: C, because each individual keystrokes update the name state where in which each state updates causes the page to render again.
actually: because of reactstrictmode development renders components twice, and since Ana is three keystrokes, it in total becomes 6 times that sorting becomes logged.

P10:

## Part C · Bug hunt
For each bug: what you saw, why it happened, and how you fixed it.

Bug 1:
Bug 2:
Bug 3:
Bug 4:
Bug 5:
