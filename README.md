# Give-code-face-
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
    
    
![image alt](https://github.com/fakecssbro19/Give-code-face-/blob/main/Screenshot%202026-12-07%20233746.png?raw=true)
![image alt](https://github.com/fakecssbro19/Give-code-face-/blob/main/Screenshot%202026-12-07%20233638.png)
