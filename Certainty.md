# 1. Feature Name 
Certainty

# 2. Literature Source (Serial Number, link) 
[Certainty Lexicon Paper](https://www.lexicalsuite.com/papers/CertaintyLexicon.pdf)

# 3. Description of how the feature is computed (In Layman’s terms)

Given certainty wordlist, with words/phrases and associated certainty score. 
1. Sort the items in the lexicon first by number of words, and then by number of characters (need to go from longest to shortest)
2. For each phrase/word found in the message: assign it the weight associated in the "Certainty" column. Even if a word is repeated, "replace" all instances with the value. 
3, Calculate the average: sum all Certainty scores and divide by the number of scores. This is the final "Certainty" value.

# 4. Algorithms used (KNN, Logistic Regression etc.) 
N/A

# 5. ML Inputs/Features 
N/A

# 6. Statistical concepts used 
N/A

# 7. Pages of the literature to be referred to for details 
[Certainty Lexicon Paper](https://www.lexicalsuite.com/papers/CertaintyLexicon.pdf)

# 8. Any tweaks/changes/adaptions made from the original source
Validation technique - ensured equivalence between TPM certainty outputs to Lexical Suite certainty outputs. 