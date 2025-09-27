# Function-and-modules-in-python
# task 1
def factorial(n):
    if n == 0 or n == 1:   # base case
        return 1
    else:
        return n * factorial(n - 1)   # recursive call
num = int(input("Enter a number: "))
print("Factorial of", num, "is:", factorial(num))

# task 2
import math
num = float(input("Enter a number: "))
sqrt_val = math.sqrt(num)
log_val = math.log(num)
sine_val = math.sin(num)
print("Square root of", num, ":", sqrt_val)
print("Logarithm of", num, ":", log_val)
print("Sine of", num, ":", sine_val)
