# simple-calculator


number1 = int(input('enter your num1:'))
number2 = int(input('enter your num2:'))

operation = input("operations (+,-,x,/,%):")

if operation == "+":
    print(f"result:{number1 + number2}")
elif operation == "-":
    print(f"result:{number1 - number2}")
elif operation == "x":
    print(f"result:{number1 * number2}")
elif operation == "/":
    if number2 != 0:
        print(f"result:{number1 / number2}")
    else:
        print(f"result: you are not divide 0")
elif operation == "%":
    print(f"result:{number1 % number2}")

else:
    print("you are choose wrong option")
