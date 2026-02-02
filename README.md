Program-to-check-whether-a-number-is-even-or-odd

num = int(input("Enter any number: "))
flag = num % 2

if flag == 0:
    print(num, "is an even number")
elif flag == 1:
    print(num, "is an odd number")
else:
    print("Error, Invalid input")

"""
Sample Output:

Enter any number: 9
9 is an odd number
"""

