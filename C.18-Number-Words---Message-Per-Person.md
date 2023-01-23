# 1. Feature Name 
C.18 Number of Words / Message per person

# 2. Literature Source (Serial Number, link) 
C.18, [My Team Will Go On: Differentiating High and Low Viability Teams through Team Interaction](https://arxiv.org/pdf/2010.07292.pdf)

# 3. Description of how the feature is computed (In Layman’s terms)
These features are basically various summary statistics (at the conversation level) of the number of words or message spoken per member.
8 such summary stats are implemented:
- Average message count: average_message_count()
- Talkative member message count: most_talkative_member_message_count()
- Laconic member message count: least_talkative_member_message_count()
- Variation in message counts: std_message_count()
- Average word count: average_word_count()
- Talkative member word count: most_talkative_member_word_count()
- Laconic member word count: least_talkative_member_word_count()
- Variation in word counts: std_word_count()

# 4. Algorithms used (KNN, Logistic Regression etc.) 
N/A

# 5. ML Inputs/Features 
N/A

# 6. Statistical concepts used 
average, max, min, std

# 7. Pages of the literature to be referred to for details 
p.9 of paper

# 8. Any tweaks/changes/adaptions made from the original source
TODO