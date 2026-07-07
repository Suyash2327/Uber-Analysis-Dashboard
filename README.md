<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/c/cc/Uber_logo_2018.png" alt="Uber Logo" width="200"/>
</p>

<h1 align="center">🚗 Uber Ride Analysis Dashboard</h1>

<p align="center">
  <em>An interactive Power BI dashboard providing executive-level insights into Uber's operational performance — covering bookings, revenue, vehicle distribution, and customer behavior.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Tool-Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
  <img src="https://img.shields.io/badge/Data-CSV-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="CSV"/>
  <img src="https://img.shields.io/badge/Records-150K+-blue?style=for-the-badge" alt="150K+ Records"/>
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed"/>
</p>

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Key Performance Indicators (KPIs)](#-key-performance-indicators-kpis)
- [Dashboard Pages & Screenshots](#-dashboard-pages--screenshots)
- [Dataset Details](#-dataset-details)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Key Insights](#-key-insights)
- [Contact](#-contact)

---

## 📖 About the Project

This project is a comprehensive **Uber Ride Analysis Dashboard** built using **Microsoft Power BI**. It analyzes **150,000+ ride booking records** to uncover actionable insights into ride operations, revenue generation, vehicle performance, and customer behavior patterns across different locations in the Delhi-NCR region.

The dashboard is designed to support **data-driven business decisions** by providing real-time visibility into key operational metrics through an intuitive, multi-page interactive interface.

---

## 📊 Key Performance Indicators (KPIs)

| KPI | Value |
|-----|-------|
| ✅ **Completed Bookings** | 93K |
| ❌ **Lost Bookings** | 57K |
| 💰 **Total Revenue** | ₹52M |
| 📏 **Total Distance Covered** | 2.51M km |
| 📐 **Average Ride Distance** | 24.64 km |
| 👥 **Total Customers** | 104K |
| ⭐ **Avg Customer Rating** | 4.40 |
| 🚘 **Avg Driver Rating** | 4.23 |
| 📍 **Top Pickup Location** | Khandsa (600 bookings) |
| 📍 **Top Drop Location** | Ashram (592 bookings) |

---

## 🖼️ Dashboard Pages & Screenshots

### 1. 🏠 Home Page

The landing page introduces the dashboard with a clean, modern layout. It provides a brief description of the dashboard's purpose and navigation buttons to access all sections — **Overview**, **Vehicle**, **Revenue**, and **Rider**.

<p align="center">
  <img src="SS/1.png" alt="Home Page" width="100%"/>
</p>

**Highlights:**
- Executive overview description of the dashboard
- One-click navigation to all dashboard sections
- Clean, branded Uber design aesthetic

---

### 2. 📋 Overview Page

The Overview page serves as the operational command center, presenting all high-level KPIs at a glance with detailed monthly/quarterly trends.

<p align="center">
  <img src="SS/2.png" alt="Overview Page" width="100%"/>
</p>

**Key Metrics Displayed:**
- **93K** Completed Bookings | **57K** Lost Bookings | **₹52M** Revenue
- **2.51M** Total Distance | **24.64** Avg Distance
- Monthly completed bookings trend (line chart)
- Monthly revenue trend (bar chart)
- Revenue breakdown by vehicle type (horizontal bar chart)
- Booking status breakdown — **Completed**, **Cancelled**, **Incomplete** (donut charts)
- Top Pickup Location: **Khandsa** (600 bookings)
- Top Drop Location: **Ashram** (592 bookings)
- Average Customer Rating: **4.40** | Average Driver Rating: **4.23**
- Vehicle type selector for filtered analysis

---

### 3. 🚗 Vehicle Page

The Vehicle page provides a deep-dive analysis into performance metrics segmented by vehicle type, with quarterly revenue trends and a detailed comparison table.

<p align="center">
  <img src="SS/3.png" alt="Vehicle Page" width="100%"/>
</p>

**Key Metrics Displayed:**
- Quarterly revenue trend by vehicle type (stacked area chart)
- Detailed vehicle performance table including:

| Vehicle | Revenue | Avg Distance | Bookings | Customers | Completed | Lost | Contribution % |
|---------|---------|-------------|----------|-----------|-----------|------|---------------|
| Auto | ₹12.9M | 24.62 | 37,351 | 32,948 | 23,128 | 14,255 | 25% |
| Bike | ₹11.5M | 24.76 | 33,010 | 29,138 | 20,560 | 12,478 | 22% |
| Go Mini | ₹10.3M | 24.61 | 29,748 | 28,358 | 18,529 | 11,252 | 20% |
| Go Sedan | ₹9.4M | 24.61 | 27,107 | 23,330 | 16,666 | 10,457 | 18% |
| Premier Sedan | ₹6.3M | 24.60 | 18,098 | 16,827 | 11,247 | 6,857 | 12% |
| Uber XL | ₹1.5M | 24.40 | 4,447 | 4,447 | 2,783 | 1,666 | 3% |
| **Total** | **₹51.8M** | **24.64** | **148,767** | **104,114** | **92,551** | **56,817** | **100%** |

---

### 4. 💰 Revenue Page

The Revenue page breaks down revenue streams by time period, payment method, vehicle type, and top-spending customers.

<p align="center">
  <img src="SS/4.png" alt="Revenue Page" width="100%"/>
</p>

**Key Metrics Displayed:**
- Monthly & Quarterly revenue trend with toggle (line chart)
- Revenue by Vehicle Type (horizontal bar chart):
  - Auto: ₹13M | Bike: ₹11M | Go Mini: ₹10M | Go Sedan: ₹9M | Premier Sedan: ₹6M | Uber XL: ₹2M
- Revenue by Payment Method (bar chart):
  - **UPI**: ₹23M (highest) | **Cash**: ₹13M | **Uber Wallet**: ₹6M | **Credit Card**: ₹5M | **Debit Card**: ₹4M
- Revenue by Top Customers (horizontal bar chart showing top 8 customer IDs by spend)
- Monthly revenue ranges from ₹3.97M (Jan) to ₹4.57M (Mar)

---

### 5. 🧑‍💼 Rider / Customer Page

The Rider page focuses on customer behavior, trends, and payment preferences to understand the user base.

<p align="center">
  <img src="SS/5.png" alt="Rider Page" width="100%"/>
</p>

**Key Metrics Displayed:**
- **104K** total customers with monthly/quarterly trend toggle
- Monthly customer count trend (area chart) — ranges from 11K to 12.5K per month
- Revenue by Vehicle Type (horizontal bar chart)
- Revenue by Payment Method (bar chart):
  - UPI: ₹23M | Cash: ₹13M | Uber Wallet: ₹6M | Credit Card: ₹5M | Debit Card: ₹4M
- Revenue by Payment Method (horizontal bar chart — alternate view)

---

## 📁 Dataset Details

| Property | Detail |
|----------|--------|
| **File Name** | `rideBookings.csv` |
| **Total Records** | 150,000 |
| **Time Period** | January 2024 – December 2024 |
| **Region** | Delhi-NCR, India |

### Dataset Columns (21 Fields):

| # | Column Name | Description |
|---|------------|-------------|
| 1 | `Date` | Date of the booking |
| 2 | `Time` | Time of the booking |
| 3 | `Booking ID` | Unique identifier for each booking |
| 4 | `Booking Status` | Status — Completed, Cancelled, Incomplete, No Driver Found |
| 5 | `Customer ID` | Unique customer identifier |
| 6 | `Vehicle Type` | Auto, Bike, Go Mini, Go Sedan, Premier Sedan, Uber XL |
| 7 | `Pickup Location` | Ride pickup point |
| 8 | `Drop Location` | Ride drop-off point |
| 9 | `Avg VTAT` | Average Vehicle Turnaround Time |
| 10 | `Avg CTAT` | Average Customer Turnaround Time |
| 11 | `Cancelled Rides by Customer` | Customer-initiated cancellation flag |
| 12 | `Reason for cancelling by Customer` | Customer cancellation reason |
| 13 | `Cancelled Rides by Driver` | Driver-initiated cancellation flag |
| 14 | `Driver Cancellation Reason` | Driver cancellation reason |
| 15 | `Incomplete Rides` | Incomplete ride flag |
| 16 | `Incomplete Rides Reason` | Reason for incomplete ride (e.g., Vehicle Breakdown) |
| 17 | `Booking Value` | Revenue from the booking (₹) |
| 18 | `Ride Distance` | Distance of the ride (km) |
| 19 | `Driver Ratings` | Driver rating (out of 5) |
| 20 | `Customer Rating` | Customer rating (out of 5) |
| 21 | `Payment Method` | UPI, Cash, Uber Wallet, Credit Card, Debit Card |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI"/> | Dashboard creation, data modeling & interactive visualizations |
| <img src="https://img.shields.io/badge/DAX-512BD4?style=flat-square&logo=powerbi&logoColor=white" alt="DAX"/> | Calculated columns, measures & KPI computations |
| <img src="https://img.shields.io/badge/Power%20Query-2B579A?style=flat-square&logo=microsoft&logoColor=white" alt="Power Query"/> | Data extraction, transformation & loading (ETL) |
| <img src="https://img.shields.io/badge/CSV-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="CSV"/> | Raw data source (150K+ records) |
| <img src="https://img.shields.io/badge/Microsoft%20Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel"/> | Data preprocessing & initial exploration |

---

## 📂 Project Structure

```
Uber Analysis Dashboard/
│
├── 📊 UBER DASHBOARD.pbix       # Power BI Dashboard file
│
├── 📁 Data/
│   └── 📄 rideBookings.csv      # Raw dataset (150K+ records)
│
├── 📁 SS/
│   ├── 🖼️ 1.png                 # Home Page screenshot
│   ├── 🖼️ 2.png                 # Overview Page screenshot
│   ├── 🖼️ 3.png                 # Vehicle Page screenshot
│   ├── 🖼️ 4.png                 # Revenue Page screenshot
│   └── 🖼️ 5.png                 # Rider Page screenshot
│
└── 📄 README.md                  # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Free)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Uber-Analysis-Dashboard.git
   ```

2. **Open the dashboard**
   - Launch **Power BI Desktop**
   - Open `UBER DASHBOARD.pbix`

3. **Explore the data**
   - Navigate through the pages using the navigation buttons on the Home page
   - Use filters and slicers to drill down into specific vehicle types, time periods, or locations

---

## 💡 Key Insights

- 📈 **Auto** is the highest revenue-generating vehicle type at **₹13M**, contributing **25%** of total bookings
- 💳 **UPI** dominates payment methods with **₹23M** in revenue — nearly double of Cash (₹13M)
- 📉 **38% of bookings are lost** (57K out of 150K) — a major area for operational improvement
- 📍 **Khandsa** and **Ashram** are the busiest pickup and drop-off points respectively
- ⭐ Customer satisfaction is strong with an average rating of **4.40/5.0**
- 📊 **March** sees the highest revenue at **₹4.57M**, while **January** records the lowest at **₹3.97M**
- 🚗 **Uber XL** has the smallest market share at **3%** but maintains similar average distances as other vehicles

---

## 📬 Contact

If you have any questions, suggestions, or feedback, feel free to reach out!

⭐ **If you found this project helpful, please consider giving it a star!**

---

<p align="center">
  Made with ❤️ using Power BI
</p>
