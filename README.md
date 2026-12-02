# CalculatorApp

> A simple calculator app - add, subtract, multiply and divide with a clean keypad - built with Flutter and math_expressions.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Calculator](https://img.shields.io/badge/Calculator-Basic-0175C2)
![Platform](https://img.shields.io/badge/Platform-Mobile-0175C2)

## What is it?

A simple calculator: one screen with two displays (equation and result) and a keypad. Enter digits and the four operations, press "=" and the result appears. Errors show as "Error".

## Features

- The four operations: add, subtract, multiply, divide
- Digits 0-9, "00" key and decimal point
- Clear (c) and backspace
- Expression evaluation with math_expressions
- Blue theme, red clear and equals keys

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| Evaluation | `math_expressions` 2.0.1 |
| Other | `cupertino_icons` 0.1.3 |

## Getting started

**Prerequisites:** Flutter (Dart 2 era). The Flutter project is nested inside the `Calculator/` folder.

```bash
git clone https://github.com/MuhammadGamalHamam/CalculatorApp.git
cd CalculatorApp/Calculator
flutter pub get
flutter run
```

## Project structure

```
Calculator/
  lib/
    main.dart  # The entire app: displays, keypad, evaluation
  test/
    widget_test.dart  # Stock counter smoke test (stale, does not test the calculator)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
