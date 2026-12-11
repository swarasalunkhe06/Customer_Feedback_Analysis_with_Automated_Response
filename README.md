# Customer Feedback Analysis & Automated Response

## 📌 Project Overview
This project uses Python and Generative AI to automate the identification of critical customer feedback, extract common complaint keywords, and generate personalized, empathetic customer-support emails.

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
- Collections (Counter)
- OpenAI Python SDK
- Groq API
- Python-dotenv

## 📂 Dataset
**Women's Clothing E-Commerce Reviews Dataset**

The dataset contains customer reviews, ratings, and product information.

The Rating column is used to identify critical customer feedback.

## ⚙️ Project Workflow

### 1. Data Wrangling
- Load and explore the dataset.
- Handle missing values.
- Remove duplicate records.
- Convert reviews to lowercase.
- Remove special characters and unnecessary spaces.

### 2. Rule-Based Filtering
- Filter reviews with 1-star and 2-star ratings.
- Count frequently occurring words.
- Remove common stopwords.
- Extract complaint-related keywords.

### 3. Complaint Analysis
- Identify common sizing issues.
- Analyze product quality complaints.
- Identify return-related concerns.
- Calculate the frequency of predefined complaint keywords.

### 4. Automated Email Generation
- Calculate review length.
- Select the three longest critical reviews.
- Send review details to a Generative AI model.
- Generate personalized and empathetic apology emails.

## 📊 Key Insights

The analysis of critical customer reviews revealed the following patterns:

**1. Size-Related Issues**
- Words like `small`, `large`, `tight`, and `loose` appeared frequently.
- This indicates sizing consistency is an important area for improvement.

**2. Product Quality**
- Keywords such as `quality`, `cheap`, `poor`, and `defective` appeared frequently.
- Product quality is another major source of customer dissatisfaction.

**3. Return-Related Complaints**
- Words related to `return` and `refund` were identified.
- This suggests product dissatisfaction may lead to additional return-related activity.

**4. Business Recommendations**
- Improve product sizing consistency.
- Monitor product quality.
- Investigate recurring customer complaints.
- Improve the return-related customer experience.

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

Keep your API key private. Never upload your `.env` file to GitHub.

### 4. Run the Notebook

- Open Jupyter Notebook.
- Load the project notebook.
- Make sure the dataset is in the correct directory.
- Execute the cells.

## 💡 Business Impact

This project can help businesses:

- Prioritize critical customer feedback.
- Identify recurring product issues.
- Reduce manual review analysis.
- Generate consistent customer-support responses.
- Improve customer experience.

## 🔮 Future Improvements

- Develop an interactive customer feedback dashboard.
- Automate real-time review analysis.
- Improve complaint categorization.
- Generate responses for more customer reviews.
- Integrate an automated customer-support workflow.

## 👩‍💻 Author

**Swara Salunkhe**

BSc Information Technology  
Aspiring Data Scientist

---

⭐ If you find this project interesting, consider giving the repository a star!
