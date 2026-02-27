# 💱 Currency Converter Web App

A clean, responsive, and real-time Currency Converter built with **HTML, CSS, and Vanilla JavaScript**. It fetches live exchange rates from a REST API to provide accurate conversions for dozens of global currencies.

## 🚀 Features
* **Live Exchange Rates:** Fetches real-time data using the `fawazahmed0/currency-api`.
* **Dynamic Flags:** Automatically updates country flags when a currency is selected using the `flagsapi.com`.
* **Input Validation:** Handles empty or invalid amount inputs gracefully.
* **Mobile Friendly:** Fully responsive design for all screen sizes.

## 🛠️ Technologies Used
* **HTML5:** For the structure.
* **CSS3:** For custom styling and layout.
* **JavaScript (ES6+):** For DOM manipulation and `fetch` API integration.
* **JSDelivr CDN:** To source currency data.

## 📖 How to Use
1. Enter the amount you wish to convert.
2. Select the **From** currency (e.g., USD).
3. Select the **To** currency (e.g., INR).
4. Click **Get Exchange Rate** to see the result.

## 🔧 Technical Fixes Applied
During development, the following challenges were resolved:
* **API Migration:** Updated the base URL to use the `@latest` NPM mirror after the legacy API endpoint was deprecated.
* **JSON Parsing:** Implemented error handling for `404` responses to prevent SyntaxErrors during data fetching.
* **Dynamic Formatting:** Used `.toUpperCase()` and `.toFixed(2)` for professional data presentation.

