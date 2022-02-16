Some taxonomy for the following discussion

D_Abs_1 , D_Abs_2...D_Abs_n - Dataset for abstract labels 1,2...n

D_Full_1, D_Full_2...D_Full_n - Dataset for full papers 1,2...n

D_Misc_1, D_Misc_2... D_Misc_n - Dataset from other documents types such as clinical notes, legal documents etc.

1. What is our clear-cut objective? Is it one/multiple of the following?
    1. Is it to improve the performance of a given D_Full_i paper using transfer learning from all D_Abs papers?
    2. Is it to improve the performance of a given D_Full_i paper using transfer learning from all D_Full papers?
    3. Class labels of D_Misc would be a departure from those of D_Full both in terms of the nature of the classes and labels. Would learning the parameters from one help in any way in the other?

_NNK: My personal interest is in improving performance on D_Full_i (interesting due to longer length) and D_Misc_i (interesting due to low data). Transfer learning would definitely help, but I would be curious if there is long-distance structure in the long documents that would need to be solved architecturally rather than with data. I think DISAPERE/HOLJ/CLIP are interesting cases where TL actually wouldn't work due to domain mismatch, and we would be more interested in how to incorporate more document-level structure._

2. In our last meeting, the focus was on the labels. Specifically about how each dataset uses different types of labels that could (sometimes) mean the same thing. Is one of our objectives to try and unify the labels to a standard form across different datasets? (An m↔n mapping to an n↔n mapping essentially?). If yes, is the idea to learn the relationships and restructure all datasets within a task (such as D_Full) to a unified format and then retrain a true unified model with a domain adaptation objective instead of a transfer learning objective? ([https://nlpers.blogspot.com/2007/11/domain-adaptation-vs-transfer-learning.html](https://nlpers.blogspot.com/2007/11/domain-adaptation-vs-transfer-learning.html) there seem to be some differences in how these terms are used by the community). 

_NNK: Hmm, I think we are not all on the same page here. My understanding from Brack et al was that performance degrades on longer documents, is that correct? I guess this can be happening either due to lack of handling long distance dependencies in a Cohan et al.-esque model, or due to lack of data. Determining which of these is the case would be the first research question._

_Possibilities:_

_A) Due to lack of data -- we need to train models on (larger?) abstract datasets and then unify labels + do domain adaptation (although the domains are quite similar so I don't know if it's really "domain adaptation"?)._

  _A.1) If this is the issue, we might still want to know if option B (below)-style strategies can help with improving performance on domains where it is expensive to get more data (HOLJ/CLIP/DISAPERE)._

_B) Due to lack of handling long-distance dependencies -- this would then be purely an architecture problem (which personally seems more interesting to me)_

3. Yuval specifically mentioned zero-shot learning. We would need to discuss this more in brief, we are not sure we understand the context and application

_NNK: Sure, we can check in with Yuval about this on Thursday._

4. You had mentioned few-shot learning. Were you talking about being able to use a very small  (few shot) subset of D_Full_paper_i and use transfer learning from other papers in D_Full_paper to be able to match the performance of D_Full_paper_i if trained on the entire dataset?

_NNK: Yes, with the intention of showing a method that could train a model on D_Full_paper_n+1 with very little data. This would only be relevant in scenario A of question 2 though._

5. In the Task description, we need to mention the task we are trying to solve or the research question we are trying to answer. To put it in words, are we trying to solve the task: Sentence sequence classification on long documents. If yes, which approach do we mention here? We’ve talked about using discourse parsing on long documents or domain adaptation. We aren’t really aware of these domains and need some more time to get some more context. So what do you suggest we mention here in our task description?

_NNK: Let me know if the answer to Q2 is helpful for this or if you have further questions?_

6. What Baseline model could we use here?

_NNK: Cohan et al. uses CRF as its baseline model; we could talk about either using their CRF model (A) or their BERT model (B) as a baseline. I think a more informative baseline to add would be just to have a sentence classifier over individual sentences as well (independently) (C). But you might prefer to mention A or B since the code for those already exists in AllenNLP._

7. Cartograph analysis on datasets gives insights about the ability of generalization to out-of -domain - [https://arxiv.org/abs/2009.10795](https://arxiv.org/abs/2009.10795) could this be of interest?

_NNK: Looks really cool! And a simple and interesting analysis to run once we have baselines up and running._