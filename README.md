# Jaswanth_Naidu_Gorripati_AI_For_Business_Portfolio
Applied AI for Business Learning Portfolio – Hands-On Projects</br>
Jaswanth Naidu Gorripati</br>
Reflection section</br>
- Building each of the 7 examples on Colab gave me a good feel for the various steps involved in developing a model. I used several techniques to evaluate and compare the performance of different regression algorithms on the California housing data set. One lesson from the digits data set was not to be over-whelmed by an apparently high overall rate of correct classification. If the algorithm classified almost all digits as "not 5", it would achieve about 90% accuracy! So I needed to look at precision, recall, and all the elements of the confusion matrix.</br>
- I gained an appreciation for what preprocessing may be required, and which hyper-parameters I may wish to tune, depending on the algorithm chosen. It is important to scale features for an SVM, while I could see the impact on over-fitting of varying max depth and other parameters for a Decision Tree. I was able to measure the effect of PCA on both fit time and accuracy on a test set. It was interesting that this varied quite a lot between different algorithms. I learned about interpreting various graphs generated during fitting a model with Keras, and using Early Stopping. Many of these techniques were relevant to classifying SMS as spam or not. After some fairly basic manipulation of the text data to produce appropriate input variables, I examined the confusion matrix to identify types of errors.</br>

- So I now have an idea of a range of steps I might follow on an actual business problem. I may want to start by assessing the reliability of labels assigned to, say, historical customer calls. I would develop a basic model and look at its accuracy on the most frequently occurring types of calls, and on rarer events, which I might expect to require prompt action. Depending on these outcomes I would decide on further tuning. I would want to show some "bad" examples to those who handle the calls to assess the impact. </br>

AI Statement </br>

- I found it very useful to ask Gemini (via Colab) to debug problems, make suggestions for alterations to the code, or provide an explanation of various outputs. If I deleted cells from other people's notebooks and then modified them, I would ask which packages I would still need to import. For one of my dimensionality reduction questions, I asked it to help debug an error when reading in data, and to explain why a change to include PCA may be beneficial for one classifier and detrimental to another. Similarly, for both the Neural Networks and Spam classifications, I asked it to explain various features of the learning curves and other measures. I always verified any suggested code change by trying it out on my notebook, and read the suggested explanation and compared it to the outputs. I described my use of AI tools in each of my reflections. Often it was useful to ask why it was suggesting a particular change so I would know what to investigate if I got the same situation.<br>

Projects completed in this course:<br>
- Project 1 Chapter 1: Machine Learning Review<br>
- Project 2 Chapter 3: Classification<br>
- Project 3 Chapter 5: Support Vector Machines<br>
- Project 4 Chapter 6: Decision Trees<br>
- Project 5 Chapter 8: Dimensionality Reduction<br>
- Project 6 Chapter 10: Artificial Neural Networks<br>
- Project 7 Chapter 16: Natural Language Processing<br>

Link to the Project Notebooks:<br>
- [Link to Project on Google](https://drive.google.com/drive/folders/1cBhO8bdx9C_NaccYMEbvNqYeWuanS7JN?usp=sharing)
