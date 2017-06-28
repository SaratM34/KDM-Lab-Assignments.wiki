**Name:** Mudunuri Sri Sai Sarat Chandra Varma <br />
**ClassId:** 14 <br />

**Objective:** The objective of this lab assignment is to create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 2. Question Answering system should be able to enrich the questions and answers based TF-IDF, W2V and N-Gram approaches.


### 1.In Class Question

**Question 1:** 

Generate the output (changes or transformations in the data) manually when the following tasks are applied on the input text. Show your output in details.

**Input:** <br />
Doc#1: The dog saw John in the park<br />
Doc#2: The little bear saw the fine fat trout in the rocky brook.<br />
Doc#3: The dog started chasing John.<br />
Doc#4: The little bear caught a fish in the rocky brook.<br />

**Tasks:**<br />
a.Find out the top TF-IDF words for the above input.<br />
b.Find out the top TF-IDF words for the lemmatized input<br />
c.Find out the top TF-IDF words for the n-gram based input.<br />

**a.Find out the top TF-IDF words for the above input.**

**Answer:** The below are the top TF-IDF words for the give input.

* Fat
* Finr
* Park
* Caught
* Chasing
* Started
* Trout
* Fish
* Saw
* Rocky
* Little
* Brook
* Bear
* Dog
* John

**b.Find out the top TF-IDF words for the lemmatized input**

**Answer:** The below are the top TF-IDF words for the lemmatized input.

* fat
* fine
* park
* catch
* chase
* start
* trout
* fish
* see
* rocky
* little
* brook
* bear
* dog
* John

**c.Find out the top TF-IDF words for the n-gram based input.**

**Answer:** The below are the topTF-IDF words for n-gram based input.

* chase
* fat
* park
* a
* chase
* Fine
* fish
* Catch
* start
* fine
* park
* fish
* trout
* fat
* brook
* trout
* catch
* start
* rocky
* John

**Draw Map-Reduce Diagram for the TF-IDF and W2V (similar to Lab2)**

* Map-Reduce Diagram for the TF-IDF 
![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/tfidfil.PNG)

* Map-Reduce Diagram for the W2V
![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/w2vin.PNG)

### Question 2:

Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words <br />
a.Try without NLP<br />
b.Try with Lemmatization<br />
c.Try with NGrams.<br /> 
Compare the results from (a) , (b) and (c)<br />

**a. Try without NLP**: The below are the WORD2VEC(W2V) synonyms for the Top TF-IDF words.

**Answer:**

* Reading DataSet:

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/readdataset.PNG)

* Top TF-IDF Words: 

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/toptfidf.PNG)

* Finding W2V synonyms for Top TF-IDF words without CoreNLP:

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/w2v1.PNG)

* **b.Try with Lemmatization**

**Answer:**


* Top TF-IDF Words: 

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/toptfidf.PNG)

* Finding W2V synonyms for Top TF-IDF words with lemmatization:

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/w2v2.PNG)


* **c.Try with NGrams.:**

**Answer**

* Top TF-IDF Words: 

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/toptfidf.PNG)

* Finding W2V synonyms for Top TF-IDF words with N-grams:

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/w2v3.PNG)

**Compare the results from (a) , (b) and (c):** By comparing the outputs from W2V without NLP, with lemmatization and N-gram we can observe that the words are filtered after using the top TF-IDF words as input and after implementing these the ouputs for the questions are much more accurate than previous i.e without TF-IDF or N-gram.

### 3.Take home Question

Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 2. Question Answering system should be able to enrich the questions and answers based TF-IDF, W2V and N-Gram approaches. Use the diagram to guide you.

### Question Answering with enrinched questions and answers using TF-IDF, W2V:

* Using TF-IDF, W2V and N-gram to enrich the questions and answers: 

Processed the documents for term frequency and inverse document frequency and filtered the top TF-IDF words and enriched both question and answers. The filtered top TF-IDF words are given for W2V and N-gram to get synonyms for the top TF-IDF words. When the question is asked the answers are processed from the set of the top TF-IDF words after processing and answers are outputted.

The following are the code snippets for TF-IDF, W2V and N-gram:

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/3gtfidf.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/3ngram.PNG)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/3w2v.PNG)

**Question 1:** 

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/q1.PNG)

**Question 2:**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/q2.PNG)

**Question 3:**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/q3.PNG)

**Question 4:**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/q4.PNG)

**Question 5:**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%203/Documentation/q5.PNG)





