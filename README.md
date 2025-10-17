# Captcha Solver Web App

This is a simple, single-file responsive web application designed to demonstrate a client-side captcha solving interface. It uses Tailwind CSS for styling and vanilla JavaScript for interactivity.

## Features

- **Responsive Design**: Adapts to various screen sizes using Tailwind CSS.
- **Dynamic Image Loading**: Can load captcha images from a URL parameter (`?url=https://.../image.png`) or defaults to a local `sample.png`.
- **Client-Side Validation**: Provides immediate feedback on captcha attempts.
- **Modern UI**: Clean and user-friendly interface powered by Tailwind CSS.

## Getting Started

To run this application, simply save the `index.html` file, `README.md`, `LICENSE`, and the `sample.png` image in the same directory. Open `index.html` in your web browser.

### Prerequisites

- A modern web browser.

### Usage

1.  Open `index.html` in your browser.
2.  The application will display a captcha image. By default, it uses `sample.png`.
3.  To test with a different image, append a `?url=` parameter to your URL, for example: `index.html?url=https://example.com/some-captcha-image.png`.
    *   **Note**: For this client-side demo, the captcha validation is mocked against the text "ADCRB" (derived from `sample.png`). While you can display external images, the validation logic currently expects this specific text. A real-world captcha solver would require server-side logic or client-side OCR for dynamic image content.
    *   **CORS Warning**: Browsers often block images loaded from different origins (CORS policy). For testing with external URLs, ensure the image server allows cross-origin requests, or use a local path if the image is in the same directory.
4.  Enter the text you see in the captcha image into the input field. For `sample.png`, this is "ADCRB" (case-insensitive).
5.  Click "Submit".
6.  The application will indicate whether your answer was correct or incorrect.

## Project Structure

```
.
├── index.html        # The main single-file web application
├── README.md         # This documentation file
├── LICENSE           # The MIT License file
└── sample.png        # Default captcha image
```

## Technologies Used

-   **HTML5**: Structure of the web page.
-   **Tailwind CSS**: Utility-first CSS framework for styling.
-   **JavaScript (Vanilla)**: For dynamic content and form handling.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For any questions or suggestions, please feel free to reach out.
