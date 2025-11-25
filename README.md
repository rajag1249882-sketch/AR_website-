# AR_website-
SIMPLE CALCULATOR!
def calculator():
    """Performs basic arithmetic operations based on user input."""
    print("Simple Command-Line Calculator")
    print("Operations: +, -, *, /")
    
    while True:
        # Get operation from user
        operation = input("Enter operation (+, -, *, /) or 'exit' to quit: ")
        
        if operation.lower() == 'exit':
            print("Calculator exiting. Goodbye!")
            break
            
        if operation not in ['+', '-', '*', '/']:
            print("Invalid operation. Please enter +, -, *, or /.")
            continue
            
        try:
            # Get numbers from user
            num1 = float(input("Enter first number: "))
            num2 = float(input("Enter second number: "))
        except ValueError:
            print("Invalid input. Please enter valid numbers.")
            continue

        # Perform calculation
        if operation == '+':
            result = num1 + num2
        elif operation == '-':
            result = num1 - num2
        elif operation == '*':
            result = num1 * num2
        elif operation == '/':
            if num2 == 0:
                print("Error: Cannot divide by zero.")
                continue
            result = num1 / num2

        # Display result
        print(f"Result: {num1} {operation} {num2} = {result}")

# Run the calculator
# calculator() 
# You can uncomment the line above to run it in a Python environment.
