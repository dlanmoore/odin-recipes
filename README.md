# Calculator
A web-based calculator coded with HTML, CSS, and JavaScript.\
Developed as part of the curriculum for [The Odin Project](https://theodinproject.com).

## Features:
- **Basic Arithmetic:** Perform addition, subtraction, multiplication, and division using the `operate()` function.
- **Decimal Support:** Supports decimal number inputs, with duplicate decimal points prevented within each number.
- **Keyboard Support:** Use the keyboard to enter numbers and operators, calculate results with `Enter`, delete characters with `Backspace`, and clear the screen with `Escape`.
- **Previous Answer:** Store and reuse the previous calculations result using the `Ans` button.
- **Delete & Clear:** Delete individual characters using the `Delete` button or reset the entire calculation using `Clear`.
- **Division by Zero Handling:** Prevent division by zero and display a `"Nice try."` message instead.
- **Result Formatting:** Limit displayed numerical precision to six decimal places using the `DECIMAL_LIMIT` constant.
- **Chained Calculations:** Reuse the previous result as the starting number for subsequent calculations.
