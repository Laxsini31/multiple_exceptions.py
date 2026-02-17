try:
    a=int(input())
    b=int(input())
    print(a/b)
except ValueError:
    print("Invalid Input")
except ZeroDivisionError:
    print("Zero Division Error")
Sample Input
5
0
Output
Zero Division Error
