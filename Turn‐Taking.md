# 1. Feature Name 
Turn-Taking Index

# 2. Literature Source (Serial Number, link) 
[Almaatouq, Alsobay et al. (2023)](https://onlinelibrary.wiley.com/doi/pdf/10.1111/tops.12706)

# 3. Description of how the feature is computed (In Layman’s terms)
This feature is about the extent to which people take turns in a conversation. Turns are the number of distinct, broken up "chats" in a row during which a person has the "floor." The turn-taking index distinguishes between teams that have people who speak in big chunks versus teams that have people interrupting each other a great deal. 

# 4. Algorithms used (KNN, Logistic Regression etc.) 
The turn-taking formula is essentially: **(Number of Turns - 1) / (Total Number of Chats - 1)**

For example, in the following dataframe:
| speaker_nickname | turn_count |
|------------------|------------|
| emily            | 5          |
| amy              | 10         |
| nikhil           | 2          |
| emily            | 1          |
| amy              | 2          |

Number of turns taken = 5 (Emily, Amy, Nikhil, Emily, Amy)
Total Number of Chats = 5 + 10 + 2 + 1 + 2 = 20

Index = (5-1)/(20-1) = 0.21

The -1 at the top and bottom of the fraction is due to the fact that if one person talks for the entire time (e.g., the whole conversation is just a monologue), then we want the index to be 0, not 1 / (n_chats).

In the edge case where only a single person spoke the entire time, causing the denominator to be 0, the turn-taking index is set to 0.

# 5. ML Inputs/Features 
N/A

# 6. Statistical concepts used 
N/A

# 7. Pages of the literature to be referred to for details 
Code released online: https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/T2ZNHE

# 8. Any tweaks/changes/adaptions made from the original source
In the case of the original paper, turn-taking was actually measured in terms of _actions in a game._ Someone took a "turn" when they made a bunch of uninterrupted turns in a game; then, their turn-taking index divided the number of uninterrupted turns by the total number of turns taken:

> A group’s turn-taking index for a given round is measured by dividing the number of turns taken (a turn is an uninterrupted sequence of room assignments made by a single player, each defining an intermediate solution) by the total number of solutions generated on a particular task instance.

Why does this matter?
> This measure is intended to differentiate between groups that collaborate in blocks (e.g., Player 1 moves N times, then Player 2 moves N times, then Player 3 moves N times) and groups that collaborate more dynamically (e.g., Players 1, 2, and 3 alternate moves, for a total of 3N moves)—in the first example, the number of turns taken is 3, and in the second example, the number of turns taken is 3N, but the total number of solutions generated is the same in both cases.

In our case, the turns will be _turns within a conversation_ --- the number of distinct, broken up "chats" in a row during which a person has the "floor." The turn-taking index will therefore distinguish between teams that have people speak in big chunks (you say your piece, then I say mine, debate-style), versus teams that have people interrupting each other a great deal.

# Adapting the existing code
The existing code for generating a turn-taking index is here (with comments / annotations by Emily):
```
def get_consolidated_actions(df_round_data):
    temp_turn_count = 1
    consolidated_actions = []
    
    for turn_index in range(1,len(df_round_data)): # each turn_index is each action --- in our case, one chat.

        # if the person who is speaking in this chat is the same person who spoke in the previous chat
        if df_round_data.subject_id.values[turn_index] == df_round_data.subject_id.values[turn_index-1]:
            # track their number of turns: add 1 to the number of turns for that person
            temp_turn_count += 1
        else:
            # we changed speaker, so we store the number of turns the last person took and start tracking the next person
            consolidated_actions.append((df_round_data.subject_id.values[turn_index-1], temp_turn_count))
            temp_turn_count = 1
        
        # each (team) conversation has its own list of turns that happened
        if turn_index == max(range(1,len(df_round_data))):
            consolidated_actions.append((df_round_data.subject_id.values[turn_index], temp_turn_count))

    #Checksum
    assert sum([x[1] for x in consolidated_actions]) == len(df_round_data)

    df_consolidated_actions = pd.DataFrame(columns=["subject_id", "num_moves"], data=consolidated_actions)
    
    return df_consolidated_actions

```