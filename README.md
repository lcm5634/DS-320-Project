# DS-320-Project
# DS320 Term Project: Data Integration for a Purpose

## Project Overview

Team Members: Tessa Cope, Laiya Marrow, Navya Gopal, Riya Dsouza, Ayushi Bisaria, Pranathi Kovvuru, Amadis Talarico

Problem Statement: Stock prices are often influenced by many different factors, including historical price trends, a company’s financial performance, and financial news. Information regarding this is often spread across multiple sources, making it challenging to look at all the data together and understand how these factors are correlated and contribute to trends in stock prices. 

Purpose: to integrate multiple data sources to better understand stock market trends, support informed financial decisions, and make more accurate stock price predictions.

Objectives:

- Collect and examine data from multiple sources

- Develop a shared schema or representation to connect the datasets

- Implement cross-source matching and alignment

- Integrate the datasets into a unified structure

- Perform at least two distinct analytical tasks using the integrated data

- Evaluate the usefulness and effectiveness of data integration

## Data Sources

Yahoo Finance:

Source - Website

URL - https://finance.yahoo.com/quote/AAPL/history/

Description - financial media platform and research website owned by Yahoo Inc. that provides market data, business news, video coverage, and personal finance tools

Kaggle Dataset 1: Financial News Headlines Data

Source - Kaggle

URL - https://www.kaggle.com/datasets/notlucasp/financial-news-headlines

Description - Scraped from CNBC, the Guardian, and Reuters official websites, the headlines in these datasets reflects the overview of the U.S. economy and stock market every day for the past year to 2 years

Kaggle Dataset 2: S&P 500 with Financial News Headlines (2008–2024)

Source - Kaggle

URL - https://www.kaggle.com/datasets/dyutidasmahaptra/s-and-p-500-with-financial-news-headlines-20082024

Description - This dataset contains over 19,000+ rows of financial headlines from 2008 to 2024, paired with daily closing prices of the S&P 500 index

## Schema Design

Our project uses three datasets containing stock price information, financial/earnings data, and financial news sentiment for Apple (AAPL), Amazon (AMZN), and Microsoft (MSFT).

To integrate these sources, we developed a shared schema using stock ticker symbols and trading dates as common identifiers. The ticker attribute connects records belonging to the same company, while date alignment allows financial and news information to be associated with the appropriate stock trading day.

The shared schema includes the following attributes:

ticker: Stock ticker identifying the company.

date: Trading date associated with each stock record.

headline_count: Number of news headlines associated with the stock on a given trading day.

has_news: Boolean indicator identifying whether news was available.

sentiment_mean: Average sentiment score of matched news headlines.

fin_effective_date: Effective trading date associated with financial information.

eps_estimate: Estimated earnings per share.

reported_eps: Reported earnings per share.

eps_surprise_pct: Percentage earnings surprise.


## Data Integration

We used Python and the pandas and NumPy libraries to align and integrate the three datasets

News Data Integration:

News headlines were matched to stock tickers and assigned to the next available trading day following their publication date. Headlines were then grouped by ticker and trading date. For each group, we calculated the average sentiment score (sentiment_mean) and total number of headlines (headline_count). This allowed multiple news articles to be represented through daily sentiment measures.

Financial Data Integration:

Financial release dates were converted into effective trading dates to account for information released after market close. We used NumPy's searchsorted() function to identify the appropriate effective trading day. Financial records were then aligned with stock trading dates using pandas merge_asof() with a backward matching direction. This ensured that financial information was only associated with trading days on or after its effective date.

Final Dataset Integration:

The stock price dataset served as the base dataset. We used a left merge to incorporate daily news sentiment information based on ticker and trading date. Financial information was subsequently incorporated using a backward as-of merge based on ticker and effective trading date.

For trading days without matched news, missing headline counts and sentiment values were filled with zero. The final dataset contains stock price information, daily news sentiment measures, and financial/earnings attributes in a unified structure.

## Tasks

Task 1:

Objective: Determine if positive or negative financial news sentiment is associated with changes in stock prices on the following trading day

Method: Correlation coefficient between the daily sentiment scores 

Output: The overall correlation coefficient of 0.0543 indicates a very weak positive relationship. Amazon had the highest correlation, followed by Microsoft and Apple. However, all three correlations were close to zero, suggesting that financial news sentiment alone may not be a reliable predictor of next-day stock returns.

Task 2:

Objective: Predict the closing price of a stock for the next trading day based on historical stock data

Method: RMSE on unseen test data to determine if data integration improves prediction accuracy

Output: The integrated model had the lowest test RMSE (3.5593), followed by the price-only model (3.5612) and the current-close baseline (3.6151). Both regression models beat the baseline. Adding earnings and news features lowered RMSE by only 0.0018, so the improvement from integrating those sources was negligible on this test set.

## Evaluation

Through integration, we were able to extract some possible insights. Based on our results, there ended up being a weak positive coorelation between news sentiment and stock price changes. We also currently are not confident in how well you can predict the closing price of a stock for the next trading day based on historical stock data due to limitations. One limitation of our project was that the amount of news coverage was different for each company. Amazon and Apple had more headlines available than Microsoft, which can affect how accurately sentiment represents each company's activity. We also used VADER to measure sentiment, but it may not always understand the context or meaning of financial news headlines. Another limitation was that earnings information was carried forward to later trading days in the dataset, so it doesn't represent a new earnings announcent every day. Finally, our project only focused on three companies, so the results may not apply to the stock market as a whole. Also, stock prices are influenced by many unpredictable factors. Some future improvements would be to include more companies and news sources, test other prediction models and compare their results (Random Forest Regression, Gradient Boosting Regression, LSTM Neural Networks, etc.), as well as including additional financial information to see if it improves prediction.

## Generative AI Disclosure

GenAI was used to provide feedback on the presentation, suggest improvements to wording and organization, and clarify technical explanations. The original presentation content was developed by group members.

We reviewed the suggested revisions for accuracy and relevance, verified numerical results against the original implementation, and refined the wording to reflect the whole team’s understanding and findings.





