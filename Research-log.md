
## 07/16/19

Okay so I think what I want to do is to evaluate my embedding technique, the trained doc2vec, and the taboola d2v as embedding modules. 

We can look at 
- binary classification performance
- rand index
- normalized mutual information
- some qualitative analysis

First let's start at just top-level categories, and then maybe move to all 20?

^^ This went well, looks like qt embeddings are quite good suprisingly, so now using the top level taxonomy of the  taboola data and doing the same thing

## 07/18/19

I want to use the top level taxonomy to do the same thing with the taboola dataset today. 

I'm definitely taking advantage of the 120G of RAM we have - ideally I should do this in spark. Also talk to taboola people and have them explain the difference between StepLines and StepCluster

Also look at the mean classifier, but just on the taxonomy - my hunch is that it will actually perform very well. Or actually if it performs well that means that the word is close to the document... Need to think about this more actually.


So got the comparison up and running for the taboola dataset - tentatively looking at 56% accuracy for QT and 17% for their doc2vec model 👍 

I need to train a 600 dim QT model for a true apples to apples comparison, but this is good.

Actually I'm fairly confident that my model gives better embeddings, especially when you look at the clustering metrics

**BAD RESULTS**


Actually just thought of a good idea - the 23 top level categories in the taxonomy should define a subspace - we should do classification upon this subspace.

Talked to Di and he seems to be getting a very high result for 20newsgroup logistic regression on top of taboola's d2v - need to sync up about this. 


## 07/19/19

So this is what I'm thinking - I can take the 23 top-level taxonomies and encode them. 

This should give me a 23 dimensional basis upon which I can project the document vectors and do classification. But since the vectors are probably orthogonal (Not sure about this) that means i can take the argmax of the dot product with each taxonomy.

^^ I tried this and got 24% accuracy. I don't know how to tie this in with the logistic classifier though. 

This may be off because I need to normalize the vectors - going to take a look at this. 

Found bug of the logistic performance as well: It's because of not preprocessing the vector

Now getting the following results: 

|             |Rand Index| Adjusted MI  | train acc | test acc |
|-------------|-------|------| ----| ---| 
| Taboola D2V (600) | 8.77% | 16.41%| 49.43% |49.01% |
| QT   (1000)  | 11.48% | 17.84% | 55.50% |  54.72%| 

Althought to be fair the QT embedding does have 400 more dimensions so it's not a complete apples to apples comparison.

Now these are things I want to try:
- Try the 600 dim QT model.
- Try training QT model on a subset of the data (just part 00001) and see the results.
- Try training QT model on all of the data and see results.
- Somehow use taxonomy text data for dataless classification.
- also TSNE of QT model embeddings segmented by top level taxonomy.

## 07/21/19

I've been thinking a bit and I think we can get a better evaluation metric from the Theoretical Analysis of [CURL paper](http://www.offconvex.org/2019/03/19/CURL/), which is to take the average supervised classification loss across any two target categories. This way we can take advantage of the full taxonomy (by taking each terminal node of the taxonomy as it’s own data generating distribution described in the framework ) rather than just be limited to the top level taxonomy.

I think that this also gives a natural extension for improvement - since the CURL frameworks treats each data-generation distribution as distinct, but ours in theory should be hierarchical, so we should see if we can tweak what they do to reflect that.

The other thing I like about this metric is that it addresses one of the reservations I have about just trying to predict top-level taxonomy which is that we would probably get the best performance if we just fit a RNN with a softmax on top, and then take the RNN hidden layer as the embeddings. But under this metric this embedding probably does not perform well, as it’ll be unable to separate sentences within classes.

## 07/27/19
So it looks like the BERT training objective for predict next sentence is very similar to QT - it should just be better since it's a larger model with more parameters. 

## 08/02/19
I'm way behind on this and haven't been doing much work, but I think I can finally bunker down and really focus on this. 

I think maybe it makes sense to look at ELMO embeddings, BERT word embeddings, and then different fine-tuning strategies. 
Maybe look to this as a comparison of embeddings instead of a comparison against topic model stuff. 

But anyways, need to get back at it. 

## 08/06/19

Today working on getting fine-tuning working, by training a classifier on top.

This is coming together a little bit, but it looks like it has a minimal effect - but this may have been because I wasn't passing in the qt parameters to the optimizer - and then I forgot to call `optimizer.zero_grad()`.

