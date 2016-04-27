### **** Draft **** ###

**Context = (N, S, D, A)**
where 
* N = Set of nouns extracted from the document.
* S = Set of synonyms from dictionary. no other correlation.
* D = Set of documents in the corpus which have % of association
* A = Set of other contexts with a % of confidence.

Let us discuss each of the items in detail.

1. Nouns set from the documents in the corpus pertaining to the context under consideration. This is a growing set. As more documents are read and associated documents and contexts are found, the nouns set will grow.
N = {n1, n2, n3, ... , ni, ... nm}

2. Synonyms are words which do not exist in the document being considered but are the synonyms of nouns in the document. Note that synonyms will act as a bridge to identify overlaps with other documents and contexts.
S = {s1, s2, s3, ... , si, ... sm}

3. Documents set will have all the other documents which are identified to have a certain degree of association with the current context. 
D = {(d2, 45), (d3, 90), (d4, 12) , ... , (di, 8), ... }

4. Associations set is similar to documents but has the degree of confidence in association with other contexts.
A = {(a2, 45), (a3, 90), (a4, 12) , ... , (ai, 8), ... }
