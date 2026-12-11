# Customer Feedback Analysis & Automated Response

## 📌 Project Overview
This project uses Python and Generative AI to analyze negative customer reviews, identify common complaints, and generate personalized, empathetic customer-support emails.

## 🎯 Objectives
- Identify critical customer reviews (1-star and 2-star).
- Clean and preprocess customer review data.
- Extract frequently occurring complaint keywords.
- Identify common product-related issues.
- Generate automated customer-support emails using Generative AI.

## 🛠️ Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Regular Expressions
- OpenAI Python SDK
- Groq API
- Python-dotenv

## 📂 Dataset
Women's Clothing E-Commerce Reviews Dataset.

The dataset contains customer ratings, reviews, and product-related information.

## ⚙️ Project Workflow

1. **Data Wrangling**
   - Load and clean the dataset.
   - Handle missing values and duplicates.
   - Preprocess customer reviews.

2. **Rule-Based Filtering**
   - Filter 1-star and 2-star reviews.
   - Remove stopwords.
   - Extract complaint-related keywords.

3. **Complaint Analysis**
   - Identify sizing issues.
   - Analyze product quality complaints.
   - Identify recurring customer concerns.

4. **Automated Email Generation**
   - Select critical customer reviews.
   - Process review details using Generative AI.
   - Generate personalized and empathetic apology emails.

## 📊 Key Features
- Automated negative review detection.
- Complaint keyword extraction.
- Customer feedback analysis.
- AI-generated email responses.

## 🚀 Installation & Setup

### 1. Clone the repository
```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Install dependencies
```bash
pip install pandas numpy openai python-dotenv
```

### 3. Configure API Key

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

Do not upload your API key to GitHub.

### 4. Run the Notebook

Open the Jupyter Notebook and execute the cells.

## 🔮 Future Improvements
- Develop an interactive feedback dashboard.
- Automate real-time review analysis.
- Improve complaint categorization.
- Generate automated responses for more reviews.

## 👩‍💻 Author

**Swara Salunkhe**

BSc Information Technology  
Aspiring Data Scientist

---

⭐ If you find this project useful, consider giving it a star!
