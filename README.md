# Currency Converter

This is a simple currency converter application built with React. It allows you to convert between different currencies using real-time exchange rates.

## Features

*   Convert between a wide range of currencies.
*   Real-time exchange rates from the [Currency API](https://github.com/fawazahmed0/currency-api).
*   Swap "from" and "to" currencies with a single click.
*   User-friendly interface with a clean and modern design.

## Technologies Used

*   [React](https://reactjs.org/)
*   [Tailwind CSS](https://tailwindcss.com/)
*   [Vite](https://vitejs.dev/)

## How to Use

1.  Clone the repository:
    ```bash
    git clone https://github.com/your-username/currency-converter.git
    ```
2.  Install the dependencies:
    ```bash
    npm install
    ```
3.  Start the development server:
    ```bash
    npm run dev

5.  Lint the code:
    ```bash
    npm run lint
    ```

6.  Build for production:
    ```bash
    npm run build
    ```
    ```
4.  Open your browser and navigate to `http://localhost:5173/`.

## How it Works

The application uses the `useCurrencyInfo` custom hook to fetch exchange rate data from the [Currency API](https://github.com/fawazahmed0/currency-api). The main `App` component manages the state of the application, including the amount, the "from" and "to" currencies, and the converted amount. The `InputBox` component is a reusable UI component that allows the user to enter an amount and select a currency.

## Contributing

Contributions are welcome! Please feel free to open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
