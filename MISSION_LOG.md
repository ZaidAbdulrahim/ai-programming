# Mission Log — LLM Final Project

**Student Name:** Zaid Abdulrahim
**GitHub Username:** ZaidAbdulrahim
**Repository:** https://github.com/ZaidAbdulrahim/ai-programming
**Semester:** Fall 2026

---

## How to Use This Log

Complete one section per mission **immediately after finishing that mission.** Do not wait until the end to fill everything in.

For each mission, you must provide:

1. **Checkpoint evidence** — screenshot or copied output proving the checkpoint passed
2. **Experiment documentation** — what you changed, what you expected, what actually happened, and your interpretation
3. **Answers to the three comprehension questions** — in your own words

**Reminder:** Commit and push this file to GitHub after every mission. Colab's filesystem is temporary.

---

## Mission 01 · Find the Signal

**Date completed:** December 16, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

Characters: 1,115,394
Training characters: 1,003,854
Validation characters: 111,540
Mission 1 passed.

### Experiment

**What I changed:**

I printed 120 characters from three different positions
in the dataset: 0%, 50%, and 90%.

**What I expected:**

I expected to see three different excerpts from three
different sections of the text. I expected the formatting
to be similar since the excerpts came from the same
dataset, unless there was a difference in the way
those sections were written.

**What actually happened:**

```text
'First Citizen:\nBefore we proceed any further, hear me speak.\n\nAll:\nSpeak, speak.\n\nFirst Citizen:\nYou are all resolved ra'
" flattering truth of sleep,\nMy dreams presage some joyful news at hand:\nMy bosom's lord sits lightly in his throne;\nAnd "
'?\n\nGREMIO:\nGood morrow, neighbour Baptista.\n\nBAPTISTA:\nGood morrow, neighbour Gremio.\nGod save you, gentlemen!\n\nPETRUCHI'
```

**My interpretation:**

I noticed patterns in spelling, capitalization,
punctuation, line breaks, and repeated words.
The speakers' names are followed by colons,
and their dialogue starts on a new line.
These are patterns the LLM can learn during training.

### Comprehension Questions

**1. What is the model's training objective?**

The training objective is for the LLM to learn
patterns from the text by predicting the next
character, so it can eventually construct its own text.

**2. Which split changes the weights?**

The training split changes the model's weights.
The validation split checks how well the LLM is learning.

**3. Why keep validation separate?**

The training data is used for the LLM to learn
patterns, while the validation data is kept separate
to evaluate how well the LLM is learning using
text it has not trained on.

---

## Mission 02 · Invent an Alphabet

**Date completed:** December 16, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

Vocabulary size: 65
Token IDs for hello: [46, 43, 50, 50, 53]
Decoded text: hello
All three checkpoint assertions passed.
Mission 2 passed.

### Experiment

**What I changed:**

I changed BLOCK_SIZE from 128 to 8 and then to 64.
I kept BATCH_SIZE at 64.

**What I expected:**

I expected the smaller block size to provide less
information for the LLM to work with. I initially
thought this might make it more precise.

**What actually happened:**

Block size 8:

'note\nThe'

Tensor shape: [64, 8]
Vocabulary size: 65

Block size 64:

'herd; a man, they say, that from\nvery nothing, and beyond the im'

Tensor shape: [64, 64]
Vocabulary size: 65

**My interpretation:**

The vocabulary remained the same, but the amount
of context increased. With a larger block size,
the LLM can use more information to help predict
the next character.

### Comprehension Questions

**1. Why do we use character tokens instead of words or subwords in this project?**

We use character tokens because the LLM processes
numbers instead of text. Each character is represented
by a number. Using individual characters instead of
words or subwords keeps the vocabulary small and
makes the tokenizer easier to understand.

**2. What does it mean if encode → decode changes the phrase?**

If encoding and decoding changes the original
phrase, it means the tokenizer is not preserving
the original information correctly.

