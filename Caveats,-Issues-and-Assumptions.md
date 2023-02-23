This Wiki is intended to document all the caveats/issues/assumptions in the model. Please create a new sub-heading, describe the caveats/issues/assumption and add a link to the documentation and the relevant code

# 1. Naive Bayes Vs Neural Networks
To calculate polarity and subjectivity, we decided to use the TextBlob Library in python. This library is implemented using the Naive Bayes Algorithm, [Refer TextBlob Implementation ](https://github.com/sloria/TextBlob/blob/dev/textblob/en/sentiments.py )which is a "Bag of Words"-based classifier. For example, if the sentence is "Everything in this restaurant was anything but lovely, amazing, wonderful, great!", the sentence actually has a negative meaning as it means that nothing in the restaurant was good. However, the algorithm will classify it as a positive sentence because it simply counts the number of positive and negative words (4 positive words in this case make the sentence positive for the algorithm). 

The following [research paper]( https://people.cs.ksu.edu/~ccaragea/papers/iscram18_deep.pdf) suggests that the Neural Networks algorithm is better for Natural Language Processing than Naive Bayes. The issue was put forth before the larger team [here](https://github.com/Watts-Lab/team-process-map/issues/81)

