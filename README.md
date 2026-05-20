# 🛒 Amazon India Apparel Sales Analytics
**Developed by:** Adarsh Dwivedi | Data & Business Analyst

---

##  Project Overview
This project provides a comprehensive analysis of Amazon India's apparel sales performance, fulfillment logistics, and regional demand dynamics during Q2 2022 (April - June). Using advanced data analytics, I processed a transactional dataset of over 1.28 Lakh orders across multiple product categories and Indian states to uncover key business metrics. The final interactive dashboard provides an executive view of revenue trends, helping stakeholders optimize inventory and supply chain logistics.

---

##  Business Problem
In the highly competitive e-commerce fashion segment, managing stockouts and optimizing logistics pathways are critical. This project addresses:
* **Revenue Drivers:** Which product categories (Set, Kurta, Western Dress) contribute the most to the total sales volume?
* **Fulfillment Efficiency:** How do Amazon FBA (Fulfillment by Amazon) and Merchant Self-Ship models compare in distribution?
* **Regional Demand:** Which Indian states and tier-1 cities represent the highest sales density?
* **Size & Style Management:** What are the most preferred apparel sizing constraints (XS to 3XL) driving consumer behavior?

---

##  Visual Intelligence (Dashboard Highlights)
### Executive KPI Summary
* **Total Gross Revenue:** ₹7.85 Crore ($1.05M+)
* **Total Transactions Managed:** 128,949 Orders
* **Average Order Value (AOV):** ₹648.55
* **Total Items Sold:** 116,000+ Units
* **Top Revenue Category:** Apparel Sets (₹3.91 Crore)

### Product & Outlet Analysis
* **Core Logistics Split:** 69.55% Amazon FBA vs. 30.45% Merchant Self-Ship.
* **Customer Segmentation:** 99.32% Business-to-Consumer (B2C) vs. 0.68% Business-to-Business (B2B).

---

##  Methodology & Technical Stack
* **Tools Used:** Python (Pandas, NumPy), Advanced Excel, Power BI / Tableau Desktop.
* **Data Cleaning & Engineering:**
  * **Data Standardization:** Cleaned textual data and handled structural anomalies in shipment status descriptions.
  * **Geographic Sanitization:** Standardized mixed-casing and typos in delivery location names to build a clean `City_Clean` index.
  * **Missing Values:** Addressed missing numerical amounts using cross-reference median strategies to protect financial accuracy.
* **Data Visualization Strategy:**
  * **KPI Scorecards:** For real-time tracking of Total Sales, Total Volume, and AOV.
  * **Donut Charts:** To analyze the percentage share of Fulfillment channels and Customer Segments.
  * **Horizontal Bar Charts:** To visualize the exact conversion rates of apparel categories and sizes.
  * **Geo-Spatial Density Mapping:** To plot sales volume concentration across Indian geographies.

---

##  Key Insights
* **Category Leaders:** `Set` and `Kurta` are the absolute market drivers, collectively generating over **77%** of total business revenue (~₹6.04 Crore).
* **Geographical Hubs:** Maharashtra (₹1.33 Cr) and Karnataka (₹1.04 Cr) are the top-performing states. At the city level, Bengaluru, Hyderabad, and Mumbai drive the highest financial volume.
* **Fulfillment Preference:** Almost **70%** of transactions are completed via Amazon Logistics (FBA), confirming high consumer reliability toward automated platform delivery.
* **Temporal Patterns:** April 2022 marked the peak performance month with over 30,000+ individual orders, showing a gradual seasonal decline through May and June.

---

##  Strategic Recommendations
* **Predictive Stocking:** Maintain a strong inventory cushion for `Set` and `Kurta` categories in regional warehouses before the Q2 summer demand spikes.
* **Sizing Optimizations:** Focus manufacturing pipelines on high-volume sizes (`M`, `L`, and `XL`), while moving extreme sizes (`4XL+`, `Free Size`) to a pull-based demand model.
* **Hub-Centric Logistics:** Establish decentralized fulfillment nodes near heavy conversion clusters like Bengaluru, Hyderabad, and Mumbai to reduce transit time and carriage costs.
* **B2B Expansion:** While retail (B2C) is dominant, look for opportunities to scale bulk corporate B2B purchasing, which currently sits at just 0.68%.

---

##  Project Structure
```text
├── Data/
│   └── sales_dataset.csv          # Cleaned Amazon Sales Dataset (128k+ rows)
├── Dashboard/
│   └── Amazon_sales.png           # Interactive Dashboard Screenshot/Preview
└── README.md                      # Executive Summary & Project Documentation
