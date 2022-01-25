<h2> Sequential sentence classification for long documents </h2>

In this project, students will expand research on the problem of sequential sentence classification (SSC). In SSC, a document is viewed as a sequence of sentences, and the task involves determining a sequence of labels, one for each sentence. These labels may denote the (sub)topic of the sentences (aka topic  segmentation), a discourse structure element (argument, contrast, rebuttal, justification, …), or order of events, and more. Although SSC has been successfully applied to short texts such as scientific abstracts, application to longer documents resulted in lower quality classification. Examples of such documents include peer review reports [3], scientific papers [4], clinical notes [5], and/or legal documents [6].

In this project, we will explore improving SSC on these longer documents. We will examine the types of errors particular to long documents, and build hierarchical models that more accurately reflect long-distance discourse structure of the documents. we will compare our models with a strong non-sequential baseline (treating sentences independently). We will evaluate all these models with F-score or close variants of this metric that have been used in previous work.

The substantial differences among these longer document domains, especially from our training data’s domain, will require the use of approaches such as transfer learning [2], and domain-adaptive pretraining [7]. You will gain experience in sequential sentence classification (SSC) and some of these approaches.

Additional details:
Cohan et al. 2019 [1] showed that a certain format of BERT input results in an improvement over models using BERT with a CRF. However, this performance was demonstrated solely on abstracts. Brack et al. 2021 [2] showed that all models for SSC experience a substantial drop in performance for longer documents such as scientific papers.

An optional stretch goal for  this project could include extracting sentence-level labels from standard discourse parsing datasets [8,9], applying sequential sentence classification to these datasets, and analyzing success and errors there as well.

[1] Cohan et al. 2019 [Pretrained Language Models for Sequential Sentence Classification](https://aclanthology.org/D19-1383/)

[2] Brack et al. 2021 [Sequential Sentence Classification in Research Papers using Cross-Domain Multi-Task Learning](https://arxiv.org/abs/2102.06008)

[3] Kennard et al. 2021. [A Dataset for Discourse Structure in Peer Review Discussions.](https://arxiv.org/abs/2110.08520)

[4] Teufel and Kan 2009 [Robust Argumentative Zoning for Sensemaking in Scholarly Documents](https://www.semanticscholar.org/paper/Robust-Argumentative-Zoning-for-Sensemaking-in-Teufel-Kan/5957991ed4eb4fb097e9cde5e3a4c34840c6e36e)

[5] Mullenbach et al. 2021 [CLIP: A Dataset for Extracting Action Items for Physicians from Hospital Discharge Notes](https://arxiv.org/abs/2106.02524) \[[Github](https://github.com/asappresearch/clip)\]

[6] Grover et al. 2004 [The HOLJ Corpus: Supporting Summarisation of Legal Texts](https://aclanthology.org/W04-1907/)

[7] Gururangan et al. 2020. [Don't Stop Pretraining: Adapt Language Models to Domains and Tasks](https://arxiv.org/abs/2004.10964) 

[8] Marcu 1997 [The rhetorical parsing of natural language texts](https://aclanthology.org/P97-1013/)

[9] Prasad et al. 2008 [The Penn Discourse TreeBank 2.0](https://aclanthology.org/L08-1093/)
