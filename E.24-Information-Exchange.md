# 1. Feature Name 
E.24 Information Exchange

# 2. Literature Source (Serial Number, link) 
E.24

# 3. Description of how the feature is computed (In Layman’s terms)
Word count minus first-person singular pronouns was taken as a measure of information exchange. Then converted to z-scores.
* Word count minus first-person singular pronouns --> "info_exchange_wordcount"
* Compute the z-score at the chat level: compute z-score for each message across all conversations --> "zscore_chats"
* Compute the z-score at the conversation level: group by batch and round, then compute the z-score for each conversation --> "zscore_conversation"

# 4. Algorithms used (KNN, Logistic Regression etc.) 
[stats.zscore](https://www.statology.org/z-score-python/)

# 5. ML Inputs/Features 
NA

# 6. Statistical concepts used 
z-score

# 7. Pages of the literature to be referred to for details 
Page 4 in E.24

# 8. Any tweaks/changes/adaptions made from the original source
NA