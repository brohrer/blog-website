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


## Visualizing a model's results in the text


https://stackoverflow.com/questions/4842424/list-of-ansi-color-escape-sequences

https://en.wikipedia.org/wiki/ANSI_escape_code


exploring false positives and negatives



always hungry for more data. temptation to get sloppy is strong.


## Test data

Human labeling. Every flagged error is a chance to learn a true positive
or a false positive.

new text

## Mapping other tokenizers back on to original character positions

## Combining other tokenizers

## UI and explicit feedback

## Learning from explicit labels

## Ongoing learning

## programmatic model ensembling

Agglomeration of all eligible models (prec > 0.48)

Ablation check of all models in random order.


### New blood: wikipedia


bias in data - how to handle
    racism
    political views
    hate speech
    all words have a POV

scale up data: wikipedia corpus

