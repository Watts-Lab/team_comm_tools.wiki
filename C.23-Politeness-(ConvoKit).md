# 1. Feature Name
C.23 Politeness - ConvoKit (politeness_features)

# 2. Literature Source (Serial Number, link) 
[ConvoKit](https://convokit.cornell.edu/documentation/politenessStrategies.html) + E.74, [Refer](https://www.cs.cornell.edu/~cristian/Politeness_files/politeness.pdf)

# 3. Description of how the feature is computed (In Layman’s terms)
Pass each utterance (message) and a spacy object (to do the parsing) through the transform_utterance() method of a PolitenessStrategies instance, developed by Convokit. This method "Extract politeness strategies for raw string inputs (or individual utterances)." Some notable politeness annotations returned include HASHEDGE, Factuality, Deference, Gratitude, Apologizing, etc. 

List of politeness features returned by function:
![Screenshot 2023-06-04 at 2 56 35 PM](https://github.com/Watts-Lab/team-process-map/assets/28793641/5eee365d-c63a-428e-954d-aee2a95f305a)

# 4. Algorithms used (KNN, Logistic Regression etc.) 
N/A

# 5. ML Inputs/Features 
N/A

# 6. Statistical concepts used 
N/A

# 7. Pages of the literature to be referred to for details 
ConvoKit

# 8. Any tweaks/changes/adaptions made from the original source
N/A