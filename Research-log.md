# second research log for kicks

## 07/16/19

Okay so I think what I want to do is to evaluate my embedding technique, the trained doc2vec, and the taboola d2v as embedding modules. 

We can look at 
- binary classification performance
- rand index
- normalized mutual information
- some qualitative analysis

First let's start at just top-level categories, and then maybe move to all 20?

^^ This went well, looks like qt embeddings are quite good suprisingly, so now using the top level taxonomy of the  taboola data and doing the same thing