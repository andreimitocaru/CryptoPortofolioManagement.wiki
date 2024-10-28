# CryptoPortfolioManagement Blazor Application

The **CryptoPortfolioManagement** Blazor Application is a simulation tool for managing a cryptocurrency investment portfolio. It allows users to select an investment start date, choose a cryptocurrency, and specify an investment amount. The application provides simulated portfolio performance over time, based on historical cryptocurrency data.

### **Key Features**
Investment Start Date:
Users can select a start date for their investment, with a maximum historical start date of January 1st, 2024. This restriction is due to limitations in the demo API key for the Coingecko API, which supplies the historical data.

### **Cryptocurrency Selection:**
The application currently supports investments in the following cryptocurrencies:

* BTC (Bitcoin)
* ETH (Ethereum)
* LTC (Litecoin)
* SOL (Solana)
* XRP (Ripple)

### **Monthly Data Limitation:**
Only the first day of each month is available as a selectable date, as the database stores data for monthly intervals only.

### **Results Table**
After configuring an investment, the application generates a results table that displays the investment's monthly performance, starting from the initial investment date up to the current date. Each row in the table includes:

* **Month**: The month of the investment performance data.
* **Invested Amount**: The original investment amount for that month.
* **Crypto Amount**: Calculated by dividing the invested amount by the historical price of the cryptocurrency on the start date.
* **Current Value**: Calculated by multiplying the crypto amount by the cryptocurrency’s price in that month.
* **ROI (Return on Investment)**: Calculated by subtracting the invested amount from the current value for that month.

### **Portfolio Summary**
Below the results table, three summary values are displayed:

* **Total Invested Amount**: The cumulative amount invested across all selected months, as specified.
* **Total Value Today**: The total value of the portfolio today, calculated by summing the current value of each cryptocurrency based on the latest prices.
* **Overall ROI**: Calculated as 
(
Total Value Today
−
Total Invested Amount
)
/
Total Invested Amount
(Total Value Today−Total Invested Amount)/Total Invested Amount, representing the portfolio’s total return.

### **Data Handling**
The application seeds cryptocurrency price data upon startup if no prior price history exists in the database. This ensures that historical data is available for simulation from the selected start dates. The portfolio or the investment data is not stored into the database.