# 1. Feature Name 
C.18 Number of Words, Messages per person

# 2. Literature Source (Serial Number, link) 
C.18, [My Team Will Go On: Differentiating High and Low Viability Teams through Team Interaction](https://arxiv.org/pdf/2010.07292.pdf)

# 3. Description of how the feature is computed (In Layman’s terms)
- num_words: the number of (space-delimited) words;
- num_characters: the number of characters;
- num_messages: the total number of messages sent per member/per conversation.

# 4. Algorithms used (KNN, Logistic Regression etc.) 
N/A

# 5. ML Inputs/Features 
N/A

# 6. Statistical concepts used 
This feature involves simple counts. However, the quantity of words/characters are aggregated using sum, average, max, min, and std to get higher-level constructs, such as "the average number of words spoken per member" or "the total number of words spoken by the most talkative member."

# 7. Pages of the literature to be referred to for details 
p.9 of paper

# 8. Any tweaks/changes/adaptions made from the original source
N/A