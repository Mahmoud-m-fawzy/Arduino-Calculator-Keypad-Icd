# 🔢 Arduino Calculator with Keypad & LCD (I2C)

This project implements a **simple calculator** using an Arduino board, a **Keypad** for input, and an **I2C LCD** for displaying results.

---

## 📌 Features
- Supports basic arithmetic operations (+, -, ×, ÷).  
- Input taken from **4x4 Keypad**.  
- Output displayed on **16x2 I2C LCD**.  
- Modular code with separate libraries for Keypad, LCD, and main sketch.  

---

## 🛠️ Hardware Requirements
- Arduino Uno (or compatible board)  
- 4x4 Keypad  
- 16x2 LCD with I2C module  
- Jumper wires & breadboard  

---

## 📂 Project Structure

Calculator_Project/
│-- Key.cpp
│-- Keypad.cpp
│-- LiquidCrystal_I2C.cpp
│-- sketch_may08a.ino # Main Arduino sketch
│-- README.md # Project documentation

---

## 🚀 How to Use
1. Connect the **Keypad** and **I2C LCD** to your Arduino as per circuit diagram.  
2. Open `sketch_may08a.ino` in Arduino IDE.  
3. Install required libraries (`Keypad`, `LiquidCrystal_I2C`) if not already available.  
4. Upload the sketch to your Arduino board.  
5. Use the keypad to enter numbers and operators → result will show on the LCD.  

---

## 👨‍💻 Author
Developed by **Mahmoud**  
GitHub: [Mahmoud-m-fawzy](https://github.com/Mahmoud-m-fawzy)