**3. What does BLOCK_SIZE control, and what does BATCH_SIZE control?**

Block size is the number of tokens that can fit
into a sequence, and batch size is the total
number of sequences processed together.

---

## Mission 03 · Make It Speak Badly

**Date completed:** December 16, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

Logits shape: [32, 64, 65]
Initial loss: 4.6488
Trainable parameters: 4,225

Training loss:
- Step 0: 4.6555
- Step 100: 3.5420
- Step 200: 2.9538
- Step 300: 2.6690
- Step 400: 2.5423

Before training (excerpt):

xziDYqLloJCfdX?ay:vw:d&IAW

After training:

ROMEO:

K:
YOLIfe
Thand nd f my char nd, ozoutnqurnd fe t y e tar ENTo lamstoz!qurd cty wetCallG plgnd heere, t toTithu
Lereie t

NUSIOfeandaBEnde lzlercthin ?
NI hareng n?

WhenPUn if lycusthothunir his, bd sWen codith h husuFOounomy he ;
We wxFLETaren: mnd bek th aag wends
Thesitobuncomay IS: whedeals bJUCESo d arve fas'
Souseeron pM.
Wht f cf wat ofJUSSht thas bisemase meriWAMyo-higatoFro wiWd dje ldi

### Experiment

**What I changed:**

I trained one bigram model for 20 steps and another
for 500 steps using the same initial seed, prompt,
learning rate, batch size, and block size.

**What I expected:**

After 500 steps, I expected better progress and
more recognizable sequences because the model
had more time to train.

**What actually happened:**

20 steps - Last batch loss: 4.4854

ROMEO:

KhDYquXfU
zdfCaTnawPb&IAW:cG'K.HcSkJWCnqCOn'd.WkEVoye?xabMERgZ&dNxxgrX!qBrSRjIY?-
DC;i'Gk$,gnl3As?k
u:j!EWTiQ'u
ceuAie3 
KmWcQHERF&FQBr&$RLUzJPDcV,B!M?boy:nxrfng u?Wrz
SFPvnOWXhGY?,utbkLU.c&hOVzJ,nbqcQWeERssdH?R ;.WCTuEOhHw;fZWCSgY
WOP,ubL
Kb

M: mByZYRkPMpDaqg ,FE
s
ghvCOjXD3;.cNwyZNbGTT'Y3LY-s bJBuBQo dxxxvTwfcV'rS-cbIeKpz :cQYhptDfqcfgha-MTBJSSXh
LoUOMfciUpwKP&I
MrBW&Mbo-hSk-KoFAcVU.WdJqjG lcQ

500 steps - Last batch loss: 2.5339

ROMEO:

K:
YOLIf avefowind f my ch s n.
AShoutnquOnd fe t o e tar heed lamstoX!qurd ctak-
tCallGHELgnd heere, t!
Whit'u
Lereie  

NUSIOfoondat nde lzJO:cthil wboughar ng n d p, wavn if lfe, thothunir his, bqusWen codith h noureasanomy he llWe wut 
Taren: mnd bes tm ang wen
s
ThesitobutucNay IS: whedea-s bJBust tho wve fas'
Souseeron pand pt f ce wat oftistht thas biseIOPARDWriWAMyo-higatondo wiWdJUS: l'd

**My interpretation:**

After 500 training steps compared to 20 training
steps, spelling improved somewhat, but not drastically.
Most words were still spelled incorrectly, but spaces
were used more naturally, and there were fewer
unnecessary punctuation marks. The loss decreased,
but the model was still unable to produce complete,
meaningful sentences.

### Comprehension Questions

**1. Why build a bigram model first when we know it will be bad?**

Starting with a simple bigram model rather than a
complete Transformer allows us to test each piece
and correct errors one at a time. If we started
with a complete Transformer, we could encounter
many errors and not know where to begin troubleshooting.

**2. What are logits?**

