# 1. Feature Name 
Conversation level feature.
Various Discursive Diversity Metrics (E.25):

Discursive Diversity: A measure which reflects how divergent the meanings conveyed by group members in a given conversation were. It uses the converse of cosine similarity (1 - cosine_similarity) to represent this metric. This feature is particularly useful in the context of temporal evaluation, as the degree of divergent speech in a given phase of a conversation (ideation vs. coordination) has been theorized by E.25 to reflect the general performance of the team. 

Variance in Discursive Diversity: Breaks each conversation into 3 equally split chunks, computes how the discursive diversity varies across these sections. 

Incongruent Modulation: A measure that reflects variance in the semantic shifts that individuals undergo with respect to themselves in the transition periods between chunks. 

Within-person discursive range: A measure that reflects the average amount of semantic modulation amongst all speakers across all chunks. 

# 2. Literature Source (Serial Number, link) 
[E.25](https://osf.io/preprints/socarxiv/8pjga/)

# 3. Description of how the feature is computed (In Layman’s terms)

get_all_DD_features.py is an "umbrella" feature which serves to produce all discursive metrics. 

Discursive Diversity (get_DD):
1. Compute centroids ("average" embedding) for each speaker across the entire length of each conversation.
2. Determine all pairwise combinations of these centroids. Store a list of tuples (pairwise combinations) alongside each conversation ID. 
3. Compute the diversity (1 - cosine similarity) between each pair of points for every conversation. 
4. Average all the distances computes in (3). 

Variance in Discursive Diversity (variance_in_DD):
1. Split each conversation into 3 distinct chunks. 
2. Evaluate discursive diversity for each chunk. 
3. Compute the variance across all chunks. 

Incongruent Modulation(get_within_person_disc_range):
1. Split each conversation into 3 distinct chunks. 
2. Compute the divergence for each speaker between chunk 1 and 2, and subsequently between chunk 2 and 3. 
3. Compute variance amongst all distances for each speaker between chunk 1 and 2, and subsequently between chunk 2 and 3. 
4. Add these two variances. 

Within-person Discursive Range(get_within_person_disc_range):
1. Split each conversation into 3 distinct chunks. 
2. Compute the divergence for each speaker between chunk 1 and 2, and subsequently between chunk 2 and 3. 
3. Compute mean amongst all distances for each speaker between chunk 1 and 2, and subsequently between chunk 2 and 3. 
4. Add these two means. 

# 4. Algorithms used (KNN, Logistic Regression etc.) 
N/A

# 5. ML Inputs/Features 
Implemented vector embeddings for each message using SentenceTransformer library from Huggingface. Every message across all datasets is represented by a message embedding value, all of which are stored in the /feature_engine/embeddings folder, upon running a preprocessing Python notebook. 

# 6. Statistical concepts used 
N/A

# 7. Pages of the literature to be referred to for details 
[E.25](https://osf.io/preprints/socarxiv/8pjga/)
[Code](https://pubsonline.informs.org/doi/suppl/10.1287/mnsc.2021.4274)

# 8. Any tweaks/changes/adaptions made from the original source
Our data allows for the possibility of a NAN average embedding for a given speaker in a given chunk, as there is no guarantee that all speakers contribute in every section of a conversation. This is unlike the original source, where the experiment required all participants to speak during each chunk of the conversation. To account for this difference, if one value is NAN while computing the divergence between a particular transition period for a given speaker, we compute the divergence between the non-NAN embedding and the static NAN embedding. This feature is applied to incongruent modulation and within person discursive range. 