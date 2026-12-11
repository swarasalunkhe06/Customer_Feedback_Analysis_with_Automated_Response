Customer Feedback Analysis & Automated Response 📊🤖

📌 Project Overview

This project uses Python and Generative AI to automate the identification and analysis of negative customer reviews and generate personalized, empathetic customer-support emails.

It focuses on identifying critical customer feedback, extracting common complaint keywords, and reducing the manual effort required for customer support.

🎯 Objectives

* Identify critical customer reviews with 1-star and 2-star ratings.
* Clean and preprocess customer review data.
* Extract frequently occurring complaint keywords.
* Identify common product-related issues.
* Generate personalized apology emails using Generative AI.

🛠️ Technologies Used

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Regular Expressions (RE)
* Collections (Counter)
* OpenAI Python SDK
* Groq API
* Python-dotenv

📂 Dataset

Women’s Clothing E-Commerce Reviews Dataset

The dataset contains customer reviews, ratings, and product-related information.

The Rating column is used to identify critical reviews.

⚙️ Project Workflow

1. Data Wrangling
    * Load the dataset.
    * Handle missing values.
    * Remove duplicate records.
    * Convert reviews to lowercase.
    * Remove special characters.
2. Rule-Based Filtering
    * Filter reviews with ratings of 1 and 2 stars.
    * Identify frequently occurring words.
    * Remove stopwords.
    * Extract complaint-related keywords.
3. Complaint Analysis
    * Identify common sizing issues.
    * Analyze product quality complaints.
    * Identify return and refund-related concerns.
4. Automated Email Generation
    * Select the three longest critical reviews.
    * Send review details to a Generative AI model.
    * Generate personalized and empathetic apology emails.

📊 Key Insights

The analysis identified several recurring customer complaints:

* Sizing Issues: Small, large, tight, and loose.
* Product Quality: Poor quality, cheap, and defective products.
* Returns: Customer dissatisfaction leading to return-related concerns.

🚀 Installation & Setup

1. Clone the repository

git clone YOUR_REPOSITORY_URL

2. Install required libraries

pip install pandas numpy openai python-dotenv

3. Configure your API key

Create a .env file in your project directory:

GROQ_API_KEY=your_api_key_here

Never upload your actual API key to GitHub.

4. Add the dataset

Place Womens Clothing E-Commerce Reviews.csv in the notebook’s working directory.

5. Run the project

Open the Jupyter Notebook and execute the cells.

💡 Business Impact

This project can help businesses:

* Prioritize negative customer feedback.
* Identify recurring product issues.
* Reduce manual review analysis.
* Generate consistent customer-support responses.
* Improve customer experience.

🔮 Future Improvements

* Build an interactive customer feedback dashboard.
* Automate processing of new customer reviews.
* Categorize complaints into different business areas.
* Generate responses for a larger number of reviews.
* Integrate an automated customer-support workflow.

👩‍💻 Author

Swara Salunkhe

BSc Information Technology | Aspiring Data Scientist

⸻

⭐ If you find this project interesting, consider giving the repository a star!
