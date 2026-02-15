# CIS567-integrated-lab-1
Integrated Lab 1 code for CIS567
first = int(input())
second = int(input())

if second < first:
    print("Second integer can't be less than the first.")
else:
    value = first
    while value <= second:
        print(value, end=" ")
        value += 5
    print()
