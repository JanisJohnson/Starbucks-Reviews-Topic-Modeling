

# ☕ Starbucks Reviews – Topic Modeling

This project applies **Natural Language Processing (NLP)** and **Latent Dirichlet Allocation (LDA)** to analyze Starbucks customer reviews.
By preprocessing text, generating word clouds, extracting latent topics, and visualizing their distribution, the project reveals key customer concerns such as **coffee taste, service quality, and pricing**.

---

## 🚀 Project Workflow

### 1️⃣ Text Preprocessing

* Cleaned the reviews (removed punctuation, stopwords, numbers).
* Tokenized into words for further analysis.
* ✅ *Example:* `"The coffee was amazing!!!"` → `['coffee', 'amazing']`

---

### 2️⃣ WordCloud of All Words

* Visualized the most frequent words across all reviews.
* Helps identify key terms at a glance.
* ✅ *Example:* Bigger “coffee” = appears most often.

---

### 3️⃣ Bag-of-Words Representation

* Converted tokenized reviews back into text.
* Used **CountVectorizer** to create a document-term matrix.
* ✅ *Example:* `"coffee good service"` → `[coffee:1, good:1, service:1]`

---

### 4️⃣ Topic Modeling with LDA

* Applied **Latent Dirichlet Allocation (LDA)** to discover hidden topics.
* ✅ *Example Topics:*

  * Topic 0 → `{coffee, latte, drink}` → **Drinks**
  * Topic 1 → `{service, staff, friendly}` → **Customer Service**

---

### 5️⃣ Extracting Top Words per Topic

* Displayed the top 10 keywords for each topic.
* ✅ *Example:*

  * Topic 0: *coffee, latte, starbucks, drink* → **Drinks**
  * Topic 1: *service, staff, helpful, time* → **Customer Service**

---

### 6️⃣ Document–Topic Distribution

* Represented each review as a mixture of topics.
* ✅ *Example:*

  * Review 1 → 70% Topic 0 (*Drinks*), 20% Topic 1 (*Service*)
  * Review 2 → 10% Topic 0, 80% Topic 1

---

### 7️⃣ Assigning Dominant Topic

* Assigned each review the **topic with the highest probability**.
* ✅ *Example:* Review → Dominant Topic = **Service**

---

### 8️⃣ Visualizing Topic Distribution

* Created **bar and pie charts** to show how topics are distributed across reviews.
* ✅ *Example Result:*

  * Drinks → 40%
  * Service → 30%
  * Pricing → 15%
  * Store Experience → 10%
  * Mobile App → 5%

---

### 9️⃣ Insights & Conclusion

* Most reviews discuss **coffee & drinks**, followed by **service quality**.
* Pricing concerns appear frequently, while store atmosphere and mobile app are less discussed.
* ✅ *Business Insight:* Customers love Starbucks coffee but mention pricing and service as key improvement areas.

---

## 📊 Key Takeaways

* Applied **NLP + Topic Modeling (LDA)** on real customer reviews.
* Extracted and **interpreted meaningful topics**.
* Quantified customer concerns and **visualized them clearly**.
* Produced **business-ready insights** for Starbucks.

---

