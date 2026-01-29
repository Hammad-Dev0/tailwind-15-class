# 🖋️ Typography Masterclass: Tailwind CSS v4

A professional-grade laboratory demonstrating the full spectrum of typography utilities provided by **Tailwind CSS v4**. This project serves as both a visual style guide and a technical reference for modern web typography implementation.

---

## 🚀 Overview

This project showcases the power of utility-first CSS in handling complex text layouts. By utilizing the **Tailwind v4 Standalone Engine**, it demonstrates how to achieve precise design control—from standard font families to advanced whitespace management and arbitrary value configurations—without leaving the HTML file.

### 🛠️ Key Technical Features
* **Font Configuration**: Implementation of `sans`, `serif`, `mono`, and browser-native `cursive`/`fantasy` stacks.
* **Advanced Sizing & Weight**: A full scale of font sizes from `text-xs` to `text-5xl` and weights ranging from `thin (100)` to `black (900)`.
* **Spacing Control**: Demonstrations of `tracking` (letter-spacing) and `leading` (line-height) using both standard and arbitrary pixel values.
* **List Layouts**: Comparison between `list-inside` and `list-outside` markers and various bullet styles (`disc`, `decimal`, `square`).
* **Content Truncation**: Visual examples of the `line-clamp` utility for multi-line text truncation.
* **Whitespace Management**: Detailed breakdown of `whitespace-pre`, `nowrap`, and `break-spaces` for data-sensitive layouts.

---

## 📂 Structure

```text
├── index.html          # The core laboratory file containing all utility examples
└── README.md           # Documentation and project overview


🔧 Implementation Details
Arbitrary Value Support
The project leverages the Tailwind JIT engine to apply specific values that fall outside the default design system:

Line Height: leading-[40px]

Tracking: tracking-[8px]

Indent: indent-[50px]

Decorative Typography
Includes modern styling for text decorations:

Underline Offsets: underline-offset-[10px]

Decoration Styles: decoration-dashed

Thickness Control: decoration-[2px]

📝 License
© 2026 Typography Showcase. Created for educational and professional demonstration purposes.