# MindGuard — Presentation Script (English)

**CSE 414 Natural Language Processing Lab**
**Total time: about 9 minutes**

## Who presents which part

| Part | Presenter | Slides |
|---|---|---|
| Introduction, problem, background study | **Sanjida Salam Joyonti** | 1–3 |
| Dataset, annotation–verification, models, results | **Md. Rakin Afsar** | 4–7 |
| Discussion, limitations, conclusion, thank you | **Unmesh Ghosh Tapu** | 8–10 |

> If only one person presents, the whole script can be read in one go — just skip the name-change lines.
>
> At every **[click]**, click the mouse to bring in the next animation. After clicking, pause for one second, then start speaking.

---

## Slide 1 — Title: MindGuard *(Sanjida, about 1 minute)*

*(The title will animate in by itself when the slide appears — no click needed.)*

Assalamu alaikum, Sir. Our project is called **MindGuard — Suicidal Sentence Detection**. This is our work for the CSE 414 Natural Language Processing lab.

**[click]** *(the three names will appear)*

We are a group of three — I am Sanjida Salam Joyonti, and with me are Md. Rakin Afsar and Unmesh Ghosh Tapu. We are all students of the Computer Science and Engineering department at Green University of Bangladesh.

In one line, our work is this: given a piece of text, the model will say whether the writer is expressing a wish not to live — that is, whether the text is suicide or non-suicide.

First, I will explain why this work is important. Then Rakin will present the dataset and model parts, and finally Unmesh will present the discussion and conclusion.

---

## Slide 2 — Why This Matters *(Sanjida, about 50 seconds)*

**[click]** *(the bullet points will appear)*

Why is this work needed? When people write about their pain online, their writing often contains an early signal. If we can catch that signal early, it becomes possible to help in time.

**[click]** *(the "Recall first" card will appear)*

The most important point here is this — missing a suicidal text is the most dangerous mistake. If the model calls a real suicide text non-suicide, the chance to help is lost. So for us, **recall** is more important than accuracy — recall means how many of the real suicide texts we were able to catch.

Of course, the opposite mistake, a false alarm, is also not good, so we looked at precision as well. And let me say one thing clearly — this is a lab project, not a clinical tool.

---

## Slide 3 — Background Study *(Sanjida, about 1 minute)*

**[click]** *(the top row of paper cards will appear)*

Before starting our work, we read some earlier dataset papers. For example, RSD-15K — 15,000 posts taken from Reddit's SuicideWatch, where risk is divided into four levels. In another paper, six classifiers were compared on a Reddit dataset.

**[click]** *(the bottom row of cards will appear)*

In the work by Gkotsis and others, more than six thousand sentences were annotated, and the annotators' agreement kappa there was 0.93. Pestian and others worked with 1,278 suicide notes, and each note was seen by more than three annotators. In the Reddit Benchmark Suite, an F1 of up to 93.14% was reported for suicidal ideation detection. And from the Kaggle Suicide Watch dataset, we took real Reddit posts, where the labels are given by subreddit.

**[click]** *(the summary line will appear)*

From these papers we learned one thing — a good dataset paper has three steps: data collection, annotation, and verification. We followed exactly that structure in our work. Now Rakin will present the dataset part.

---

## Slide 4 — Our Combined Dataset: 20,000 Rows *(Rakin, about 1 minute 20 seconds)*

Thank you, Sanjida. Our dataset has a total of **20,000 rows** — 10,000 suicide and 10,000 non-suicide, so the two classes are fully balanced, and there are no duplicates at all. The dataset came from two sources.

**[click]** *(the author 5,000 box will appear)*

The first part is 5,000 sentences that we created ourselves. Among them, 1,000 sentences I wrote myself. Later, to make the dataset bigger, I drafted another 4,000 sentences in Bengali with the help of ChatGPT, and then I translated and edited them into English myself and added them. We have written this honestly in the paper — this part is synthetic, it is not real people's posts.

**[click]** *(the "+" and the Kaggle 15,000 box will appear)*

The second part is 15,000 real Reddit posts taken from the Kaggle Suicide Watch dataset — 7,500 suicide and 7,500 non-suicide. The suicide posts came from r/SuicideWatch, and the non-suicide posts came from r/teenagers. That means here the labels were not given by a person reading the posts; they were given by subreddit.

