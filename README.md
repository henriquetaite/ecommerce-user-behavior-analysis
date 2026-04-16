# E-commerce User Behavior & Conversion Analysis

## Overview

This project analyzes user behavior in an e-commerce environment, focusing on conversion performance and interaction patterns throughout the purchasing journey.

The objective is to understand how users move from product views to purchases, identify potential friction points, and generate insights to support data-driven decision-making.

---

## Project Scope

This analysis is based on December 2019 data from a multi-category e-commerce platform.

---

## Dataset

The dataset contains event-level data representing user interactions, including:

- Product views
- Add-to-cart actions
- Remove-from-cart actions
- Purchases

Each row represents a user interaction with a product.

> Note: Due to dataset limitations, it was not possible to track full user sessions to calculate true cart abandonment.

---

## Tools & Technologies

- Power BI  
- DAX (Data Analysis Expressions)  
- Data Modeling  

---

## Key Metrics

- Conversion Rate  
- Total Events  
- Total Users  
- Total Purchases  
- Total Revenue  

---

## Dashboard Overview

This page presents high-level KPIs and the main conversion funnel, providing a clear view of user progression across the purchasing journey.

![Overview](images/overview.png)

---

## User Behavior Analysis

This page explores user interaction patterns, focusing on how users engage with cart-related actions before completing a purchase.

![Behavior](images/behavior.png)

---

## Key Insights

### 1. View → Cart Conversion

A significant portion of product views results in cart additions, suggesting an effective transition from user interest to purchase intent.

---

### 2. Cart → Purchase Drop-off

Despite a strong volume of cart additions, the number of completed purchases is considerably lower, indicating a major drop-off at the final stage of the funnel.

This suggests potential friction during the checkout or decision-making process.

---

### 3. Cart Interaction Behavior

The number of remove-from-cart events is relatively high compared to cart additions, indicating frequent adjustments in user behavior.

This may reflect product comparison, indecision, or friction in the selection process.

---

## Important Notes

- Remove-from-cart and purchase events are not mutually exclusive and may occur within the same user session.  
- Therefore, remove-from-cart events should not be interpreted as confirmed cart abandonment.  
- Due to the dataset structure, it was not possible to accurately calculate true cart abandonment.

---

## Conclusion

The analysis reveals strong initial engagement, with a large number of users progressing from product views to cart additions.

However, a significant drop-off occurs at the final stage of the funnel, where relatively few users complete a purchase.

Additionally, frequent remove-from-cart events suggest user hesitation or adjustment behavior during the selection process.

These findings indicate potential friction in the decision or checkout phase, highlighting an opportunity to improve conversion performance through a more optimized purchasing experience.

---

## Dashboard File

The Power BI (.pbix) file is available upon request.
