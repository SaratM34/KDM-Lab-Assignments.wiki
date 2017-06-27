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

**Question 2:**

Write a simple spark program to read a dataset and find the W2V Synonyms for the Top TF-IDF Words <br />
a.Try without NLP<br />
b.Try with Lemmatization<br />
c.Try with NGrams.<br /> 
Compare the results from (a) , (b) and (c)<br />

**a. Try without NLP**: The below are the WORD2VEC(W2V) synonyms for the Top TF-IDF words.


two 1.9126392088428794
six 1.910701404166944
n 1.9094494036002951
nine 1.9085074239682798
one 1.8962001992592157
october 1.8945428959530835
eight 1.8939170080549181
five 1.889740653533433
made 1.8882809228190218
was 1.871612967388881
republican 1.869231881334693
philosophy 1.8652442414536365
kingdom 1.8606948780427306
including 1.859287877683855
following 1.8565992867784413
various 1.8537129515501112
spanish 1.850562020689932
seven 1.8453014496182791
communists 1.8441279683748084
revolution 1.8395381055619828
led 1.8371895584479472
power 1.8368654456171971
its 1.8361580978610614
votes 1.8333618384855856
supported 1.8326800455097103
against 1.8302151076998623
four 1.82985956788537
fascists 1.8296103859155664
government 1.8237139712658568
us 1.8216496997506109
spain 1.8215398553801743
political 1.8199749429831453
european 1.8193266318240002
free 1.8190091633121401
bolsheviks 1.817043505035296
communist 1.8144833741752804
france 1.8136376633778686
post 1.8117528557278524
three 1.811249165492607
january 1.8082786231683317






