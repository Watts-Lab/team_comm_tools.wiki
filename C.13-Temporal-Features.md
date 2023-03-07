# 1. Feature Name
C.13 Mean Message Duration, Standard Message Duration

# 2. Literature Source (Serial Number, link)
C.13, [Analysis and classification of cooperative and competitive dialogs](https://cpb-us-e1.wpmucdn.com/sites.northwestern.edu/dist/f/1603/files/2017/01/Reichel_etal_Interspeech_2015-2i4gnzk.pdf)

# 3. Description of how the feature is computed (In Layman’s terms)
This feature counts the mean duration of a message in minutes by subtracting the timestamp of the next message from the current message. Mean and Standard Deviation for the message are subsequently calculated

# 4. Algorithms used (KNN, Logistic Regression etc.)
None

# 5. ML Inputs/Features
None

# 6. Statistical concepts used
None

# 7. Pages of the literature to be referred to for details
C.13 Page 2/5 Section 3.1

# 8. Any tweaks/changes/adaptions made from the original source
None

# 9. Testing
Within temporal_features.py file