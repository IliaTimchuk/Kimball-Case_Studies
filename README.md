# Kimball Case Studies

I've built a series of projects based on the case studies in [*The Data Warehouse Toolkit*, 2nd edition][book] by Ralph Kimball and Margy Ross. My goal was to explore different approaches to data warehousing, including Kimball, Inmon, and medallion architectures.

Each project uses synthetic source data with data quality issues and ends up with cleaned data marts.

| Chapter | Project | Architecture | Database |
| --- | --- | --- | --- |
| 2 | [Retail Sales][retail] | Medallion | PostgreSQL |

[book]: ./Ralph_Kimball_Margy_Ross-The_Data_Warehouse_Toolkit-EN.pdf
[retail]: https://github.com/IliaTimchuk/Kimball-Retail_Sales
