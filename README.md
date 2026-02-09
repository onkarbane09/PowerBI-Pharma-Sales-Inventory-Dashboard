This Power BI project was developed for a pharmaceutical client seeking a unified reporting solution to monitor and compare sales metrics with inventory performance across various store types, brands, and products.
The client wanted an intuitive, insight-driven dashboard that enables business teams to track profitability, product movement, and stock efficiency—all within a single interactive report.

To address this requirement, the dashboard integrates multiple perspectives like Sales, Inventory, Detail Analysis, and Top-N Insights using bookmarks and navigation buttons to toggle between pages seamlessly.

The report serves as a key decision-support tool for stakeholders such as Sales Directors, Inventory Managers, Regional Heads, and Finance Teams, ensuring they have data-driven visibility into performance trends, store productivity, and product availability.

**Business Objective** -

- Provide a consolidated view of sales and inventory KPIs to identify performance trends and bottlenecks.

- Enable management to monitor top-performing employees, stores, brands, and customers using dynamic ranking.

- Equip the finance and marketing teams with tools to analyze the effectiveness of discounts, promotions, and pricing strategies.

- Offer store-level and product-level visibility into stock levels, turnover ratios, and sales contribution.

**Data Source & Process Flow** -

Data Source: Transactional sales and inventory data stored in the Microsoft Fabric Lakehouse, integrated directly into Power BI for real-time access and analytics.

Transformation: Power Query used for cleaning, merging, and standardizing tables (Sales, Inventory, Product, Store, Employee, Customer).

Modeling: Implemented a Galaxy Schema with two fact tables (Sales_Fact, Inventory_Fact) connected to multiple dimension tables.

Visualization: Developed using Power BI Desktop, leveraging DAX measures and bookmarks for interactive exploration.

