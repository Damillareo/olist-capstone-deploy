Product Category Performance Dashboard An interactive Streamlit dashboard that analyses product category revenue in the Olist Brazilian e-commerce dataset, with year filtering, category rankings, quarterly trends and market share.
Live app: category-performance-project.streamlit.app
Dashboard preview Built by Group 2 (Product Category Performance) as part of the Phase 2c capstone of the Data Analysis and AI Automation course, Cohort 7.
Table of Contents • Overview • Key Features • Dashboard Pages • Key Insights • Data • Methodology and Metric Definitions • Limitations • Tech Stack • Project Structure • Getting Started • Deployment • Team • Acknowledgements
Overview Olist is a Brazilian e-commerce marketplace. This dashboard helps a category manager see which product categories drive revenue, how performance changed between 2016 and 2018, and how categories compare on price, order volume and market share.
The questions it answers: • Which product categories generate the most revenue? • How did revenue from the leading categories change over time? • Which categories are high-priced, and which are high-volume? • How much of total revenue does each top category hold?
The headline story: no category dominates. Health & Beauty leads with 9.10% of item revenue, and the top 10 categories together reach only 63.22%, so the long tail of smaller categories is where much of the marketplace sits.
Key Features • Year filter in the sidebar (All, 2016, 2017, 2018) that updates the KPIs and charts. • Headline KPI cards: Total GMV, Health & Beauty revenue, translated categories, average item price, total order items and total orders. • Five interactive Plotly charts with hover tooltips, zoom, pan and image download. • Three-tab layout: Overview, Category Performance, and Detail & Method. • English category names, translated from the original Portuguese labels. • Parameterised SQL queries behind every chart, so filters never rely on string-built SQL.
Dashboard Pages
• Overview Headline KPIs and Chart 1: Top 10 Categories by Revenue.
• Category Performance • Top 5 Categories Revenue by Quarter (Chart 2), showing category performance over time. • Chart 3: Average Item Price by Category (Top 10) • Chart 4: Order Volume vs. Revenue (Top 15 Categories), a bubble chart coloured by revenue per order.
• Detail & Method • Chart 5: Market Share of Top 10 Categories, the advanced feature, with percentage labels on each bar.
Key Insights Figures are from the dashboard with the year filter set to All unless stated.
• No single category dominates. Health & Beauty leads at 9.39% of translated item revenue, followed by Watches & Gifts (8.99%) and Bed, Bath & Table (7.73%). The top 10 together hold 63.22%.
• Revenue and order count rank differently. Health & Beauty earns R$1,258,681.34 from 8,836 orders, while Bed, Bath & Table has more orders (9,417) but lower revenue (R$1,036,988.68).
• The leading category changes by year. Furniture decor (11.83%) and perfumery (11.44%) led in 2016, Bed, Bath & Table led in 2017 (8.24%), and Health & Beauty led in 2018 (10.57%).
• The marketplace grew quickly. GMV rose from R$57,183.21 in 2016 to R$7,142,672.43 in 2017 and R$8,643,697.60 in 2018. Health & Beauty revenue grew from R$481,755.71 in 2017 to R$772,238.15 in 2018, about 60%, even though 2018 is a partial year.
• Top-five category revenue climbed from 2017 Q1 (R$251,637.08) to a peak in 2018 Q1 (R$1,215,287.18), then eased to R$1,141,699.09 in 2018 Q2.
• Price is a weak differentiator for most categories. The average item price is R$120.65 and most categories sit near it. Computers (R$1,098.34) and small kitchen appliances (R$624.29) are the clear exceptions.
• Revenue per order varies more than price does. Watches & Gifts earns R$214.26 per order and Cool Stuff R$174.91, compared with R$110.12 for Bed, Bath & Table and R$107.45 for Housewares.
Data • Source: Olist Brazilian E-Commerce Public Dataset (Kaggle). • Tables used: orders, order items, products, customers and the product category translation table. • Size: 99,441 orders, 112,650 order items and 71 translated product categories. • Period: 2016 to 2018. Both 2016 and 2018 are partial years (see Limitations).
Methodology and Metric Definitions Metric Definition GMV Revenue Average SUM(price + freight_value) across all orders, not only delivered ones. This gives R$15,843,553.24 at All. A delivered-only filter would give R$15,419,773.75, which answers a different question. SUM(price) of order items in categories that have an English translation. item price AVG(price) across order items (R$120.65 at All). Total orders Rows in the orders table. This is not the same as order items or orders-with-items (in 2016: 329 orders, 312 with items, 370 items).
Market share Revenue per order Quarter Category revenue divided by total translated item revenue. Category revenue divided by distinct orders, using COUNT(DISTINCT order_id) to avoid fan-out from joins. Calendar quarter of the order purchase timestamp. Market share denominator: the dashboard uses translated item revenue, which gives Health & Beauty 9.39%. Against all item revenue (including untranslated categories) the same figure is 9.26%. Reconciliation: with the year filter on All, every KPI and chart reproduces the reference values for the project (for example GMV R$15,843,553.24, 112,650 order items and 71 translated categories).
Limitations • Lossy category join. The products table has 74 distinct categories but the translation table has 71. Joining on the translation drops 623 products and R$185,049.76 of revenue from the category charts. There are no null category names, so the loss comes from the join and not from missing values. • Partial years. 2016 has only three active months (September, October and December), with no orders in November 2016. 2018 is also incomplete, so its totals and the final quarter should not be read as a full-year result. • GMV includes freight and all order statuses, so it is larger than category revenue, which uses item price only.
Tech Stack Purpose App framework Tools Streamlit Database and queries SQLite with parameterised SQL Data handling Visualisation Deployment Version control
Project Structure
├── app.py
├── analysis.ipynb
├── olist_dataset/
pandas, Plotly, Seaborn, Matplotlib Streamlit Community Cloud Git and GitHub Main Streamlit app (three tabs, one function per chart) Exploratory analysis notebook Olist source data
├── Dashboard screenshots/
Screenshots of the dashboard
├── PROJECT SUMMARY REPORT.pdf Written project summary
├── requirements.txt
├── .gitignore
└── README.md
Getting Started Prerequisites • Python 3.9 or later • pip Run locally
• Clone the repository Python dependencies git clone https://github.com/ProductPerformance/Olist-E-Commerce-Dashboard.git cd Olist-E-Commerce-Dashboard
• (Optional) Create and activate a virtual environment python -m venv venv source venv/bin/activate
• Install dependencies pip install -r requirements.txt
• Launch the app streamlit run app.py On Windows: venv\Scripts\activate The app opens at http://localhost:8501.
Deployment The app is deployed on Streamlit Community Cloud, connected to this repository. Any push to the main branch redeploys it automatically. To deploy your own copy, sign in at share.streamlit.io with GitHub, choose New app, select the repository and branch, set the main file to app.py, and click Deploy.
