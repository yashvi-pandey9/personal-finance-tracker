# Personal Finance Tracker

A simple, responsive personal finance tracker built with React, Vite, Tailwind CSS, and Context API.

## Features

*   **Dashboard:** View your total expenses and a list of recent transactions.
*   **Add Expense:** Quickly add a new expense with a name and amount.
*   **Expense List:** View a comprehensive list of all your expenses, including the date added.
*   **Delete Expense:** Remove incorrect or outdated expenses directly from the list.
*   **Persistent Data:** Your expense data is saved to your browser's local storage, so it persists between reloads.

## Prerequisites

Before you begin, ensure you have the following installed:

*   **Node.js** (v18 or higher recommended)
*   **npm** (Node Package Manager)

## Quick Start

1.  **Navigate to the project directory:**
    ```bash
    cd frontend
    ```

2.  **Install dependencies:**
    ```bash
    npm install
    ```

3.  **Start the development server:**
    ```bash
    npm run dev
    ```

4.  **Open the app in your browser:**
    Navigate to the URL provided in the terminal (usually `http://localhost:5173/`).

## Project Structure

*   `src/components/Layout.jsx`: The main layout wrapper containing the sidebar navigation.
*   `src/context/ExpenseContext.jsx`: React Context provider managing the global state (fetching, adding, deleting expenses from local storage).
*   `src/pages/Dashboard.jsx`: The overview page with summary statistics.
*   `src/pages/AddExpense.jsx`: The form to input new expenses.
*   `src/pages/ExpenseList.jsx`: The table displaying all expenses with delete functionality.
