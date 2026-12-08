# Wholesale-Customer-Segmentation
Customer segmentation using K-Means clustering in R to identify purchasing behaviors and support inventory planning and business strategies.

# Wholesale Customer Segmentation Using K-Means Clustering

**Author:** Quynh Nguyen  
**Tools:** R, RStudio, R Markdown  
**Method:** Unsupervised Machine Learning

## 1. Problem Statement

Every customer will have different purchasing behaviors and product demands. Understanding these differences is important for wholesale distributors because it will allow them to improve the marketing strategies, the inventory management, and customer satisfaction.

The purpose of this analysis is to apply K-means clustering to the Wholesale Customers Dataset to identify customer segments based on their annual spending across six product categories: Fresh, Milk, Grocery, Frozen, Detergents_Paper, and Delicatessen. By doing this, wholesalers can better understand purchasing behaviors among customers, develop targeted marketing strategies and improve inventory planning.

## 2. Data Source and Description

- **Source:** [UCI Machine Learning Repository – Wholesale Customers](https://doi.org/10.24432/C5030X)
- **Observations:** 440 customers
- **Variables:** 8
- **Missing values:** 0
- **Duplicate records:** 0

The six spending variables used for clustering are:

- Fresh
- Milk
- Grocery
- Frozen
- Detergents and Paper
- Delicassen

Channel and Region were excluded from the clustering calculations because they represent categorical customer characteristics.

## 3. Data Mining Operations

### Data Cleaning and Preparation

- Examined data structure and summary statistics.
- Checked for missing values and duplicate records.
- Identified potential outliers using boxplots.
- Retained outliers to preserve high-spending customer profiles.
- Applied log transformation to reduce right-skewness.
- Standardized spending variables to ensure comparable scales.

### Exploratory Data Analysis

- The spending distribution histograms show that annual spending across 6 product categories is positively skewed.

 ![Customer Spending](Customer%20spending.png)
 
 

- #The correlation heatmap demonstrates several relationships between customer 
spending categories.


![Correlation Heatmap](Correlation%20heatmap)


Grocery and Detergents_Paper have the strongest positive correlation (r = 0.92), indicating that customers who spend more on groceries also tend to spend more on detergents and paper products.


### Algorithm Selection

This analysis used K-Means clustering because the objective was to discover customer segments without predefined labels or a target variable.

The elbow method and silhouette method were used to determine an appropriate number of clusters.

#### Elbow Method

![Elbow Method](Elbow)

The elbow method suggests that K = 3 is a reasonable choice because the reduction in within-cluster variation begins to diminish after three clusters.


#### Silhouette Method

![Silhouette Method](Silhouette%20Method)

The silhouette method identified K = 2 as the best option with the highest average silhouette score of approximately 0.29. Therefore, K = 2 was selected for the final model.


### R Libraries

| Library | Purpose |
|---|---|
| ggplot2 | Data visualization |
| dplyr | Data manipulation and summarization |
| tidyr | Data restructuring |
| cluster | Silhouette analysis |
| stats | K-Means clustering, standardization, and PCA |

## 4. Model Outputs and Business Insights

### Model Performance

| Metric | Result |
|---|---:|
| Number of clusters | 2 |
| Average silhouette score from model selection | 0.2903 |
| Total within-cluster sum of squares | 1,839.87 |
| Between-cluster variation ratio | 30.15% |

### Customer Segments

| Segment | Customers | Percentage | Purchasing Characteristics |
|---|---:|---:|---|
| Cluster 1 | 252 | 57.3% | Higher spending on Fresh and Frozen products |
| Cluster 2 | 188 | 42.7% | Higher spending on Milk, Grocery, and Detergents and Paper |


![K-Means Customer Segmentation](K%20means)


### Average Annual Spending by Cluster

| Product Category | Cluster 1 | Cluster 2 |
|---|---:|---:|
| Fresh | 13,973 | 9,356 |
| Milk | 2,402 | 10,346 |
| Grocery | 2,919 | 14,697 |
| Frozen | 3,706 | 2,222 |
| Detergents and Paper | 492 | 6,085 |
| Delicassen | 1,038 | 2,177 |

### Key Business Insights

 Cluster 1 contains 252 customers (57.3%) who have higher spending on Fresh and Frozen products, while spending on Milk, Grocery, and Detergents_Paper
 is below average. Cluster 2, however, contains 188 customers (42.7%) and shows higher spending on Milk, Grocery, and Detergents_Paper, with lower spending on Fresh and Frozen products. This analysis provides a useful starting point for understanding wholesale customer purchasing behavior and suggests that businesses should have differentiated inventory planning and marketing strategies for each customer segmentation. 

### Business Recommendations

For each customer segment, Wholesale distributors should develop different p
romotional strategies. For Cluster 1, promotions could focus on Fresh and Fro
zen products while giving more bundled offers to Milk, Grocery, detergents_pa
per for cluster 2. These strategies could improve marketing relevance and enc
ourage repeat purchases. 
 
The differences in purchasing patterns could also help the wholesalers impro
ve planning. The demand for Fresh and Frozen products should be prioritized a
nd monitored carefully for cluster 1, especially because these categories may
 require special storage and careful inventory management. For Cluster 2, dis
tributors should focus on maintaining reliable availability of Grocery, Milk,
 and Detergents_Paper products. These strategies will help reduce stockouts a
nd excess inventory. 
 
The identified clusters could also allow the wholesalers to support more per
sonalized customer service. Sales teams could tailor recommendations and comm
unication about the products based on each segment's purchasing patterns. How
ever, individual customer purchasing histories should also be considered beca
use not every customer within a cluster has identical needs. 

## 5. Limitations and Challenges

The average silhouette of approximately 0.29 indicates that the clusters are not strongly separated and some customers may have overlapping purchasing behaviors. Besides that, only 30.15% of total variation is explained by differences between clusters. The dataset also does not provide detailed information about purchasing frequency, seasonal demand, or customer profitability. Annual spending itself may not fully represent individual customer needs.

## 6. Conclusion

The project achieved its objectives of identifying two broad customer segments with different purchasing behaviors. The results provided a useful starting point for targeted marketing, inventory planning, and customer relationship management. However, the weak cluster separation demonstrated that additional information and analysis should be considered before transforming it into major business decisions.

## Project Files

- [Complete Project Report (PDF)](K-means-cluster-analysis.pdf)
- [R Markdown Source Code](K-means%20cluster%20analysis.Rmd)
- [Wholesale Customers Dataset](Wholesale%20customers%20data.csv)

## References

- Cardoso, M. (2013). Wholesale Customers. UCI Machine Learning Repository. https://doi.org/10.24432/C5030X
- DataCamp. K-Means Clustering in R: A Step-by-Step Guide. https://www.datacamp.com/tutorial/k-means-clustering-r
