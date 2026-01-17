# NCR Ride Bookings Visualization - Final Project

A comprehensive Power BI dashboard for analyzing ride booking data in the National Capital Region (NCR), India. This project provides insights into ride bookings, cancellations, customer behavior, driver performance, and revenue metrics.

## 📊 Project Overview

This Power BI visualization project analyzes ride booking data to provide actionable insights for a ride-sharing service operating in the NCR region. The dashboard includes metrics on booking status, vehicle types, customer and driver ratings, cancellation patterns, payment methods, and revenue analysis.

## 📁 Project Structure

```
Final Project/
│
├── FinalProject.pbix          # Main Power BI dashboard file
│
└── archive/                     # Archive folder containing previous versions and resources
    ├── Dasboard.gif            # Dashboard demonstration/animation
    ├── ncr_ride_bookings.csv   # Source data file
    └── Uber.pbix               # Previous version of the dashboard
```

## 📈 Data Source

The project uses the `ncr_ride_bookings.csv` dataset which contains the following fields:

### Key Data Fields

- **Booking Information**
  - Date, Time
  - Booking ID
  - Booking Status (Completed, Cancelled by Customer, Cancelled by Driver, No Driver Found, Incomplete)
  - Customer ID

- **Ride Details**
  - Vehicle Type (eBike, Go Sedan, Auto, Premier Sedan, Bike, Go Mini, Uber XL)
  - Pickup Location
  - Drop Location
  - Ride Distance
  - Booking Value

- **Performance Metrics**
  - Avg VTAT (Vehicle Time at Arrival)
  - Avg CTAT (Customer Time at Arrival)
  - Driver Ratings
  - Customer Rating

- **Cancellation Analysis**
  - Cancelled Rides by Customer (with reasons)
  - Cancelled Rides by Driver (with reasons)
  - Incomplete Rides (with reasons)

- **Payment Information**
  - Payment Method (UPI, Cash, Debit Card, Credit Card, Uber Wallet)

## 🚀 Getting Started

### Prerequisites

- **Power BI Desktop** (latest version recommended)
  - Download from: [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/)

### Installation & Usage

1. **Clone or download** this repository to your local machine

2. **Open Power BI Desktop**

3. **Open the dashboard**
   - Navigate to `FinalProject.pbix`
   - Double-click to open in Power BI Desktop

4. **Connect to data source** (if needed)
   - If the data connection is broken, update the data source path to point to `archive/ncr_ride_bookings.csv`
   - Go to: Home → Transform Data → Data Source Settings
   - Update the path to the CSV file location

5. **Refresh the data** (optional)
   - Click "Refresh" in the Home ribbon to reload data from the source

## 📊 Dashboard Features

The Power BI dashboard provides comprehensive analytics including:

- **Booking Status Overview**: Visual breakdown of completed, cancelled, and incomplete rides
- **Vehicle Type Analysis**: Performance metrics by vehicle category
- **Geographic Insights**: Pickup and drop location patterns across NCR
- **Cancellation Analysis**: Reasons for cancellations by customers and drivers
- **Revenue Metrics**: Booking value and distance analysis
- **Rating Analysis**: Driver and customer satisfaction metrics
- **Payment Method Trends**: Payment preference analysis
- **Time-based Analysis**: Temporal patterns in bookings

## 🔍 Key Insights

The dashboard enables analysis of:

- **Operational Efficiency**: VTAT and CTAT metrics for service quality
- **Customer Behavior**: Cancellation patterns and reasons
- **Driver Performance**: Ratings and cancellation trends
- **Revenue Optimization**: Booking values and distance correlations
- **Service Coverage**: Geographic distribution of rides
- **Payment Preferences**: Most popular payment methods

## 📝 Notes

- The dataset contains ride booking records from the NCR region
- Data includes various vehicle types and booking statuses
- The dashboard is designed for interactive exploration and analysis
- Previous versions are archived in the `archive/` folder

## 🛠️ Technical Details

- **Tool**: Microsoft Power BI Desktop
- **Data Format**: CSV (Comma-separated values)
- **Data Size**: Large dataset with multiple records
- **Visualization Type**: Interactive dashboard with multiple visualizations

## 📄 License

This project is for educational/analytical purposes.

## 👤 Author

Final Project - Visualization Course

---

**Note**: Ensure you have the latest version of Power BI Desktop installed to view all features and visualizations properly. If you encounter any issues with data connections, update the data source path in Power BI Desktop's data source settings.
