# 🌤️ Weather API

A Python-based Weather API project that retrieves real-time weather information using a public weather API.

This project demonstrates how to work with REST APIs, HTTP requests, JSON data, environment variables, and error handling using Python.

## 🚀 Features

- 🌍 Fetch weather information using a city name.
- 🌡️ Retrieve temperature and weather conditions.
- 💧 Access humidity information.
- 💨 Retrieve wind information.
- 🔗 Connect with external REST APIs.
- 📦 Process API responses using JSON.
- ⚠️ Handle API errors and connection failures.
- 🔐 Manage configuration using environment variables.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Requests | HTTP API requests |
| JSON | API response processing |
| Pydantic | Data validation |
| python-dotenv | Environment variable management |
| REST API | Weather data retrieval |

## 📂 Project Structure

```text
Weather-API/
│
├── weather-report.py
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

*Note: Update this structure to match your actual project files.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/ArjunM54/Weather-API.git
```

### 2. Navigate to the Project

```bash
cd Weather-API
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file if your project requires an API key.

```env
WEATHER_API_KEY=your_api_key
```

Never upload your API keys or sensitive credentials to GitHub.

### 6. Run the Project

```bash
python main.py
```

## 🧠 Concepts Learned

Through this project, I explored:

- Working with REST APIs.
- Sending HTTP GET requests.
- Understanding JSON data.
- Parsing API responses.
- Handling API errors.
- Using environment variables.
- Validating data with Pydantic.
- Managing Python dependencies.

## 🎯 Learning Objective

The main objective of this project is to strengthen my Python programming skills and understand how real-world applications communicate with external APIs.

This project is part of my journey toward becoming an **AI Engineer**, focusing on Python, API integration, and backend development.

## 👨‍💻 Author

**Arjun M**

- GitHub: [@ArjunM54](https://github.com/ArjunM54)

---

⭐ If you find this project interesting, feel free to explore the repository!

Here is a preview of my weather report running locally:

![Weather API Output](screenshots/output.png)