Logits are raw prediction scores that the softmax
function converts into probabilities. These scores
can be positive or negative. Once converted into
probabilities, they must add up to 100%.

**3. What are the five important actions in the training loop?**

1. Predict the next token.
2. Measure the loss.
3. Clear the previous gradients.
4. Backpropagate to calculate new gradients.
5. Update the model's weights.

---

## Mission 04 · Give It a Memory

**Date completed:** December 16, 2026
**Checkpoint passed:** Yes

### Checkpoint evidence

- Token IDs: [32, 64]
- Token vectors: [32, 64, 64]
- Context vectors: [32, 64, 64]
- Logits: [32, 64, 65]
- Checkpoint passed.

### Experiment

What I changed:
I replaced the causal averaging matrix with an identity matrix.

Prediction:
I expected the causal averaging model to perform better
because it has memory of previous characters.

Both models were trained for 500 steps using the same
learning rate of 0.001 and random seed of 42.

Final training batch loss:
- Causal averaging: 3.1424
- Identity matrix: 2.5156

Causal averaging generated text:

    ROMEO:
 :itlo lfe
 dfoayn w  nyer: r nwototoaan y nm ne o oyeieaa reed lamhgr ,qdrdoota d
tmaor kungnl nsei
utt!
WTi 'u
nereie  
dmUInem:oniah neRL flhnct,te ebo ahprfng n erI
hnavn id lfc,utu tyunie  ia,nodcsWeh osdied h nuyu aoanogt hnglnWlg utd
.a
snt sny t k tm aao wFI
s
oqesitobsou mayrIbe ToYdeals b w ed  doaevfwfcs'rS
eoeerre :M.b pt f cf maaeoftioth
so
hMfriseIsse 
rr
WBtbo-hioMaoF,o hIWd dA  lci

Identity matrix generated text:

    ROMEO:

K:
YOLIfe
Tofowindwe my char nd, otoutnqurnd fe t y e tar ENed lampir cqurd ct be thall k tgnd henorut thoour'u
Lereie t

NUSIOM:
IAn's, bu flercthin wboughareng n d p, wave if lfe, thothenir his, buccoun codith h noureasanomy he lloll,
Fe
Thesit me d ff th aal wends
Thesitobutuckny IS: wouteals brt st thadevespe '
Soeseeron pand pt f ce mat oftistht thas bisewase merindobo-he,-wondo wes fak we
B

Interpretation:
The identity model performed better than the causal
averaging model. I believe some characters should receive
more importance than others, so by giving every character
the exact same weight, the causal model may have thrown
off the results.

### Comprehension questions

1. Why is a token ID not enough?

A token ID only identifies the character. We need a vector
of learnable values so the model can learn more information
about the character and its relationships with other characters.

2. Why is position information necessary?

Position information is very important because by switching
the positions of certain words, you can change the meaning
of a sentence even though the words remain the same.

3. What does the lower-triangular matrix enforce?

The lower-triangular matrix allows the model to use the
current and previous characters as memory while preventing
it from seeing future characters. This prevents the model
from knowing the answer before making a prediction.

## Mission 05 · Teach It What Matters

**Date completed:** December 16, 2026
**Checkpoint passed:** Yes

### Checkpoint evidence

- Input shape: [32, 64, 64]
- Output shape: [32, 64, 16]
- Attention weights: [32, 64, 64]
- Head size: 16
- Dropout: 0.0
- Attention map displayed a lower-triangular pattern.
- Future positions received zero attention weight.

### Experiment

What I changed:

I temporarily removed the causal restriction by filling
the mask with ones and plotted another attention map.

Prediction:

I expected the dark area above the diagonal to light up
because future characters would become accessible.

Results:

The original attention map was lower triangular.
After removing the causal restriction, attention weights
appeared above the diagonal. The original mask was
restored after the experiment.

Interpretation:

Without the causal mask, the model would be able to see
future characters ahead of time. A low loss would be
misleading because the model already has access to the
information it is supposed to predict.

