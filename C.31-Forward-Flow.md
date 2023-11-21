# 1. Feature Name 
C.31 Forward Flow/Lexical Cohesion

# 2. Literature Source (Serial Number, link) 
[Paper] (https://psycnet-apa-org.proxy.library.upenn.edu/fulltext/2019-03039-001.pdf)

# 3. Description of how the feature is computed (In Layman’s terms)

Captures "stream of consciousness", i.e. the evolution of thoughts/chats over time. Conversations that display higher levels of cohesion (determined via cosine similarity) amongst their chats have increased forward flow. Below are two documented methods used to aggregate chats to determine forward flow.

Pairwise:
1. Determine cosine similarity between ADJACENT PAIRS of chats. 
2. Compute the average of these cosine similarities (total_adj_pairs_cosine_sim / num_pairs). 

Cumulative:
1. Determine average cosine similarity between each chat and all of its preceding chats. 
2. Compute the average of these averages (total_cumulative_cosine_sim/ num_chats - 1).

# 4. Algorithms used (KNN, Logistic Regression etc.) 
N/A

# 5. ML Inputs/Features 
N/A

# 6. Statistical concepts used 
N/A

# 7. Pages of the literature to be referred to for details 
[Paper] (https://psycnet-apa-org.proxy.library.upenn.edu/fulltext/2019-03039-001.pdf)

# 8. Any tweaks/changes/adaptions made from the original source
Source used cumulative method to calculate Forward Flow, added adjacent pairs calculation in accordance with similar research projects. 

