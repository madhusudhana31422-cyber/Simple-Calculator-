# Simple-Calculator-
🧮 Simple Calculator using Python

This is a beginner-friendly Python project that performs basic arithmetic operations using user input.

🚀 Features

- Addition
- Subtraction
- Multiplication
- Division (with divide-by-zero handling)
- Simple menu-driven program
- Clean and easy-to-understand code

🛠️ Technologies Used

- Python 3
- Conditional statements ("if-elif-else")
- User input and formatted output

📖 How it Works

1. The user selects an operation (1–4).
2. The user enters two numbers.
3. The program performs the selected operation.
4. The result is displayed on the screen.

🎯 Purpose

This project is created to practice Python basics and understand how conditional logic works in real programs.

🔷CODE

#Simple calculator.
print("1.Addition")
print("2.Subtraction")
print("3.Multiplication")
print("4.Division")

choice=input("Enter the operation(1-4):")
if choice=="1":
    Num1=int(input("Enter first No:"))
    Num2=int(input("Enter second No:"))
    print(f"Addition of given two number:{Num1+Num2}")
elif  choice=="2":
    Num1=int(input("Enter first No:"))
    Num2=int(input("Enter second No:"))
    print(f"Subtraction of given two number:{Num1-Num2}")
elif  choice=="3":
    Num1=int(input("Enter first No:"))
    Num2=int(input("Enter second No:"))
    print(f"Multiplication of given two number:{Num1*Num2}")
elif  choice=="4":
    Num1=int(input("Enter first No:"))
    Num2=int(input("Enter second No:"))
    if Num2!=0:
        result=Num1/Num2
        print(f"Division of given two number:{result:.2f}")
    else:
        print("cannot divided by zero")
    
else:
    print("Invalid Choice")

🔷Sample Output 

1.Addition
2.Subtraction
3.Multiplication
4.Division
Enter the operation(1-4):1
Enter first No:123
Enter second No:134
Addition of given two number:257

1.Addition
2.Subtraction
3.Multiplication
4.Division
Enter the operation(1-4):2
Enter first No:167
Enter second No:12
Subtraction of given two number:155

1.Addition
2.Subtraction
3.Multiplication
4.Division
Enter the operation(1-4):3
Enter first No:120
Enter second No:10
Multiplication of given two number:1200

1.Addition
2.Subtraction
3.Multiplication
4.Division
Enter the operation(1-4):4
Enter first No:145
Enter second No:2
Division of given two number:72.50


👨‍💻 Author

Madhusudhana R
