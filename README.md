# 🧾 AI-Powered Receipt Data Extractor

An intelligent **Generative AI** application that extracts structured information from receipt images using **Groq Vision Models**. Built with **Python**, **Gradio**, and the **Groq API**, this project automates receipt processing by converting unstructured receipt images into structured JSON and CSV outputs.

---

## 🚀 Overview

Manual data entry from receipts is time-consuming and error-prone. This application leverages the power of **Vision Large Language Models (Vision LLMs)** to automatically identify and extract important information from receipts in just a few seconds.

Whether you're managing personal expenses or building enterprise automation workflows, this project provides a fast and scalable solution for receipt digitization.

---

## ✨ Features

- 📷 Upload receipt images (JPG, PNG, JPEG)
- 🤖 AI-powered information extraction using Groq Vision
- 📅 Extracts transaction date
- 👤 Identifies sender and receiver names
- 💰 Extracts transaction amount
- 📄 Returns structured JSON output
- 📊 Saves extracted information to CSV
- 🎨 Interactive Gradio web interface
- ⚡ Fast inference powered by Groq API

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| Python | Backend Development |
| Groq API | Vision LLM Inference |
| Qwen Vision Model | Receipt Information Extraction |
| Gradio | User Interface |
| Pandas | Data Processing & CSV Export |
| Pillow (PIL) | Image Processing |
| Base64 | Image Encoding |
| JSON | Structured Output |

---

## 📂 Project Structure

```
Receipt-Data-Extractor/
│
├── app.py
├── requirements.txt
├── README.md
├── .env
├── assets/
│   └── banner.png
├── outputs/
│   └── extracted_receipts.csv
└── sample_receipts/
```

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/receipt-data-extractor.git

cd receipt-data-extractor
```

### 2. Create Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

---

## ▶️ Running the Application

```bash
python app.py
```

or

```bash
gradio app.py
```

The application will launch in your browser.

---

## 📋 How It Works

1. Upload a receipt image.
2. The image is encoded into Base64.
3. The encoded image is sent to the Groq Vision model.
4. The AI extracts key receipt information.
5. Results are displayed in JSON format.
6. Extracted data is saved to a CSV file.

---

## 📌 Extracted Information

The application currently extracts:

- Transaction Date
- Sender Name
- Receiver Name
- Amount

---

## 🎯 Use Cases

- Expense Management
- Financial Record Digitization
- OCR Automation
- Accounting Workflows
- Invoice & Receipt Processing
- Business Expense Tracking
- AI Document Understanding

---

## 🔮 Future Improvements

- Multi-language receipt support
- Invoice extraction
- Batch image processing
- Database integration
- PDF receipt support
- Cloud deployment
- Export to Excel
- Dashboard for analytics
- API endpoint for enterprise integration

---

## 🤝 Contributing

Contributions are welcome!

If you'd like to improve this project, feel free to:

- Fork the repository
- Create a feature branch
- Submit a pull request

---

## 👨‍💻 Developed By

**Muhammad Waseem**

**Data Scientist & AI Engineer**

**Qaira Tech**

Building AI solutions that create real-world impact.

---

## ⭐ Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

---

## 📜 License

This project is licensed under the **MIT License**.

Copyright © 2026 Muhammad Waseem | Qaira Tech
