import random

min_age = 6
max_age = 10
min_number = 1
max_number = 10
number_of_questions = 5

while True:
    name = input("Please enter your name: ").strip()
    if name == "":
        print("Your name cannot be left blank")
        continue
    if not name.replace("-", "").replace("'", "").replace(" ", "").isalpha():
        print("Your name can only contain letters")
        continue
    break

while True:
    age = input("Please enter your age (" + str(min_age) + " to " + str(max_age) + "): ").strip()
    if not age.isdigit():
        print("Please enter your age as a whole number")
        continue
    age = int(age)
    if age < min_age or age > max_age:
        print("Your age must be between " + str(min_age) + " and " + str(max_age))
        continue
    break

while True:
    test_type = input("Do you want an addition or subtraction test? (A/S): ").strip().upper()
    if test_type == "ADDITION":
        test_type = "A"
    elif test_type == "SUBTRACTION":
        test_type = "S"
    if test_type == "A" or test_type == "S":
        break
    print("Please enter A for addition or S for subtraction")

score = 0
asked = []

for question in range(1, number_of_questions + 1):
    while True:
        first = random.randint(min_number, max_number)
        second = random.randint(min_number, max_number)

        if test_type == "A":
            answer = first + second
            sum_text = str(first) + " + " + str(second)
        else:
            if second > first:
                first, second = second, first
            answer = first - second
            sum_text = str(first) + " - " + str(second)

        if sum_text not in asked:
            break
    asked.append(sum_text)

    print("\n")
    print("Question " + str(question) + " of " + str(number_of_questions))

    while True:
        given = input("What is " + sum_text + "? ").strip()
        if given.isdigit():
            break
        print("Please enter your answer as a whole number")

    if int(given) == answer:
        print("Correct, well done!")
        score = score + 1
    else:
        print("Incorrect, " + sum_text + " = " + str(answer))

print("\n")
print("----------------------------------------")
print("Name: " + name)
print("Age: " + str(age))
print("You got " + str(score) + " out of " + str(number_of_questions) + " questions correct")
print("----------------------------------------")
