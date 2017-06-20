**Name:** Mudunuri Sri Sai Sarat Chandra Varma <br />
**ClassID:** 14 <br />
**Mail:** smyx4@mail.umkc.edu <br />

**Objective:** The objective of this lab is to Create a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.

## In Class Questions:

**1 ) Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.**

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

* a) Write a function Fin Java using CoreNLP to extract Lemmatized Words
 
* b) Call the function F from a SparkTransformationfunction

* c) Use 1 (c) diagram to guide the rest of the task.

## Take Home Question:

**3.Take home QuestionCreate a simple question answering system as an extension of the dataset and tasks done in (2). Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.**




