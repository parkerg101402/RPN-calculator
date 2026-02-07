# RPN Calculator

A Java implementation of a Reverse Polish Notation (RPN) calculator that can evaluate RPN expressions and convert infix notation to RPN/postfix notation. This project demonstrates the use of stack data structures for expression evaluation and conversion.

## 📋 Overview

Reverse Polish Notation (RPN), also known as postfix notation, is a mathematical notation in which operators follow their operands. This calculator supports:

- **RPN Evaluation**: Directly evaluates expressions in RPN/postfix notation
- **Infix to RPN Conversion**: Converts standard infix notation to RPN
- **Full Expression Evaluation**: Converts infix to RPN and then evaluates the result

## 🎯 Features

- **RPN Expression Evaluation**: Calculate results from RPN/postfix notation
- **Infix to RPN Conversion**: Transform standard mathematical expressions to RPN
- **Stack-Based Implementation**: Uses custom stack data structure for operations
- **Interactive CLI**: Command-line interface for user interaction
- **Operator Support**: Supports addition (+), subtraction (-), multiplication (*), and division (/)
- **Parentheses Handling**: Properly handles parentheses in infix expressions

## 🏗️ Project Structure

```
RPNCalculator/
├── RPNCalc.java          # Main calculator class
├── MyStack.java          # Custom stack implementation
└── README.md             # This file
```

## 🚀 How It Works

### RPN Evaluation
1. Reads expression from left to right
2. Pushes operands onto the stack
3. When an operator is encountered:
   - Pops two operands from the stack
   - Performs the operation
   - Pushes the result back onto the stack
4. Final result remains on the stack

### Infix to RPN Conversion
1. Processes expression using operator precedence
2. Handles parentheses to maintain proper order
3. Converts to postfix notation using stack operations
4. Returns RPN expression ready for evaluation

## 💻 Usage

### Compilation

```bash
javac RPNCalc.java MyStack.java
```

### Execution

```bash
java RPNCalc
```

### Example Session

#### Option 1: Direct RPN Evaluation
```
type 'RPN' if you want to type an expression using RPN/postfix notation and have it solved
if not type no
RPN
type your expression in RPN notation with a space between each number, operator and parenthsis
4 5 + 5 * 5 4 + +
the answer is: 59.0
```

#### Option 2: Infix to RPN Conversion
```
type 'RPN' if you want to type an expression using RPN/postfix notation and have it solved
if not type no
no
type 'convert' if you want to convert a normal/infix expression to RPN/postfix.
type 'regular' to type an expression in regular/infix notation
convert
what is the regular/infix expresion that you want to convert to RPN.
type the expression with a space between each number, operator and parenthsis
( 8 + 5 ) * 3
your conversion came out to be 8 5 + 3 *
```

#### Option 3: Evaluate Infix Expression
```
type 'RPN' if you want to type an expression using RPN/postfix notation and have it solved
if not type no
no
type 'convert' if you want to convert a normal/infix expression to RPN/postfix.
type 'regular' to type an expression in regular/infix notation
regular
type your expression in regular/infix notation 
type your expression with a space between each number, operator, and parenthesis
( 8 + 5 ) * 3
the answer is: 39.0
```

## 📚 RPN Notation Examples

### Basic Operations
- **Infix**: `3 + 4` → **RPN**: `3 4 +` → **Result**: `7`
- **Infix**: `5 * 6` → **RPN**: `5 6 *` → **Result**: `30`
- **Infix**: `10 - 3` → **RPN**: `10 3 -` → **Result**: `7`
- **Infix**: `15 / 3` → **RPN**: `15 3 /` → **Result**: `5`

### Complex Expressions
- **Infix**: `( 8 + 5 ) * 3` → **RPN**: `8 5 + 3 *` → **Result**: `39`
- **Infix**: `( 5 / ( 8 + 2 ) - 3 * ( 7 + 12 ) ) / 10` → Complex RPN conversion

## 🔍 Key Methods

### `calculate(String expression)`
- Evaluates an RPN/postfix expression
- Returns the result as a double
- Returns -1 if expression is invalid

### `convert(String infixExpression)`
- Converts infix notation to RPN/postfix notation
- Handles operator precedence and parentheses
- Returns the RPN expression as a string

### Helper Methods
- `isInteger(String x)`: Checks if a string is an integer
- `isOperator(String x)`: Checks if a string is an operator (+, -, *, /)
- `isSpecOperator(String x)`: Checks if operator is * or / (higher precedence)

## 🛠️ Requirements

- Java JDK 8 or higher
- MyStack.java (included in project)

## 📖 Educational Value

This project demonstrates:
- **Stack Data Structure**: Practical use of stacks for expression evaluation
- **RPN/Postfix Notation**: Understanding alternative mathematical notation
- **Expression Parsing**: Converting between different expression formats
- **Operator Precedence**: Handling mathematical operator priority
- **Algorithm Implementation**: Shunting yard algorithm concepts

## 🎓 Course Context

This project was developed as part of an independent computer science course focusing on:
- Stack data structures
- Expression evaluation algorithms
- Notation conversion techniques

## 📄 License

This is an educational project. Feel free to use and modify for learning purposes.

## 👤 Author

Grant Parker

---

**Note**: Make sure to include spaces between all numbers, operators, and parentheses when entering expressions.