**[click]** *(the "=" and the 20,000 box will appear)*

Together, these two make our combined dataset of 20,000.

**[click]** *(the bullets at the bottom will appear)*

But the writing style of the two sources is different. Our sentences are about 22 words on average. The Kaggle suicide posts are about 199 words on average, and the non-suicide posts about 64 words — so the real posts are much longer. We split the dataset into 14,000 train, 2,000 validation, and 4,000 test — stratified by both label and source, so the ratio stays the same in every split.

---

## Slide 5 — Annotation & Verification *(Rakin, about 1 minute 10 seconds)*

**[click]** *(the guideline bullets will appear)*

Now, about annotation. Our guideline was simple: if the writer himself wants to die, or says that he does not want to live, that is suicide. And if it is about another person, a past event, asking for help, or ordinary stress, that is non-suicide. Even if someone says it indirectly, if the wish not to live is clear, we also counted that as suicide.

But there is one problem — I created the sentences myself, so if I alone give the labels, that is not trustworthy. That is why verification was needed.

**[click]** *(the κ = 0.57 / 0.53 card will appear)*

We gave two classmates 200 sentences to label separately, without showing them my labels — that is, blindly. Their labels matched in 78.5% of cases, and **Cohen's kappa came out as 0.57** — which is called moderate agreement. One annotator was a bit more careful with indirect suicide sentences, and most of the disagreement was there.

We also ran a second round on the full combined 20,000: two classmates blindly labelled 200 texts — 150 Kaggle posts and 50 of our sentences. Their agreement was 81.5% and Cohen's kappa was 0.53. We have not made up any number.

---

## Slide 6 — Models We Trained *(Rakin, about 1 minute)*

**[click]** *(the pipeline steps will appear one by one)*

Before training the models, we did text preprocessing — making everything lowercase, removing URLs, and keeping only letters and spaces. Then we ran three types of models.

**[click]** *(the three model cards will appear)*

First, the baselines — TF-IDF with Logistic Regression, Linear SVM, and Naive Bayes. This was the compulsory part of the lab.

Then, as a deep learning model, LSTM — vocabulary 10,000, sequence length 100, trained for five epochs.

Finally, we fine-tuned the pre-trained **DistilBERT** — three epochs, batch size 16.

The most important point is: all the models learned from the same 14,000 train data and were measured on the same 4,000 test data, so the comparison is fair.

---

## Slide 7 — Baseline Accuracy & Beyond *(Rakin, about 1 minute 20 seconds)*

**[click]** *(the results table will appear)*

Now the results. On the test set of 4,000 rows, the baseline models got an accuracy of about 92% — Logistic Regression 92.05%, Linear SVM 91.97%, and LSTM also 92.05%.

Naive Bayes has the lowest accuracy, 90.28%, but the interesting thing is that its suicide recall is 96.45% — close to the best model. However, its precision is only 85.85%, which means there are many false alarms.

The best result came from **DistilBERT — accuracy 96.33%, suicide precision 96.03%, and suicide recall 96.65%**. That means it caught almost 97% of the real suicide texts.

**[click]** *(the chart will appear)*

In the chart, accuracy and suicide recall are shown side by side. If you look carefully, you will see that Naive Bayes has a long recall bar but low accuracy — so looking at recall alone is not enough; we have to look at both together. DistilBERT is at the top in both.

Now Unmesh will discuss these results.

---

## Slide 8 — Discussion *(Unmesh, about 1 minute)*

Thank you, Rakin. Let me tell the story behind the results.

**[click]** *(the left card will appear)*

On our own created sentences, the models' accuracy is 96 to 99.4% — that means our sentences are very easy to catch.

**[click]** *(the right card will appear)*

But on the real Kaggle Reddit posts, the accuracy is 88 to 95.3%. DistilBERT also gets 95.3% there, whereas on our sentences it gets 99.4%.

**[click]** *(the bullets at the bottom will appear)*

