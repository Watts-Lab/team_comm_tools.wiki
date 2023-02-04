Following is the basic structure of the code:
- [Features Folder](https://github.com/Watts-Lab/team-process-map/tree/main/feature_engine/features): A folder to containing all the individual features for the model

- [Featurize.py](https://github.com/Watts-Lab/team-process-map/blob/main/feature_engine/featurize.py): Python class containing the Main Method, calling various functions to compute individual features

- [Utils](https://github.com/Watts-Lab/team-process-map/tree/restructuring/feature_engine/utils) : A folder containing functions to calculate "utilities" while coding features - eg. Mean, Standard Deviation, Max, Z-score etc. Also includes a [pre-processor](https://github.com/Watts-Lab/team-process-map/blob/restructuring/feature_engine/utils/preprocess.py) to remove special characters and make all the text lower-case

- ConversationLevelFeatureCalculator: A class to compute values for all the coded features at a conversation level. A conversation is defined as a timed exchange of dialogs amongst a group of people. In case there is no track of time (this will be a rare case given the datasets we have), a conversation ends at the earlier of - the end of the dialog data for the given group of people or the start of a long pause (A dialog exchange between two groups on two different days are two different conversations

- ChatLevelFeatureCalculator: A class to compute values for all the coded features at a chat level. A chat can be defined as an utterence by one person 