### Comprehension questions

1. What are query, key, and value in one sentence each?

Query is what the model is looking for.
Key describes what information a token can match.
Value is the actual information that the token provides.

2. Why do we scale the dot products by head_size ** -0.5?

We scale the dot products to keep the scores from becoming
too large. This prevents extreme attention weights and
helps make training more stable.

3. Why must the causal mask be applied before softmax?

The causal mask must be applied before softmax so future
characters receive zero attention weight and only the
current and previous characters influence the prediction.

## Mission 06 · Assemble the Transformer

**Date completed:** December 18, 2026
**Checkpoint passed:** Yes

### Checkpoint Evidence

- Logits shape: torch.Size([64, 128, 65])
- Initial loss: 4.176362037658691
- Total parameters: 824,897
- Embedding dimensions: 128
- Attention heads: 4
- Transformer blocks: 4
- Dropout: 0.15

### Experiment

**What I changed:**

I created models with one, two, and four Transformer blocks and printed their parameter counts without training them.

**What I expected:**

I expected the parameter count to increase because each additional Transformer block contains its own trainable parameters.

**What actually happened:**

- 1 layer: 231,233 parameters
- 2 layers: 429,121 parameters
- 4 layers: 824,897 parameters

**My interpretation:**

Each additional Transformer block added 197,888 parameters. The attention, feed-forward, and layer normalization parameters increase with depth. I expect the four-layer Transformer to take the longest to train because information must pass through more blocks, and more gradients must be calculated during backpropagation.

### Comprehension Questions

**1. Why does one attention head need multiple heads (multi-head attention)?**

By using multiple attention heads, the model can learn different relationships between tokens instead of relying on one head to process all the relationships. Each head can learn its own attention patterns.

**2. What is the role of the feed-forward layer compared to attention?**

The feed-forward network expands the token representation, allowing it to process more complex features before returning to its original dimensions. Attention allows tokens to communicate with each other, while the feed-forward network processes each token independently.

**3. What is the purpose of residual connections?**

Residual connections provide a direct path for the original information while adding newly processed information. They also help gradients flow through multiple Transformer blocks during backpropagation.

---

## Mission 07 · Bring It to Life

**Date completed:** December 18, 2026
**Checkpoint passed:** Yes

### Final Checkpoint Verification

- [x] Training and validation losses are finite
- [x] Both improve during at least part of training
- [x] The model generates without exceeding the context window
- [x] Low and high temperatures produce visibly different samples
- [x] The checkpoint saves successfully
- [x] I can explain why this is a base model, not a chatbot

### Checkpoint Evidence

Device: NVIDIA Tesla T4 GPU
Parameters: 824,897
Training steps: 1,500
Learning rate: 0.0003
Training duration: 59.1 seconds

| Step | Training loss | Validation loss |
| --- | --- | --- |
| 0 | 4.1665 | 4.1667 |
| 300 | 2.3981 | 2.4054 |
| 600 | 2.1170 | 2.1556 |
| 900 | 1.8999 | 1.9838 |
| 1200 | 1.7685 | 1.8951 |
| 1499 | 1.6716 | 1.8201 |

Both losses decreased throughout the recorded training
steps. Although a gap developed between the two losses,
validation loss continued to decrease.

Temperature experiment:
- 0.5: More conservative and recognizable words,
  but some repetition.
- 1.0: More variety in words and dialogue.
- 1.5: More randomness, invented words and spelling errors.

Top-k experiment:
- 5: Restricted selection and more repetition.
- 30: Greater variety.
- 65: All characters in the vocabulary were eligible.

The attention visualization showed that future characters
remained masked after training. The first attention head
placed considerable weight on nearby characters.

The model was saved as gpt_checkpoint.pt and successfully
restored with all 824,897 parameters. The checkpoint was
committed and pushed to GitHub.

### Final Experiment

**What I did:**

I compared the output of the untrained Transformer,
the trained bigram model and the trained Transformer
using the same ROMEO prompt.

