# second research log for kicks
## 07/18/19

I want to use the top level taxonomy to do the same thing with the taboola dataset today. 

Also look at the mean classifier, but just on the taxonomy - my hunch is that it will actually perform very well. Or actually if it performs well that means that the word is close to the document... Need to think about this more actually.

So got the comparison up and running for the taboola dataset - tentatively looking at 56% accuracy for QT and 17% for their doc2vec model 👍 

I need to train a 600 dim QT model for a true apples to apples comparison, but this is good.

Actually I'm fairly confident that my model gives better embeddings, especially when you look at the 

|     | D2V    | QT  |
|-----|-------|------|
| RI | 0.4853e-05 | 0.1296 |
| AMI| 3.5654e-05 | 0.1306 | 
| train acc| 17.30%  | 16.96% | 
| test acc | 55.60% | 55.10%| 

## 07/16/19

Okay so I think what I want to do is to evaluate my embedding technique, the trained doc2vec, and the taboola d2v as embedding modules. 

We can look at 
- binary classification performance
- rand index
- normalized mutual information
- some qualitative analysis

First let's start at just top-level categories, and then maybe move to all 20?

^^ This went well, looks like qt embeddings are quite good suprisingly, so now using the top level taxonomy of the  taboola data and doing the same thing