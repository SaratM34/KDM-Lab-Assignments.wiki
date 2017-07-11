**Name:** Mudunuri Sri Sai Sarat Chandra Varma <br />
**Class Id:** 14 <br />

**Objective:** The objective of this lab is to enhance your question answering system (from lab 4) using the classification/clustering techniques with your datasets (questions and answers) by following steps in task(1) using our own data and yahoo question answering dataset and report the results and also to enrich the question answering system using machine learning approaches (clustering and classification).

### 1.In Class Question

**Write a simple spark program to conduct clustering and classification techniques with the datasets (questions and answers) as part of your question answering system.**

* **Dataset:Your own dataset:**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/owndata.PNG)

* **Conduct  and compare K-Means vs LDA:**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/kmean1.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/ldacomp.PNG)

* **Conduct and compare Different Feature Vectors:**

**1) FV1: Data => NLP => TF==> Feature Vector** 

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/lemma1.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/tf.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/rf1.PNG)

**2) FV2: Data => NLP => TFIDF => Feature Vector**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/lemma1.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/tf.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/idf.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/nb.PNG)

**3) FV3: Data => TFIDF  => Feature Vector**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/tf.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/idf.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/DT.PNG)

**Conduct and compare the following Classification Algorithms using different feature vectors (FV1, FV2, FV3)**

**1) Random Forest**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/rf1.PNG)

**2) Naïve Bayes** 

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/nb.PNG)

**3) Decision Tree**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%205/Documentation/DT.PNG)

### 2.Take home Question