|        TOP LEVEL TAXONOMY       |Rand Index| Adjusted MI  | train acc | test acc |
|---------------------------------|----------|--------------| ----------| ---------| 
| Taboola D2V (600)               | 9.85%    | 17.22%       | 49.81%    |  48.13% |
| QT   (1000)                     | 10.37%   | 17.73%       | 56.15%    |  54.11% |
| FT-QT  (Taboola, 10000 lines)   | 15.32%   | 24.00%       | 57.73%    |  54.56% | 
| FT-QT  (Taboola, 427419 lines)  | 22.15%   | 30.12%       | 62.42%    |  59.74% | 
| FT-QT  (20news, 18846 lines)    | 10.56%   | 17.28%       | 53.49%    |  50.73% |
| BERT   (768) CLS layer          | 8.88%    | 15.70%       | 53.20%    |  51.55% |
| BERT   (768) mean pooling       | 8.31%    | 15.77%       | 54.87%    |  54.17% | 
| BERT   (768) CLS fine-tuned     | 26.83%   | 32.99%      | 62.21%    |  53.88% | 


Woot - looks like fine-tuning is good. Now trying to fine-tune on 20 news group data. Training on 20 news seems to have no effect. 

Now going to work on BERT metrics and see how that goes. Stuck on some masking stuff, but this looks doable.

## 08/07/19
Updated table with initial BERT run, but now going to try mean pooling of BERT word tokens.

I think I also want to try a BERT-QT model, if possible, and also an ELMO-QT model to try and see how much the word vectors matter. 

Also trying section label now:

| SECTION(60 categories)          |Rand Index| Adjusted MI  | train acc | test acc |
|---------------------------------|----------|--------------| ----------| ---------| 
| Taboola D2V (600)               | 3.18%    | 5.35%        | 57.61%    |  28.72% |
| QT   (1000)                     | 2.87%    | 8.69%        | 84.78%    |  37.22% |
| FT-QT  (SAME, 35433 lines)      | 8.73%    | 23.37%       | 96.89%    |  54.99% | 
| BERT (cls, 768 )                | 1.18%    | 5.30%        | 21.81%    |  16.63% | 
| BERT  (pool, 768)               | 1.73%    | 5.47%        | 34.16%    |  17.41% | 


| SECTION(14 categories) 30k lines  |Rand Index| Adjusted MI  | train acc | test acc | 
|---------------------------------|----------|--------------| ----------| ---------|
| Taboola D2V (600)               | 6.99%    | 8.12%        | 53.37%    |  44.41% |  
| QT   (1000)                     | 5.95%    | 9.24%        | 67.84%    |  52.80% |  
| FT-QT  (SAME, 10000 lines)      | 12.52%   | 19.84%       | 72.00%    |  57.82% | 
| BERT (cls, 768 )                | 2.25%    | 6.01%        | 33.20%    |  30.88% | 
| BERT  (pool, 768)               | 1.82%    | 5.04%        | 29.30%    |  26.08% | 
| BERT (cls, 768 )  fine          | 38.56%   | 42.55%       | 76.93%    |  68.92% | 
| taboola BERT                    | NA      | NA        | NA    |  NA | .306 |
| taboola BERT  fine-tuned        | NA      | NA        | NA    |  NA | .851 |

Taking a crack at BERT fine-tuning now ... I should really make this into a script so I can standardize these results.

## 08/08/19 

Okay, it's now a script ... For some reason I can't do big batch sizes with BERT, so I should try and figure that out. 

In the meantime I'm going to give BERT-QT a shot. (jk)

## 08/09/19

Working on reproducing the Taboola BERT results on section dataset. I need to figure out a way to find the optimal 1-1 mapping for accuracy. 

## 08/10/19

I'm working now on a test comparing against fine tuning by fitting a classifier on top. I want to see what it's like with different fine tuning strategies. 

| fine-tuning experiments (20 news) | ARI | AMI | train_acc | test_acc|
|-------------------------|-----|-----|-----------|---------|
|BERT           | 0.14| 0.63 | 63.42 | 51.79 |
|BERT + FT       | 18.98 | 35.51 | 79.03 | 71.11 |
|BERT  +only same category        | 0.10 | 0.38 | 74.12 | 53.29 |

This is kind of strange - why is there better training accuracy but not better test accuracy?


## 08/12/19

Rerunning the fine-tuning experiments:

| fine-tuning experiments (20 news)  | train_acc | test_acc|
|------------------------------------|-----------|---------|
|BERT                                | 58.56     | 45.36   |
|BERT + FT                           | 82.61     | 68.48   |
|BERT  +only same category           | 74.12     | 53.29   |

Okay going to try and do an abalation study on n_samples and the training_acc. 

## 08/13/19
Trying fine tuning with two classifier losses + the qt dot product KL loss term - getting worse results on the joint training, which is no big surprise - but maybe this will do well for clustering?