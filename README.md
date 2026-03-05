# Tkinter Calculator Application
This is a simple <b>GUI Calculator</b> built using Python’s built-in <b>Tkinter</b> library.

The calculator performs basic arithmetic operations including:

- Addition (+)
- Subtraction (-)
- Multiplication (*)
- Division (/)
- Parentheses (( ))
- Clear (C)
- Evaluate (=)

The application provides a graphical interface where users can click buttons to build and evaluate mathematical expressions.

## 🛠 Technologies Used
- <b>Python 3</b>
- <b>Tkinter</b> (Python’s standard GUI library)

## 🏗 Program Structure

The program uses <b>Object-Oriented Programming (OOP)</b> principles by defining a Calculator class.

## 1️⃣ Class: Calculator

This class contains:

- The main application window
- The display area
- All calculator buttons
- Methods to handle user interactions

##  How the Program Works
## 🔹 1. Initialization (__init__ method)

When a Calculator object is created:
- A main window (Tk()) is created.
- Window size is set to 300x275.
- Resizing is disabled.
- Background color is set to black.
- A Text widget is created to display numbers and results.

Number and operator buttons are created and placed using the grid() layout manager.

mainloop() starts the GUI event loop.

The variable:
self.calculation = ""

stores the current mathematical expression as a string.

## 🔹 2. Adding Numbers and Operators
def add_to_calculation(self, symbol):

- Appends the clicked button value to self.calculation.
- Updates the display (Text widget).
- Converts numbers to strings before appending.

Example:

If user presses 2, +, 3
self.calculation becomes:
"2+3"

## 🔹 3. Evaluating the Expression
def evaluate_calculation(self):

- Uses Python’s built-in eval() function to compute the result.
- Converts result to string.
- Displays the result.
- Updates self.calculation with the result so further operations can continue.

If an error occurs (e.g., division by zero or invalid syntax):

- The calculator clears the screen.
- Displays "Error".

## 🔹 4. Clearing the Screen
def clear_field(self):

- Resets self.calculation to an empty string.
- Clears the display.

## 🎨 User Interface Layout

- Green buttons → Numbers
- Blue buttons → Operators
- Gray buttons → Equal and Clear

## ▶ How to Run the Program

1. Make sure Python is installed.

2. Save the file as:

calculator.py

3. Run the program:

python calculator.py

The calculator window will open.

## ⚠ Important Note About eval()

The program uses:

eval(self.calculation)

While convenient, eval() can be dangerous in larger applications because it executes any Python code passed to it.
In this calculator, it is safe because input only comes from button clicks.

For production applications, a safer expression parser is recommended.

## 📚 Concepts Demonstrated

- Object-Oriented Programming (Classes & Methods)

- Tkinter GUI development

- Event-driven programming

- Lambda functions

- Grid layout management

- Exception handling (try-except)

- String manipulation

## 🚀 Possible Improvements

- Add decimal point support

- Add keyboard input support

- Improve error handling

- Add advanced operations (square root, power, percentage)

- Replace Text widget with Entry widget

- Improve UI styling

This project demonstrates how to build a functional calculator using Python and Tkinter.
It combines GUI design, event handling, and mathematical evaluation into a simple but complete desktop application.
