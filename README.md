# Hotel Reservations Dashboard

A comprehensive Power BI analytics dashboard designed to transform hotel booking data into actionable business intelligence. This project enables hospitality teams to monitor performance metrics, track customer behavior, and make data-driven decisions to optimize occupancy and revenue.

## 📊 Project Overview

The Hotel Reservations Dashboard provides real-time insights into booking patterns, customer preferences, and operational performance. By analyzing reservation data, this dashboard helps hotel management teams understand booking trends, optimize pricing strategies, and improve customer satisfaction.

**Perfect for:** Hotel managers, revenue managers, marketing teams, and business analysts seeking to understand booking dynamics and guest behavior.

## 🎯 Key Insights & Metrics

The dashboard delivers answers to critical business questions:

- **Total Bookings**: Track the volume of reservations during a selected period
- **Cancellation Rate**: Monitor the percentage of cancelled bookings to identify trends and implement retention strategies
- **Revenue Analysis**: Understand total revenue generated and revenue patterns over time
- **Average Room Rate (ADR)**: Analyze pricing performance and room rate trends
- **Total Room Nights**: Measure occupancy levels and capacity utilization
- **Guest Preferences**: Identify whether guests prefer weekday or weekend stays
- **Booking Lead Time**: Analyze how far in advance customers book to optimize marketing campaigns
- **Customer Loyalty Segments**: Track distribution across loyalty levels and identify high-value customer segments
- **Loyalty by Booking Type**: Cross-analyze customer loyalty with different booking patterns

## 📈 Dashboard Features

### Core Visualizations
- **Hotel Stay Trends**: Time-series analysis of booking patterns and seasonal fluctuations
- **Weekday vs Weekend Bookings**: Comparative analysis of booking distribution across the week
- **Customer Loyalty Distribution**: Breakdown of guest segments by loyalty status
- **Loyalty Level by Booking Type**: Segmented view of customer loyalty across different booking categories
- **Booking Lead Time Analysis**: Distribution of advance booking windows to identify planning behavior
- **Revenue Metrics**: KPI cards displaying critical financial indicators
- **Cancellation Rate Analysis**: Visual tracking of cancellations and their impact

### Interactive Features
- **Date Range Filtering**: Analyze data for custom time periods
- **Dynamic Slicers**: Filter by booking type, loyalty status, and other dimensions
- **Drill-Down Capabilities**: Explore data from summary to granular detail
- **KPI Indicators**: Quick reference metrics for executive-level insights

## 🔧 Data Source

This dashboard is built on hotel reservation data provided via Excel spreadsheet (`reservations_Data_Set.xlsx`). The dataset includes:

- **Reservation Details**: Booking dates, check-in/check-out dates, length of stay
- **Financial Data**: ADR (Average Daily Rate), total revenue, deposit amounts
- **Guest Information**: Customer type, country of origin, booking channel
- **Operational Data**: Room type, meal plan, parking requirements
- **Customer Status**: Repeat guest status, customer loyalty information
- **Booking Patterns**: Lead time (days between booking and arrival), advance purchase windows
- **Cancellations**: Cancellation status and timing

## 🚀 Getting Started

### Prerequisites
- **Power BI Desktop** (latest version recommended)
- **Microsoft Excel** or compatible spreadsheet application
- The data source file: `reservations_Data_Set.xlsx`

### Installation & Setup

1. **Clone or Download** the repository
   ```bash
   git clone https://github.com/shambhaviprabhu/hotel-reservations-powerbi.git
   cd hotel-reservations-dashboard
   ```

2. **Open the Power BI File**
   - Launch Power BI Desktop
   - Open `Reservation_Report.pbix`

3. **Connect to Data Source**
   - Ensure `reservations_Data_Set.xlsx` is in the project folder
   - If prompted, refresh the data connection
   - Allow Power BI to load and transform the data

4. **Verify Dashboard**
   - All visualizations should populate with data
   - Test filters and slicers to ensure interactivity
   - Customize date ranges as needed

### Updating with New Data

1. Replace the old `reservations_Data_Set.xlsx` with updated data
2. Maintain the same column structure and naming
3. Refresh the Power BI dataset: **Home** → **Refresh** or press **F5**
4. Verify all visualizations update correctly

## 📋 Data Structure

The Excel dataset includes the following key columns:

| Column | Description |
|--------|-------------|
| `arrival_date` | Date of guest check-in |
| `booking_date` | Original date of reservation |
| `lead_time` | Days between booking and arrival |
| `adr` | Average Daily Rate (nightly room rate) |
| `total_revenue` | Total revenue from the reservation |
| `is_cancelled` | Booking cancellation status (Yes/No) |
| `hotel` | Hotel property identifier |
| `customer_type` | Guest type (Transient, Contract, Transient-Party, Group) |
| `booking_type` | Channel through which booking was made |
| `country` | Guest country of origin |
| `customer_loyalty` | Loyalty program membership status |
| `nights_stayed` | Total number of nights booked |
| `meal_plan` | Meal package included with booking |

*Note: Column names may vary; verify against your specific dataset.*

## 💡 Use Cases

- **Revenue Management**: Optimize pricing based on booking lead times and seasonal trends
- **Marketing Strategy**: Time campaigns based on booking patterns and customer segments
- **Forecasting**: Predict future bookings and cancellations using historical trends
- **Customer Segmentation**: Target loyalty programs to high-value customer segments
- **Operational Planning**: Adjust staffing and resources based on occupancy forecasts
- **Performance Tracking**: Monitor KPIs against targets and year-over-year comparisons

## 🔐 Privacy & Data Handling

This dashboard contains sensitive business data. Ensure:
- Access is restricted to authorized personnel only
- Data is stored securely with appropriate backups
- Comply with any data protection regulations (GDPR, CCPA, etc.)
- Anonymize guest data where appropriate for external reporting

## 🤝 Contributing

Contributions are welcome! To improve the dashboard:

1. Create a new branch for your feature or improvement
2. Make changes to the Power BI model or add new visualizations
3. Test thoroughly with sample data
4. Submit a pull request with a clear description of changes
5. Document any new measures, calculated columns, or data transformations

### Enhancement Ideas
- Add predictive analytics for no-show forecasting
- Implement RFM (Recency, Frequency, Monetary) analysis
- Create drill-through pages for detailed guest profiles
- Add benchmarking against industry standards
- Develop mobile-optimized report views

## 👥 Support & Questions

For questions or issues:
- **Open an Issue**: Create a GitHub issue with detailed description
- **Documentation**: Review the analysis document for methodology
- **Data Questions**: Verify data structure and column mappings

### 📊 Quick Stats
- **Dataset**: Hotel reservations spanning multiple years
- **Records**: Thousands of booking transactions
- **Visualizations**: 8+ interactive dashboards
- **Key Metrics**: 15+ KPIs tracked in real-time
- **Update Frequency**: [Weekly/Monthly/Real-time]

**Last Updated**: July 2026  
**Power BI Version**: Microsoft Power BI Desktop 2.155.756.0 64-bit (June 2026)
**Data Format**: Excel (.xlsx)

