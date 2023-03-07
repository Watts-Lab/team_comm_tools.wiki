# 1. Feature Name 
E.24 Positivity

# 2. Literature Source (Serial Number, link) 
E.24, https://www.cs.cmu.edu/~ylataus/files/TausczikPennebaker2013.pdf

# 3. Description of how the feature is computed (In Layman’s terms)
1. Tokenize text and remove all stop words
2. Check how many positive words are contained in the text
3. Compute the z score (of the number of positive words)
4. Determine a threshold z score (We could do mean i.e the center and anything above the mean)
5. Any sentence with a z-score above the threshold value is considered positive.

List of positive words is obtained from the list of LIWC lexicons from Dr. Pennebaker. <br>
List of Stop words - [English Stopwords in NLTK Original source](https://gist.github.com/sebleier/554280).

# 4. Algorithms used (KNN, Logistic Regression etc.) 
None

# 5. ML Inputs/Features 
None

# 6. Statistical concepts used 
Z-score

# 7. Pages of the literature to be referred to for details 
Refer point 6.

# 8. Any tweaks/changes/adaptions made from the original source
Paper E.24 and relevant citations do not contain exact details about how/ from where to get positive words. We would ideally have to label words as positive and then implement the code. 

# 9. Testing 
Within positivity_zscore.py file