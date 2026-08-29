# Interactive Login Page

A clean, modern, and responsive **Login Page** built using fundamental web technologies: **HTML5, CSS3, and JavaScript**. This project features a polished user interface with client-side form validation and interactive UI transitions.

## 🚀 Features

*   **Responsive Design:** Fully optimized for mobile, tablet, and desktop screens.
*   **Form Validation:** Real-time client-side error handling for email formatting and password length using JavaScript.
*   **Password Visibility Toggle:** Show/hide password feature for better user experience.
*   **Modern UI:** Clean aesthetic featuring smooth transitions, custom focus states, and shadow effects.

## 🛠️ Tech Stack

*   **HTML5:** Structured form elements and semantic layout.
*   **CSS3:** Custom layouts (Flexbox/Grid), transitions, and responsive media queries.
*   **JavaScript (ES6):** Client-side validation, error handling, and DOM manipulation.

## 💻 Getting Started

To get a local copy up and running, follow these simple steps:

### Prerequisites
You only need a modern web browser (like Chrome, Firefox, or Edge) and a code editor (like VS Code).

### Installation & Running
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Navigate to the project directory:**
   ```bash
   cd YOUR_REPOSITORY_NAME
   ```
3. **Open the project:**
   Simply double-click the `index.html` file to view it directly in your browser, or open the folder in your preferred text editor.

## 📝 How It Works (JavaScript Logic)

The script intercepts the form submission to prevent default reloading behavior. It evaluates:
*   Whether the email address matches a standard regex pattern.
*   Whether the password field meets the required criteria (e.g., minimum characters).
*   Dynamic display of error messages below the input fields if validation fails.
