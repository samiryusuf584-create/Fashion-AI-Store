# Fashion AI Store 👕

An AI-powered sportswear shopping assistant that helps customers find products based on their preferences, such as product type, color, style, size, and budget.

## 🚀 Project Overview

Fashion AI Store is a conversational AI assistant designed for a sportswear store. It understands customer requests, searches the product catalog, and provides accurate information about product availability, prices, and stock.

## ✨ Features

- **Natural Language Understanding:** Understands customer messages.
- **Information Extraction:** Extracts product category, color, style, size, and maximum price.
- **Product Search:** Finds matching products from the store catalog.
- **Stock Validation:** Uses actual product data to avoid inventing availability.
- **AI-Powered Responses:** Generates helpful shopping responses.
- **Content Moderation:** Includes input and output moderation.
- **Out-of-Scope Handling:** Politely handles requests unrelated to sportswear.
- **Interactive Chat Interface:** Built using Gradio.

## 🛠️ Technologies Used

- Python
- Google Colab
- SovereignEG API
- Qwen Language Model
- Gradio

## 🏗️ How It Works

1. The customer sends a message.
2. The system checks the input.
3. The AI identifies the customer's intent and extracts product details.
4. The product search function searches the catalog.
5. The system checks product information and stock.
6. The AI generates a response based on the available data.
7. The output is checked before being returned to the customer.

## 🧪 Example Use Cases

**Customer:** I want a white gym shirt, size M.

**Assistant:** Finds the White Gym T-Shirt and provides its price, available sizes, and stock information.

**Customer:** Do you have black oversized t-shirts?

**Assistant:** Finds matching products from the catalog.

**Customer:** Can you book me a flight to London?

**Assistant:** Explains that the assistant only supports sportswear shopping.

## 📦 Project Dataset

The project includes a sample catalog of 10 sportswear products, with information such as:

- Product name and ID
- Category
- Color and style
- Available sizes
- Price
- Stock quantity
- Product description

## 🔐 API Configuration

The project uses the SovereignEG API.

Configure your API key securely using Google Colab Secrets. Never upload API keys or other sensitive credentials to GitHub.

## 💻 Project Interface

The chatbot interface is built with Gradio, allowing customers to interact with the assistant through a simple chat interface.

## 🎯 Project Goal

To build a practical AI shopping assistant that combines language models, information extraction, product search, and reliable responses based on real product data.

---

**Developed as an AI learning project.**
