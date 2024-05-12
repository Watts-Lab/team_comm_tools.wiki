# 1. Feature Name

Team Burstiness

# 2. Literature Source (Serial Number, link)

Main source of feature comes from the following paper: Teams vs. Crowds: A Field Test of the Relative Contribution of Incentives, Member Ability, and Emergent Collaboration to Crowd-Based Problem Solving Performance written by Reidl & Woolley 2016
(https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2384068)

# 3. Description of how the feature is computed (In Layman’s terms)

This conversation-level feature measures the level of burstiness of chats in a conversation. The metric takes a value between -1 and 1, with a higher value indicating higher levels of team burstiness. Teams with higher burstiness would have more spiked patterns in team activity, which tends to indicate a higher sense of responsiveness and connectedness within the team members. 

The metric is calculated by observing the time stamps of each chat and using the computed time_diff in the Temporal Features section. Each chat then has a value corresponding to the elapsed time between the previous chat's time stamp and its own time stamp. We then compute the mean and standard deviation of this time_diff column for each conversation, and the level of burstiness is quantified as:
(StdDev - Mean)/(StdDev + Mean). Each conversation therefore has a corresponding burstiness value stored in the feature team_burstiness.

# 4. Algorithms used (KNN, Logistic Regression etc.)

N/A

# 5. ML Inputs/Features

N/A

# 6. Statistical concepts used

N/A

# 7. Pages of the literature to be referred to for details

Description of metric calculation is given on pages 19-20; relevant/expected values are given in Table 3. 

# 8. Any tweaks/changes/adaptions made from the original source
