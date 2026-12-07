1.Sum of Two Numbers
num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

sum = num1 + num2

print("Sum =", sum)

2.Odd or Even Checker
num = int(input("Enter a number: "))

if num % 2 == 0:
    print(num, "is Even")
else:
    print(num, "is Odd")

3.Factorial Calculation
num = int(input("Enter a number: "))

if num < 0:
    print("Factorial is not defined for negative numbers")
else:
    fact = 1

    for i in range(1, num + 1):
        fact = fact * i

    print("Factorial =", fact)

4.Fibanocci Sequence 
n = int(input("Enter how many terms: "))

a = 0
b = 1

for i in range(n):
    print(a, end=" ")
    a, b = b, a + b

5.String Reverse 
text = input("Enter a string: ")

reverse = text[::-1]

print("Reversed string:", reverse)

6.Palindrome Check
text = input("Enter a word: ")

if text == text[::-1]:
    print("It is a Palindrome")
else:
    print("It is not a Palindrome")

7.Leap year check
year = int(input("Enter a year: "))

if (year % 400 == 0) or (year % 4 == 0 and year % 100 != 0):
    print(year, "is a Leap Year")
else:
    print(year, "is not a Leap Year")

8.Armstrong Number 
num = int(input("Enter a number: "))

if num < 0:
    print("Enter a non-negative number")
else:
    order = len(str(num))

    sum_val = sum(int(digit) ** order for digit in str(num))

    if num == sum_val:
        print(num, "is an Armstrong number")
    else:
        print(num, "is not an Armstrong number")
