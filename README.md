# AI Customer Support Bot

An AI-powered customer support chatbot built with Flask and the GPT-4o model. This bot can understand the user's tone and provide relevant product information.

## Features

- **Conversational AI:** Utilizes the powerful GPT-4o model to provide intelligent and human-like responses.
- **Dynamic Tone Detection:** Automatically detects the user's tone (e.g., urgent, empathetic) and adjusts its responses accordingly.
- **Product Information:** Can answer questions about products by retrieving details from an internal data source.
- **Web-Based Interface:** A simple and intuitive chat interface for easy interaction.

## How It Works

This application consists of a Python backend and a simple HTML/CSS/JavaScript frontend.

- **Backend:** The backend is a web server built with **Flask**. It exposes an API endpoint that receives user messages. It uses the `openai` library to communicate with the GPT-4o model hosted at a specific endpoint (`https://models.inference.ai.azure.com`).
- **Frontend:** The frontend is a single-page chat application that allows users to send messages to the bot and see the responses in real-time.

## Getting Started

Follow these instructions to get the project running on your local machine.

### Prerequisites

- Python 3.7+
- Git
- You must have access to the AI model service used in this project and an API key. The project is configured to use a `GITHUB_TOKEN` for this purpose.

### Installation and Configuration

1.  **Clone the repository:**

    ```bash
    git clone https://github.com/VatsalBhesaniya/Customer-Support-Bot.git
    cd Customer-Support-Bot
    ```

2.  **Install the required packages:**

    ```bash
    pip install flask openai python-dotenv
    ```

3.  **Set up your API Key:**
    - Create a file named `.env` in the root directory of the project.
    - Add your API key (as `GITHUB_TOKEN`) to the `.env` file:
      ```
      GITHUB_TOKEN=your-github-token
      ```
    - Replace `your-github-token` with your actual token.

### Running the Application

1.  **Start the Flask server:**

    ```bash
    python customer_support_bot.py
    ```

2.  **Open the application in your browser:**
    Navigate to `http://127.0.0.1:5000`.

## Usage

Once the application is running, you can interact with the chatbot through the web interface. Here are a few examples:

- **General question:** "What are your business hours?"
- **Product question:** "Tell me about the X100 Pro Laptop."
- **Urgent issue:** "I need help now, my order is delayed!"
- **Problem report:** "My phone arrived with a broken screen."

The bot will respond based on your query and its detected tone.

## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.
