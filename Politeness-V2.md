# 1. Feature Name

Politeness V2

# 2. Literature Source (Serial Number, link)

Conversational receptiveness: Improving engagement with opposing views
(https://www.sciencedirect.com/science/article/pii/S0749597819303425)

SECR Module: https://github.com/bbevis/SECR/tree/main

# 3. Description of how the feature is computed (In Layman’s terms)

We follow a very similar framework to the SECR Module to compute a 39 politeness features for each chat in a conversation. The chats are first preprocessed in the following ways: 
- Uses general bag-of-words approach to detect whether chats express different politeness sentiments. 

# 4. Algorithms used (KNN, Logistic Regression etc.)

N/A

# 5. ML Inputs/Features

N/A

# 6. Statistical concepts used

N/A

# 7. Pages of the literature to be referred to for details

N/A

# 8. Any tweaks/changes/adaptions made from the original source

Combined prep and feature_extraction file into one; all other files were not necessary for features
