# 1. Feature Name 
C.9 Function word mimicry, content word mimicry

# 2. Literature Source (Serial Number, link) 
[C.9](https://web.stanford.edu/~jurafsky/pubs/ranganath2013.pdf)

# 3. Description of how the feature is computed (In Layman’s terms)
1. Function word mimicry:
* Step 1: Extract function words from a message. Dictionary-based.
* Step 2: Find the function words that also occur in the previous turn, which are defined as accommodated function words
* Step 3: Count the total number of accommodated function words.
2. Content word mimicry:
* Step 1: Extract content words from a message. Content words are defined as any word that is not a function word
* Step 2: Find the content words that also occur in the previous turn, which are defined as accommodated content words
* Step 3: Calculate the frequency of each content word across the whole dataset
* Step 4: Calculate the inverse frequency of each accommodated content word by normalizing it with the frequency of that content word, then sum them up.


# 4. Algorithms used (KNN, Logistic Regression etc.) 
None

# 5. ML Inputs/Features 
None

# 6. Statistical concepts used 
None

# 7. Pages of the literature to be referred to for details 
Page 11

# 8. Any tweaks/changes/adaptions made from the original source
None