## The Data

We analyzed 12,330 individual website sessions collected over a one-year period from an online retail platform. Each session captures how visitors interact with the site — including how deeply they browse, how long they stay, and whether they return. Only about 15% of sessions result in a purchase, making it critical to identify high-intent users early.

---

## Key Discoveries

* **Engagement is the strongest predictor of purchase:** Visitors who view more product pages and spend more time on the site are significantly more likely to convert, making browsing depth a key signal of buying intent.
* **High bounce rates signal lost revenue:** Sessions with high bounce and exit rates rarely lead to purchases, indicating that users disengaging early are unlikely to convert.
* **Returning visitors are more valuable:** Repeat visitors convert at a much higher rate than new users, suggesting that familiarity and prior exposure increase trust and purchase likelihood.
* **Most visitors don’t convert:** With only ~15% of sessions resulting in purchases, even small improvements in targeting high-intent users can drive meaningful revenue gains.

---

## Visualizing the Story

![Product engagement and purchase behavior](engagement_chart.png)


*Visitors who purchase consistently engage more deeply with product pages, highlighting the strong relationship between browsing behavior and conversion.*

---

## Prediction Model

A Gaussian Naive Bayes model achieved approximately **87% overall accuracy** on unseen data. More importantly, it correctly identifies about **45% of actual buyers before they complete a purchase**, allowing the business to proactively target high-intent visitors. While the model does generate some false positives, the ability to capture nearly half of potential buyers in advance creates a meaningful opportunity to increase conversions and revenue.

---

## Recommendations

1. **Trigger real-time offers for high-intent visitors:** Use browsing behavior (pages viewed, time spent, low bounce rates) to identify and target likely buyers during their session. Even a small conversion lift among these users could generate dozens of additional purchases per month.

2. **Reduce bounce rates on landing pages:** Optimize entry pages through A/B testing and improved user experience to keep visitors engaged. Retaining even a small percentage of users who would otherwise leave can significantly increase total conversions.

3. **Invest in retargeting returning visitors:** Since returning users convert at higher rates, shifting marketing spend toward remarketing campaigns can improve ROI and drive more efficient growth.

---

## Tools & Techniques

Python | Pandas | Scikit-Learn | Matplotlib | Seaborn | Gaussian Naive Bayes | Google Colab
