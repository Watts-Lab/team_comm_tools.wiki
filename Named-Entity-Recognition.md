# 1. Feature Name 
Named Entity Recognition

# 2. Literature Source (Serial Number, link) 
N/A

# 3. Description of how the feature is computed (In Layman’s terms)
In conversations, named entities often matter: angry statements mean something different when they are directed at no one in particular, versus when they are directed at someone (e.g., who is being blamed for something). This feature uses a named entity recognizer (https://spacy.io/api/entityrecognizer) to identify whether someone is talking about (or to) someone else in a conversation. 

This feature will output the number of named entities in a message, the named entity, and its confidence scores. This is an example output format:
| message          | expected_value|num_named_entity|
|------------------|------------|-------------------|
| Helena’s idea sounds great! | Helena          |1|
| Sounds great, Emily| Emily         |1|
| See you next week, Shruti!| Shruti          |1|
| Priya, did you see Amy today?| Priya, Amy          |2|

# 4. Algorithms used (KNN, Logistic Regression etc.) 
TODO

# 5. ML Inputs/Features 
TODO

# 6. Statistical concepts used 
TODO

# 7. Pages of the literature to be referred to for details 
TODO

# 8. Any tweaks/changes/adaptions made from the original source
TODO