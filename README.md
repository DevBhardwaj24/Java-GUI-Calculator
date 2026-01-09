# CalcDesk

![Java](https://img.shields.io/badge/language-Java-orange.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

A desktop-based calculator application with a clean, intuitive interface built using Java Swing and AWT.

![Calculator Screenshot](<img width="597" height="816" alt="image" src="https://github.com/user-attachments/assets/59a2e0e4-2e84-40dc-b4d5-6dcb6faf002f" />
)

## Overview

CalcDesk is a lightweight desktop calculator application that provides a simple and responsive graphical interface for performing basic arithmetic operations. The application demonstrates event-driven programming principles, clean UI layout management, and structured logic implementation in Java.

This project was developed to strengthen understanding of Java GUI development using Swing/AWT and object-oriented design patterns.

## Features

- **Simple and intuitive graphical user interface** designed for ease of use
- **Basic arithmetic operations** including addition, subtraction, multiplication, and division
- **Event-driven architecture** with ActionListeners for responsive button handling
- **Real-time input display** showing current calculations
- **Error handling** for invalid operations (e.g., division by zero)

## Installation

### Prerequisites

- Java JDK 8 or above
- Any Java IDE (IntelliJ IDEA, Eclipse, NetBeans)

### Setup Instructions

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/CalcDesk.git
   ```

2. Navigate to the project directory:
   ```bash
   cd CalcDesk
   ```

3. Open the project in your preferred Java IDE

4. Compile and run the main class:
   ```bash
   javac Main.java
   java Main
   ```

## Usage

1. Launch the application by running the main Java file
2. The calculator interface will appear with a display screen and buttons

   ![Usage Example](https://via.placeholder.com/500x300?text=Usage+Example)

3. Basic operations:
   - Click number buttons (0-9) to input values
   - Use operation buttons (+, -, ×, ÷) to select arithmetic operations
   - Press equals (=) to compute the result
   - Click clear (C) to reset the input
   - Close the window to exit the application

### Example Calculation

```
1. Press '5'
2. Press '+'
3. Press '3'
4. Press '='
5. Result: '8' appears in the display
```

## Project Structure

```
CalcDesk/
├── src/
│   ├── Main.java           # Application entry point
│   ├── Calculator.java     # Core calculator logic
│   └── CalculatorUI.java   # User interface components
├── resources/              # Icons and other resources
├── LICENSE                 # MIT license file
└── README.md               # This file
```

## Project Status

This project is currently **Active** and maintained. Future updates and improvements are planned.

## Contributing

Contributions to CalcDesk are welcome! Here's how you can contribute:

1. Fork the repository
2. Create a new branch for your feature or fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. Make your changes with proper comments and documentation
4. Commit and push your changes:
   ```bash
   git commit -m "Add: descriptive message about your changes"
   git push origin feature/your-feature-name
   ```
5. Open a pull request with a clear description of your changes

### Contribution Guidelines

- Follow the existing code style and naming conventions
- Write clear, descriptive commit messages
- Add appropriate comments to your code
- Update documentation if necessary
- Test your changes thoroughly before submitting

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2023 CalcDesk

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Contact

If you have any questions or suggestions about CalcDesk, feel free to open an issue or contact the project maintainers.

---

*Note: Replace placeholder images with actual screenshots of your application for better documentation.*
