# Give-code-face-
Name: Richard Ofori Addo-Gyane

Cohort: C

Chosen Brief: TroTro fare Estimator

distance= float(input("Enter distance in km:"))
peak= input( "Has the time reached its peak? yes/no:")
student= input("Are you a student? yes/no:")

if distance <= 0 or peak not in ["yes", "no"] or student not in ["yes", "no"]:
    print("Invalid input")
else:
    if distance <= 5:
        fare = distance * 2 
    elif distance <= 10:
        fare= distance * 3
    else:
        fare = distance * 4
    if student == "yes":
        fare = fare - 2
    if peak == "yes":
        fare= fare + 5   

    
    print("The fare for your tro-tro fare is GHS", fare)

![image alt](https://github.com/fakecssbro19/Give-code-face-/blob/main/Screenshot%202026-12-08%20002951.png)

Link to App: 

1. Which parts of your Python code (calculations, conditions, input checks) can you still recognise in the app, and which disappeared or changed?

I can recognize the input fields, calculation needed to assess the pierce of fare, conditions and output. The input checking is also visible because when entering field outside of the range of values utilized, for example -1km, the app displayed “invalid input”

2. Did the app ever give a different answer from your Python? What caused it, and how did you find out?
I made various mistakes in the coding process. For instance I multiplied the fare by 4 instead of the distance by 4. This led to many gruelling attempts to rectify the mistake made a functioning program

3. What did the AI add that you didn't ask for? Was any of it wrong or unnecessary?
The AI created a colourful visual interface with drop-down menus and “calculate fare button” that weren’t in my initial prompt

4. Who could actually use this app, and what would you need to change before giving it to them?
Students, tro-tro workers, and other passengers can use this to estimate how their transport fare via an automated system in contrast in having to manually do it. I would need to improve the design by making more easy to use to not strain users, this would require further testing and evaluation.

![image alt](https://github.com/fakecssbro19/Give-code-face-/blob/main/Screenshot%202026-12-08%20004731.png)

 For this assignment i utilized both ChatGPT proofreading and ClaudeAI for app development
CHATGPT
Prompt 1-  “What mistake occurred for me to get a syntax error”
Prompt 2- “Create a flowchart based on the image i've given you”
Prompt 3- “Check to see if there are any further mistakes

CLAUDEAI
Prompt 4- “Here is my Python program. Build a simple, mobile-friendly web page that does exactly the same thing. Keep every rule, number and condition from my code the same. Don't add new features. 
Prompt 5- Change the layout and colour scheme of the app
   
   
![image alt](https://github.com/fakecssbro19/Give-code-face-/blob/main/Screenshot%202026-12-07%20233746.png?raw=true)
![image alt](https://github.com/fakecssbro19/Give-code-face-/blob/main/Screenshot%202026-12-07%20233638.png)
