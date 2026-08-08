# Azure AI Vision Chat App

A vision-enabled AI chat application built using **Python, Azure AI Foundry, and the OpenAI SDK**.

The application allows users to send text prompts together with images and receive AI-generated responses based on the image content.

## 🚀 Features

* Vision-enabled AI chat
* Azure AI Foundry integration
* OpenAI Python SDK
* URL-based image input
* Local image upload using Base64
* Interactive command-line interface
* Azure authentication using `DefaultAzureCredential`

## 🛠️ Technologies Used

* Python 3.13
* Azure AI Foundry
* Azure OpenAI
* OpenAI Python SDK
* Azure Identity
* Git & GitHub

## 📁 Project Structure

```text
Azure-AI-Vision-Chat-App/
│
├── README.md
├── .gitignore
│
└── python/
    ├── image-chat-app.py
    ├── requirements.txt
    └── mystery-fruit.jpeg
```

## ⚙️ Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Azure-AI-Vision-Chat-App.git
cd Azure-AI-Vision-Chat-App
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r python/requirements.txt
```

### 4. Configure Azure

Create a `.env` file inside the `python` folder and add your Azure OpenAI configuration.

Do not commit the `.env` file to GitHub.

### 5. Sign in to Azure

```bash
az login
```

### 6. Run the application

```bash
cd python
python image-chat-app.py
```

## 🧠 How It Works

The application creates an OpenAI client connected to an Azure AI Foundry deployment.

The user enters a prompt, and the application sends the prompt together with an image to the deployed vision model.

The model analyzes the image and returns a natural-language response.

## 🖼️ Image Input

The project demonstrates two approaches:

1. Image from a URL
2. Local image converted to Base64 data URL

The local image approach allows the application to analyze an image stored within the project.

## 📚 Learning Reference

This project was completed as part of the Microsoft Learn exercise:

**Develop a vision-enabled chat app**

## 👨‍💻 Author

**Sanjay M.**

Artificial Intelligence & Data Science
