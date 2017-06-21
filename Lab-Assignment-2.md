**Name:** Mudunuri Sri Sai Sarat Chandra Varma <br />
**ClassID:** 14 <br />
**Mail:** smyx4@mail.umkc.edu <br />

**Objective:** The objective of this lab is to Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.

## In Class Questions:

**1) Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.**

**Input:** 
* The dog saw John in the park
* The little bear saw the fine fat trout in the rocky brook.

**Task 1**: Map vs FlatMap

* **Map**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/1a.PNG)

* **FlatMap**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/1aa.PNG)

* **Map**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/2a.PNG)

* **FlatMap**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/2aa.PNG)

**Task 2**: Map Reduce

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/3a.PNG)


**Task 3**: Group by Starting Letter (Draw diagram how the spark methods used changes the data similar wordcount diagram as shown below)

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/3b.PNG)

**2) Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).**

* **a) Write a function F in Java using CoreNLP to extract Lemmatized Words**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/javalemmfunc.PNG)
 
* **b) Call the function F from a SparkTransformationfunction**

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/Capture.PNG)

* **Output after running the lemmatize function and using spark tranformations:** The following screen shot is the output that grouped each word by the starting letter of its lemmatized word.

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/cogrp.PNG)


## 3) Take Home Question:

**Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.**

* Reading dataset using Spark methods:

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/saprkcall.PNG)

* Processing dataset using spark’s transformation and actions to call the coreNLP function

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/corenlp.PNG)

* CoreNLP output using spark transformations and actions

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/pnercor.PNG)




### Question answering using atleast two spark transformations and actions

* Used spark transformations Map, filter, flatmap to map the words to their letters and filter to filter out the entities and flatmap to map items into a single entity. Used spark actions collect count, take to count the number of entities and take particular elements from the processed dataset.

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/act1.PNG)


![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/act2.PNG)


![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/act3.PNG)


![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/act4.PNG)


* Question 1

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/1q.PNG)

* Question 2

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/2q.PNG)

* Question 3

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/3q.PNG)

* Question 4

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/5q.PNG)

* Question 5

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/4q.PNG)


### Draw a process diagram for spark methods used (similar to the word count diagram) to guide you through the coding process. Include your diagram in your report.

![](https://github.com/SaratM34/KDM-Lab-Assignments/blob/master/Lab%20Assignments/Lab%20Assignment%202/Documentation/procdia.PNG)










