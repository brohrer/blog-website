# Version 62t: Combining models with different tokenizers

## More tuning data

Continuing with the discipline of investing in hand-labeled evaluation data,
I doubled the amount of tuning data examples available in each of the
six error categories. The base text for the new batch is Isaac Asimov's
novel [Second Foundation](https://en.wikipedia.org/wiki/Second_Foundation),
the third of the Foundation Trilogy, pulled from
[archive.org](https://archive.org/stream/AsimovTheFoundation/Asimov_the_foundation_djvu.txt).

I re-ran tuning using the new double-sized tuning data to check whether it
changed the performance. The original tuning data was all based on
Frankenstein, perhaps the earliest
example of full-fledged science fiction, and the language and punctuation
in it is archaic in places. Asimov wrote mid-20th century in a style
that is closer to what would be expected in a modern high school English
class. 

Here's the head-to-head overall performance, across alphabet size
of tokenizers

| version | alphabet | old tuning data | expanded tuning data |
| -------- | -------- | -------- | -------- |
| &nbsp; &nbsp; **046**<br>precision<br>  recall<br>  f-score | 20k | <br>0.48<br>0.39<br>**0.41** | <br>0.42<br>0.42<br>**0.42** |
| &nbsp; &nbsp; **022**<br>precision<br>  recall<br>  f-score | 10k | <br>0.55<br>0.39<br>**0.43** | <br>0.65<br>0.29<br>**0.36** |
| &nbsp; &nbsp; **025**<br>precision<br>  recall<br>  f-score | 5k | <br>0.47<br>0.38<br>**0.40** | <br>0.66<br>0.21<br>**0.28** |
| &nbsp; &nbsp; **028**<br>precision<br>  recall<br>  f-score | 2k | <br>0.42<br>0.38<br>**0.39** | <br>0.59<br>0.29<br>**0.35** |
| &nbsp; &nbsp; **019**<br>precision<br>  recall<br>  f-score | 1k | <br>0.50<br>0.27<br>**0.32** | <br>0.50<br>0.27<br>**0.32** |
| &nbsp; &nbsp; **031**<br>precision<br>  recall<br>  f-score | 500 | <br>0.33<br>0.32<br>**0.33** | <br>0.51<br>0.20<br>**0.25** |
| &nbsp; &nbsp; **034**<br>precision<br>  recall<br>  f-score | 200 | <br>0.34<br>0.20<br>**0.23** | <br>0.47<br>0.12<br>**0.16** |

The F-scores are flat or down in every case, so that is disappointing 
at first glance. But a closer look shows that precision is up in the majority
of cases, sometimes by quite a bit. This is the big win here.
Precision is the more valuable metric in these component models.
Recall (and F-score) can go up by combining different models, but
precision sets the ceiling.

Compared across tokenizer settings at the 10k alphabet size, there
is a similar pattern.

| version | tokenizer | old tuning data | expanded tuning data |
| -------- | -------- | -------- | -------- |
| &nbsp; &nbsp; **022**<br>precision<br>  recall<br>  f-score | no normalization | <br>0.55<br>0.39<br>**0.43** | <br>0.65<br>0.29<br>**0.36** |
| &nbsp; &nbsp; **049**<br>precision<br>  recall<br>  f-score | byte-pair encoding (BPE) | <br>0.60<br>0.39<br>**0.44** | <br>0.54<br>0.42<br>**0.45** |
| &nbsp; &nbsp; **052**<br>precision<br>  recall<br>  f-score | split by whitespace | <br>0.53<br>0.32<br>**0.37** | <br>0.60<br>0.23<br>**0.29** |
| &nbsp; &nbsp; **055**<br>precision<br>  recall<br>  f-score | NFKC normalization | <br>0.59<br>0.40<br>**0.45** | <br>0.54<br>0.41<br>**0.44** |
| &nbsp; &nbsp; **058**<br>precision<br>  recall<br>  f-score | NFKC + case folding | <br>0.38<br>0.38<br>**0.38** | <br>0.57<br>0.24<br>**0.30** |
| &nbsp; &nbsp; **061**<br>precision<br>  recall<br>  f-score | NFKC + BPE | <br>0.55<br>0.45<br>**0.48** | <br>0.59<br>0.35<br>**0.41** |

F-scores are flat or down, but precision goes up more often than not.
Taken together, this builds confidence that enriching the tuning data
set results in component models with higher precision.
(Tentatively, there also appears to be a little bit more structure
to the &alpha;, &beta;, and error threshold parameters, but it's still
early to say whether the patterns there will settle into something
stable.)

## Combining models with different alphabet sizes

The strong collection of performance numbers, especially precision,
across the combined forward/backward models at so many different vocabulary
sizes suggests that there is a big performance jump to be had if I can
combine models that use tokenizers with different vocabularies. In order
to do this, I need to reduce them to a shared representation of the text.
I need each model to flag its detected errors based on their character
locations within the text, rather than the token number.

After making this change to the innards of the proofreader (and writing
some tests to catch all my bugs), I was able to verify that the results
in the previous tables are unchanged. This made the combination of
models with different alphabet size tokenizers straightforward.
I started with the smallest and worked up, adding one at a time.

| version | alphabet sizes | overall |
| -------- | -------- | -------- |
| &nbsp; &nbsp; **062**<br>precision<br>  recall<br>  f-score | 200, 500 | <br>0.52<br>0.23<br>**0.29** |
| &nbsp; &nbsp; **063**<br>precision<br>  recall<br>  f-score | 200, 500, 1k | <br>0.48<br>0.33<br>**0.37** |
| &nbsp; &nbsp; **064**<br>precision<br>  recall<br>  f-score | 200, 500, 1k, 2k | <br>0.49<br>0.42<br>**0.44** |
| &nbsp; &nbsp; **065**<br>precision<br>  recall<br>  f-score | 200, 500, 1k, 2k, 5k | <br>0.49<br>0.47<br>**0.48** |
| &nbsp; &nbsp; **066**<br>precision<br>  recall<br>  f-score | 200, 500, 1k, 2k, 5k, 10k | <br>0.50<br>0.52<br>**0.52** |
| &nbsp; &nbsp; **067**<br>precision<br>  recall<br>  f-score | 200, 500, 1k, 2k, 5k, 10k, 20k | <br>0.40<br>0.59<br>**0.51** |

As expected, precision acted roughly as a ceiling. I added in the models
with the lowest precision last (20k alphabet), and they predictably
drug the overall precision down with them. Recall, however, only continued
to climb. Adding each new model pair bumped recall appreciably, suggesting
that each model helps catch blind spots in the others.

It's also worth celebrating that, for the first time here, we've achieved
an F-score over one-half! While there is still a way to go, I'm comfortable
declaring that this approach has moved from "quirky idea" staus to
"clunky prototype".

## Combining other tokenizers

In a fantastic stroke of good fortune, I checked and discovered that all of
the different tokenzer variants we've been working with keep the token
size consistent, so when those tokens get concatenated, they form a string
with exactly as many characters as the original text. This is great!
It means that we won't have to do any special registration or shifting
to get the outputs from these tokenizers to line up with each other,
and they are ready to be calcualted and combined.

I started with the byte-pair encoding tokenizer. Here are the the paired
forward/backward models at each alphabet size.

| version | alphabet size | overall |
| -------- | -------- | -------- |
| &nbsp; &nbsp; **069**<br>precision<br>  recall<br>  f-score | 20k | <br>0.63<br>0.33<br>**0.40** |
| &nbsp; &nbsp; **049**<br>precision<br>  recall<br>  f-score | 10k | <br>0.52<br>0.38<br>**0.42** |
| &nbsp; &nbsp; **070**<br>precision<br>  recall<br>  f-score | 5k | <br>0.53<br>0.38<br>**0.42** |
| &nbsp; &nbsp; **071**<br>precision<br>  recall<br>  f-score | 2k | <br>0.58<br>0.32<br>**0.38** |
| &nbsp; &nbsp; **072**<br>precision<br>  recall<br>  f-score | 1k | <br>0.69<br>0.19<br>**0.25** |
| &nbsp; &nbsp; **073**<br>precision<br>  recall<br>  f-score | 500 | <br>0.70<br>0.17<br>**0.22** |
| &nbsp; &nbsp; **074**<br>precision<br>  recall<br>  f-score | 200 | <br>0.58<br>0.16<br>**0.21** |

The precision of BPE tokenizers is adequate (&gt;0.5) or exceptional (&gt;0.6) at every
alphabet size, which means all of these can be folded into a proofreader.
Combining them one by one shows how they build on each other.

| version | alphabet sizes | overall |
| -------- | -------- | -------- |
| &nbsp; &nbsp; **075**<br>precision<br>  recall<br>  f-score | 200, 500  | <br>0.59<br>0.24<br>**0.30** |
| &nbsp; &nbsp; **076**<br>precision<br>  recall<br>  f-score | 200, 500, 1k  | <br>0.59<br>0.30<br>**0.36** |
| &nbsp; &nbsp; **077**<br>precision<br>  recall<br>  f-score | 200, 500, 1k, 2k  | <br>0.53<br>0.40<br>**0.44** |
| &nbsp; &nbsp; **078**<br>precision<br>  recall<br>  f-score | 200, 500, 1k, 2k, 5k  | <br>0.50<br>0.52<br>**0.51** |
| &nbsp; &nbsp; **079**<br>precision<br>  recall<br>  f-score | 200, 500, 1k, 2k, 5k, 10k  | <br>0.46<br>0.58<br>**0.53** |
| &nbsp; &nbsp; **080**<br>precision<br>  recall<br>  f-score | 200, 500, 1k, 2k, 5k, 10k, 20k  | <br>0.45<br>0.62<br>**0.55** |

This progression behaves mostly as expected. Recall increases with every
new model added to the ensemble. However, the precision doesn't follow
the rule of thumb we've been working with so far. The final precision of
0.45 is noticeably lower than the precision of any of the individual models.

This destructive effect on precision during combination hasn't been
observed quite so clearly before. It appears to be due to the fact that
some models in the ensemble have similar sets of true positives, but
less-overlapping sets of false positives. When this happens, the recall
may go up slightly, but the precision can drop by quite a bit. This
behavior means that we can no longer assume that precision will
hover near the lesser of the two. It can drop well below either.

## Combining Identity and BPE tokenizers

Now that the multiple alphabet sizes of separate tokenizer types
have been combined, we can experiment with combining them further,
mixing tokenizer types. To combat precision degradation, only tokenizer
pairs with precision &gt;0.55 were kept for the ensemble.
This means that the 10k alphabet tokenizer was dropped from the BPE
collection, and the only identity tokenizers kept were the 5k and 10k
alphabet sizes.

| version | tokenizers | overall |
| -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| &nbsp; &nbsp; **084**<br>precision<br>  recall<br>  f-score | identity: 5k, 10k  | <br>0.59<br>0.41<br>**0.45** |
| &nbsp; &nbsp; **085**<br>precision<br>  recall<br>  f-score | BPE: 200, 500, 1k, 2k, 20k | <br>0.55<br>0.55<br>**0.55** |
| &nbsp; &nbsp; **086**<br>precision<br>  recall<br>  f-score | | <br>0.52<br>0.63<br>**0.59** |

The precision of the resulting ensemble was 0.52, less than the 0.59 and
0.55 of either tokenizer type, but still over the target of 0.5.
And the recall was a 0.63, a healthy combination of 0.41 and 0.55 of the
two tokenizer types. The F-score was a best yet of 0.59. Almost 0.6!
This is really getting somewhere.

## Breaking the score down by error type

The high score gets even more interesting when separated out into its
separate categories.

| version | capitalization | extra words | grammar | missing words | punctuation | spelling | overall |
| -------- | -------- | -------- | -------- | -------- | -------- | -------- | -------- |
| &nbsp; &nbsp; **086**<br>precision<br>  recall<br>  f-score | <br>0.48<br>0.62<br>0.57 | <br>0.78<br>0.84<br>0.82 | <br>0.20<br>0.44<br>0.32 | <br>0.63<br>0.58<br>0.60 | <br>0.46<br>0.50<br>0.49 | <br>0.58<br>0.78<br>0.70 | <br>0.52<br>0.63<br>**0.59** |

A few aspects are striking. Most notable is that grammar precision is
abysmal at 0.2. Out of every 5 errors reported in the grammar evals,
only one is real. This may reflect the fact that grammatical word selection
often depends on words that are far removed and on abstract notions, such
as singular/plural an past/present/future. These would be naturally
challenging for a first-order Markov model that focus on a snall neighborhood.

Another thing that pops out is that spelling and extra words both have
relatively high recall, in the neighbhorhood of 0.8. These are both
types of errors that can be detected locally, without knowing much
about the words that come before or after.

There is an implicit assumption in the eval and tuning data at the moment,
that each of these six error types occurs roughly equally and are of equal
concern. This is almost certainly inaccurate. This balance can vary
considerably, depending on the text being scanned and the intent of the user,
but it is a reasonble starting place for a general purpose evaluation.

## A fork in the road: Traditional machine learning vs. Artisanal

This is a great time to stop and find ourselves on the map and figure out
where we want to go from here. We've learned some really useful tricks
and come out with not-ridiculous baseline proofreading model. There are a
couple of ways to take the project from here.

On the right fork is the traditional machine learning approach: scale
up, optimize, and generate variants. Namely:

### Train on more data

The Project Gutenberg data set that proofreader's models
are tuned on is pathetically small compared to corpuses used to train
commercial LLMs.

### Generate more models

We've only scratched the surface of first-order Markov model variants
that could be included in the ensemble. And while we briefly experimented
with second-order models, that is another avenue to go back to and
explore. (In fact second-order Markov models with large and
variable skips is a very rough approximation of how transformers work,
the engine behind LLMs.)

With the benefit of a narrow field of application, we could also pursue
domain specific models and features, like incorporating part-of-speech
taggers and rule-based grammar checkers.

### Optimize ensemble contruction

The proofreader ensemble performance is quite sensitive to which models
are included, and each permutation produces a somewhat unpredictable overall
performance. Solving this problem perfectly is capital-H hard, but solving it
pretty OK is something that we could dive into. Heuristics, like greedy
agglomerative (adding in new models one at a time) or ablative (removing
models one at a time) ensemble construction could juice more performance
out of a set of models, once it gets too big to try every possible
combination.

### Scale up compute

Of course, most of these options would require using more computational
power, maybe millions of times more. They would also end up needing
more sophisticated ML operations tools, automated training
and deployment workflows, the involvement of vendors to support these,
and a large bag of cash. 

## or...

The left fork is the artisanal approach, in this case, keeping the
model small and manageable so that it can stay nimble and adapt to the
human who is using it. An artisanal model, living on someone's personal
computer, is free to adapt wholly to that user, without having to worry
about being all things to all people.

This is where we'll start heading in the next post.