Earlier, when the dataset was only our synthetic 5,000 sentences, the baseline accuracy was about 98.5%. After adding the real Reddit posts, it came down to about 92%. This does not mean the result became worse — rather, this is the honest calculation. Real people's writing is long and noisy, and the labels are by subreddit, so the task is actually hard. 92% is close to a true idea of our model's real ability on real text.

---

## Slide 9 — Honest Limits, Clear Conclusion *(Unmesh, about 1 minute)*

**[click]** *(the limitation bullets will appear)*

We also want to state the limitations of our work clearly. One, our 5,000 sentences are synthetic — not real people's writing. Two, the Kaggle labels are by subreddit, not given by a person reading them, so there is label noise. Three, the length of the writing in the two classes is very different — suicide posts are 199 words on average, non-suicide 64 — so the model may learn length or style instead of meaning; this is a confound. Four, DistilBERT only saw the first 256 tokens of long posts; the rest was cut off. And five, in the full-dataset verification Kaggle posts in the sample were limited to at most 400 words.

And the biggest point — this is not a diagnosis or clinical tool; it is a research prototype.

**[click]** *(the conclusion card will appear)*

As a conclusion, I will say: by combining our own 5,000 sentences with 15,000 real Reddit posts, we built a balanced dataset of 20,000 rows, verified the annotation in blind samples (kappa 0.57 on the original 1,000 and 0.53 on the full combined 20,000), and by comparing five models we found that fine-tuned DistilBERT is the best — with 96.33% accuracy and 96.65% suicide recall.

---

## Slide 10 — Thank You *(Unmesh, about 20 seconds)*

*(The title will animate in by itself.)*

**[click]** *(the three names will appear)*

That was our MindGuard project. Sir, thank you very much for your valuable time. If you have any questions, we will try to answer them.

---

# If Sir Asks Questions — Short Answers

**1. Where did the dataset come from?**
A total of 20,000 — our own 5,000 sentences and a balanced 15,000 Reddit posts from Kaggle Suicide Watch, 7,500 in each class. Every row has a source column, so we can show separately which row came from where.

**2. Did you write all 5,000 sentences yourself?**
No, Sir, it is written honestly in the paper — 1,000 were written by me, and the other 4,000 were drafted in Bengali with ChatGPT and then translated and edited into English by me. This part is synthetic.

**3. Who gave the Kaggle labels?**
No person read and labelled them, Sir — they are by subreddit. Suicide posts from r/SuicideWatch, non-suicide from r/teenagers. So there is label noise; this is written in the limitations.

**4. Why didn't you take the full Kaggle dataset?**
For a lab project, 15,000 was enough, and with this we could keep the two classes exactly balanced. We took a balanced sample using code.

**5. What is kappa, and how much did you get?**
Two classmates labelled the same 200 sentences separately, without seeing my labels. On the original 1,000, agreement was 78.5% and kappa 0.57. On a blind sample from the full combined 20,000, agreement was 81.5% (163 of 200 completed items) and kappa 0.53 — both moderate agreement.

**6. Which model is the best?**
DistilBERT — on the 4,000 test set of the combined 20,000, accuracy 96.33% and suicide recall 96.65%. The baselines are about 92%.

**7. Earlier it was 98.5%, now 92% — why did the result become worse?**
The earlier data was only synthetic sentences — short and easy. Now real Reddit posts have been added — long and noisy. So 92% is the honest estimate on real text.

**8. Why is recall more important than accuracy?**
Missing a suicide text is the most dangerous mistake, Sir. That is why we reported suicide recall separately. If a person checks afterwards, some false alarms can be accepted, but a miss cannot be accepted.

**9. What is BERT's result on which dataset?**
On only our 5,000 sentences, BERT's accuracy was 99.7%. On the combined 20,000 it is 96.33% — 95.3% on Kaggle posts and 99.4% on our sentences. These are results from two different datasets; they should not be mixed up.

**10. What is the biggest limitation?**
Three things, Sir: our part is synthetic, the Kaggle labels are by subreddit and not human annotation, and the difference in text length — the model may learn length instead of meaning. This is not a clinical tool; it is a lab prototype.

---

*Before presenting, practise by reading it aloud once. Just memorise the numbers — 20,000 dataset, kappa 0.57 / 0.53, DistilBERT 96.33%, recall 96.65%.*
