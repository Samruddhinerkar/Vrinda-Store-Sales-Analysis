Vrinda Store Sales Analysis (2026)
An Excel data analysis project on one year of sales data from Vrinda Store, an Indian clothing brand that sells through online marketplaces. The raw order file was cleaned, summarised with pivot tables and turned into an interactive dashboard that answers the store's business questions on a single screen.
Author: Samruddhi Nerkar
Tool used: Microsoft Excel
Data period: January to December 2026
BUSINESS QUESTION
What should Vrinda Store do to grow its sales in the coming year?
To answer it, the data was broken down by month, gender, age group, state, sales channel and order status.
DASHBOARD
Three slicers, Month, Category and Channel, are linked to all six charts, so the entire dashboard refreshes with one click.
KEY FIGURES
Total sales: Rs 2,11,76,377
Total orders: 31,047
Average order value: Rs 682
Orders delivered: 28,641 (92.25%)
Sales from top 8 states: Rs 1,43,30,266 (67.7%)
Sales to women: Rs 1,35,62,773 (64%)
Sales to men: Rs 76,13,604 (36%)
DATASET
The dataset is the internal order record of Vrinda Store for 2026, containing 31,047 rows.
Order ID - Unique ID per order, used to count orders
Amount - Order value in rupees, used to calculate sales
Date / Month - Date the order was placed
Gender - Male or Female
Age / Age Group - Customer age, grouped into Teenager, Adult, Senior
State - Delivery state
Channel - Amazon, Flipkart, Myntra, Ajio, Meesho, Nalli, Others
Category - Saree, Kurta, Top, Set, Blouse, Bottom, Ethnic Dress, Western Dress
Status - Delivered, Returned, Cancelled, Refunded
Workbook sheets: Vrinda Store (cleaned data), States, Age and Gender, Channels, MEN vs WOMEN, Order Status, Dashboard Store 2026
PROCESS
Data cleaning - removed blank rows and duplicate order records
Date handling - corrected the date column and derived a Month column
Age grouping - grouped ages into Teenager, Adult and Senior
Standardisation - made State, Channel and Category values consistent
Pivot tables - one pivot table per business question
Charts - column, bar, line and pie charts built from each pivot
Dashboard - all charts placed on one sheet and connected to slicers
ANALYSIS AND FINDINGS
Monthly trend
March was the strongest month for both sales and orders, and Q1 (January to March) was the best quarter. Sales decline gradually from April and stay lowest between September and December, with November the weakest month.
Gender
Women generate 64% of sales value and place 69.42% of orders. Men place only 30.58% of orders but contribute 36% of the value.
Derived insight: average order value works out to roughly Rs 802 for men against Rs 629 for women. Male customers are fewer but spend more per order. This is not visible anywhere on the dashboard, it comes from combining the gender sales pivot with the age and gender order pivot.
Age group
Adult - Men 14.72%, Women 32.93%, Total 47.65%
Teenager - Men 9.95%, Women 22.79%, Total 32.74%
Senior - Men 5.91%, Women 13.70%, Total 19.61%
Total - Men 30.58%, Women 69.42%, Total 100%
Top 8 states
Maharashtra - 29,90,221
Karnataka - 26,46,358
Uttar Pradesh - 21,04,659
Telangana - 17,12,439
Tamil Nadu - 16,78,877
Delhi - 12,66,328
Kerala - 10,08,940
West Bengal - 9,22,444
Maharashtra, Karnataka and Uttar Pradesh alone contribute Rs 77,41,238, more than half of the top state total.
Channels
Amazon (35%), Myntra (23%) and Flipkart (22%) together handle 80% of all orders. Ajio, Meesho, Nalli and Others make up the remaining 20%.
Order status
Delivered - 28,641 orders - 92.25%
Returned - 1,045 orders - 3.37%
Cancelled - 844 orders - 2.72%
Refunded - 517 orders - 1.67%
Total - 31,047 orders - 100%
RECOMMENDATIONS
Target women aged 20 to 49 - women place 69.42% of orders and adults are the largest age group, so campaigns should mainly speak to them.
Focus the budget on three channels - Amazon, Myntra and Flipkart bring 80% of orders. Better listings, sponsored ads and faster delivery here give the quickest return.
Push harder in the top states - Maharashtra, Karnataka and Uttar Pradesh generate Rs 77.4 lakh. Regional and festival campaigns should be concentrated here.
Fix the weak second half - sales fall from September to December. Festival discounts, combo offers and new arrivals can lift the annual total.
Do not ignore men - men spend Rs 802 per order against Rs 629 for women, so a small menswear or gifting range is worth testing.
Clean the source data - a few broken date values create a meaningless 07-11-1901 category on the monthly chart and should be corrected at source.
LIMITATIONS
Only one year of data, so seasonal patterns cannot be confirmed against previous years.
No cost or profit column, so only revenue could be analysed, not profitability.
Reasons for returns and cancellations are not recorded, so the 7.75% of unsuccessful orders could not be explained.
The monthly pivot chart has no data labels, so month level figures in the deck are read from the chart scale and are approximate. All other figures are exact.
