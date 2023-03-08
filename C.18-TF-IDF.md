# 1. Feature Name 
C.18 TF_IDF (Term Frequency-Inverse Document Frequency)

Brief Layman Description (Chat GPT) - TF-IDF is a numerical statistic that reflects the importance of a word in a document, compared to its frequency in a collection of documents. It is commonly used as a feature representation for text data in natural language processing and machine learning applications.

# 2. Literature Source (Serial Number, link) 
[C.18](https://dl.acm.org/doi/pdf/10.1145/3432929?casa_token=B5WlyazkwNIAAAAA:E-1nT55uQnGslAHCfO21sdeaXfaefJsT5ZpU2hq49eagiYaGSGpohlmTyUn4NslWtNOZuAl3XvcFXQ)

# 3. Description of how the feature is computed (In Layman’s terms)

1. The code first defines a sample data frame containing a column of text data. I
2. It then creates a TfidfVectorizer object with desired parameters such as stop_words='english' to remove common English words from the text data.

3. It fits the TfidfVectorizer object to the text data column of the data frame using the fit_transform() method to compute and transform the TF-IDF matrix.

4. It converts the sparse matrix representation of the TF-IDF matrix to a Pandas data frame using the toarray() and DataFrame() methods, with the feature names as columns. The feature names are obtained from the vocabulary_ attribute of the TfidfVectorizer object, which maps each unique token in the text data to a unique integer index.

5. The resulting data frame contains the TF-IDF weights for each word in each document of the input text data. These weights can be used as features for further analysis or machine learning tasks.

# 4. Algorithms used (KNN, Logistic Regression etc.) 
None

# 5. ML Inputs/Features 
None

# 6. Statistical concepts used 
None

# 7. Pages of the literature to be referred to for details 
PDF Pages 2 (Last Paragraph),9,19

# 8. Any tweaks/changes/adaptions made from the original source
None

# 9. Testing
Within tf_idf.py file
