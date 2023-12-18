# 1. Feature Name 
Hedge

# 2. Literature Source (Serial Number, link) 
Hedge 1.0 [C.9](https://web.stanford.edu/~jurafsky/pubs/ranganath2013.pdf)
Hedge 2.0 [C.19](https://aclanthology.org/2020.lrec-1.380.pdf) 

# 3. Description of how the feature is computed (In Layman’s terms)
Hedge 1.0 ("naive") - If any of the following phrases are present in the sentence, the sentence is a hedged sentence - sort of, kind of, I guess, I think, a little, maybe, possibly, probably <br>
<br>
Hedge 2.0 **Not currently used**- The following Pseudocode is used:
- 1: function ISTRUEHEDGETERM(t)
- 2: Rules to disambiguate hedge terms (Elaborated Below)
- 3: if t is true hedge term then
- 4: return True
- 5: end if
- 6: return False
- 7: end function
- 8: function ISHEDGEDSENTENCE(s)
- 9: DM ← List of discourse markers
- 10: HG ← List of hedge words
- 11: P ← List of n-grams from s
- 12: B ← List of booster words
- 13: status = False
- 14: JD ← Jaccard Distance
- 15: for A in DM do
- 16: for B in P do
- 17: if 1 - JD(A,B) ≥ threshold then
- 18: status = True
- 19: end if
- 20: end for
- 21: end for
- 22: for hedge in HG do
- 23: if hedge in s AND ISTRUEHEDGETERM(hedge) then
- 24: status = True
- 25: end if
- 26: end for
- 27: for booster in B do
- 28: if booster in s and booster is preceded by not
- or without then
- 29: status = True
- 30: end if
- 31: end for
- 32: return status 
 
- Rules to disambiguate hedge terms:
    - Rule 1: If token t is (i) a root word, (ii) has the part-of-speech
    VB* and (iii) has an nsubj (nominal subject) dependency
    with the dependent token being a first person pronoun (i,
    we), t is a hedge, otherwise, it is a non-hedge.
   
    - Rule 2: If token t is followed by a token with part-of-speech
    IN, t is a non-hedge, otherwise, hedge
 
    - Rule 3: If token t has a ccomp (clausal complement) dependent, t is a hedge, otherwise, non-hedge.
   
    - Rule 4: If token t has an xcomp (open clausal complement)
    dependent d and d has a mark dependent to, t is a nonhedge, otherwise, it is a hedge.

    - Rule 5: If token t has an xcomp (open clausal complement)
    dependent, t is a hedge, otherwise, it is a non-hedge.
 
    - Rule 6: If token t has a ccomp (clausal complement) or xcomp
    (open clausal complement) dependent, t is a hedge, otherwise, it is a non-hedge.

    - Rule 7: If token t has relation amid with its head h and h has
    part of speech N*, t is a non-hedge, otherwise, it is a hedge.
  
    - Rule 8: If token t has relation aux with its head h and h has
    dependent have, t is a non-hedge, otherwise, it is a hedge

    - Rule 9: If token t is followed by token than, t is a non-hedge,
    otherwise, it is a hedge.


# 4. Algorithms used (KNN, Logistic Regression etc.) 
None

# 5. ML Inputs/Features 
None

# 6. Statistical concepts used 
None

# 7. Pages of the literature to be referred to for details 
C.9 (For Hedge 1.0) - Table 5: PDF Page 9
C.19 (For Hedge 2.0) - Section 3: Methodology PDF Page 2

# 8. Any tweaks/changes/adaptions made from the original source
None

# 9. Testing
View this doc for details about testing https://docs.google.com/document/d/17gJV7_ScNQkR4d8GL5NsWOxY9kajhzJ6tVA8bIZAIGw/edit