**The three outputs:**

**1. Random Transformer weights:**

ROMEO:
J OgYHbIFPI
hJMIAQah?StjX !m  k.;XeLY,yU
IElMPjj-Vy,kAm !EyNYpLDOfQztS-,
VIZ,n
RdrcDbmrLc,xCv;MMG?oDnrG?Pf;D!
vnqpo e&!d-&jnMa:kM&NSoKq
jlPG-YcoJJ!S,cmYSjgnjGjXPVN,KuT&TmgKMR
qCVqSJF&Og!:Fx&IZHf 
,XIq?n BBs.Q?UQS;?Ow?lF
qcLBBwSlgjyll,,FQGICG?nx!QJxGD
lTQwsxsygKta&!aLx:FqVF3HI&uIBYUxqjlFQQwmbpe!ODkqj

**2. Trained bigram model:**

ROMEO:

K:
YOLIfe
Thand nd f my char nd, ozoutnqurnd fe t y e tar ENTo lamstoz!qurd cty wetCallG plgnd heere, t toTithu
Lereie t

NUSIOfeandaBEnde lzlercthin ?
NI hareng n?

WhenPUn if lycusthothunir his, bd sWen codith h husuFOounomy he ;
We wxFLETaren: mnd bek th aag wends
Thesitobuncomay IS: whedeals bJUCESo d arve fas'
Souseeron pM.
Wht f cf wat ofJUSSht thas bisemase meriWAMyo-higatoFro wiWd dje ldi

**3. Trained Transformer:**

ROMEO:
Say but biten sweet thou deve, so how come,
What that dever she prain wantionalst the a dalub.

GLOUCESTESTER:
Why, a smay bow the silf it waren prefor moor me.

DUKE VINESNCENTIO:
When great Edpreason in mide sut.

GLUCESTER:
It lick you not a et and you were to morn,
Madam gon you juding her forth

**My comparison:**

The random Transformer produced random characters without
meaningful structure. The trained bigram model showed some
improvement in spelling and spacing, but it was still
unable to produce meaningful sentences.

The Transformer performed better because it could examine
more than just the previous character. Embeddings and
positional information allowed it to represent characters
and their positions. Multiple attention heads allowed it
to examine relationships from different perspectives.

The additional Transformer blocks allowed the model to
process and refine information. During training,
backpropagation helped the model adjust its parameters
and improve its predictions.

The trained Transformer produced better spelling,
punctuation and dialogue structure, although its sentences
were still not completely meaningful.

The models had different training budgets and sampling
settings, so this was a qualitative comparison.

### Comprehension Questions

**1. What three questions must training answer?**

Is training loss decreasing? Is validation loss also
decreasing? Is the generated text becoming more structured?

We need to examine all three to determine whether the
model is learning and whether it is beginning to overfit.
We want training and validation loss to trend downward
together while the generated text improves.

**2. What does temperature change, and what does it not change?**

Temperature controls how conservative or random the
selection of the next token is. It works somewhat like
a potentiometer by allowing us to adjust the behavior
of the output. It changes the sampling probabilities,
but it does not change the learned parameters.

**3. Why is this a base model, not a chatbot?**

This model is designed to take input characters and
predict the next probable character. It was trained on
Shakespearean text, not trained to follow instructions
or answer questions about subjects such as geography.
It continues text rather than functioning as a chatbot.

---

## Submission Checklist

Before submitting, confirm:

- [ ] All seven mission sections complete
- [ ] Every mission has checkpoint evidence
- [ ] Every mission has a documented experiment with interpretation
- [ ] Every mission has all three questions answered in my own words
- [ ] This file is committed and pushed to GitHub
- [ ] No secrets or tokens appear anywhere in this file

---

## Final Note

> "If you can only run the final cell, you ran a notebook. If you can explain those eight ideas, you built a language model."
>
> — lerabyte, llm-from-scratch


