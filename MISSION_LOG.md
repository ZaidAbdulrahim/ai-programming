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

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence

[Paste the shape output here]


### Experiment

**What I changed:**
[Describe replacing the causal matrix with an identity matrix]

**What I expected:**
[What did you think would happen to loss and generation?]

**What actually happened:**
[Paste both results—identity vs. causal]

**My interpretation:**
[Why did the results differ, or not differ? What does this tell you about context?]

### Comprehension Questions

**1. Why is a token ID not enough—why do we need embeddings?**
[Your answer]

**2. Why is position information necessary? (Think about "dog bites man" vs. "man bites dog")**
[Your answer]

**3. What does the lower-triangular matrix enforce?**
[Your answer]

---

## Mission 05 · Teach It What Matters

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence
[Describe your attention map—is it lower triangular? Include screenshot if possible]


### Experiment

**What I changed:**
[Describe removing the causal mask]

**What I expected:**
[What did you think would happen?]

**What actually happened:**
[Describe what the code did and what the map showed]

**My interpretation:**
[Why does a low loss alone not prove that a language-model setup is valid?]

### Comprehension Questions

**1. What are query, key, and value in one sentence each?**
[Your answer]

**2. Why do we scale the dot products by head_size ** -0.5?**
[Your answer]

**3. Why must the mask be applied before softmax?**
[Your answer]

---

## Mission 06 · Assemble the Transformer

**Date completed:** [Date]
**Checkpoint passed:** [Yes / No]

### Checkpoint Evidence
[Paste the logits shape, loss value, and parameter count here]


### Experiment

**What I changed:**
[Describe printing parameter counts for one, two, and four layers]

**What I expected:**
[Which parts did you think would grow with depth?]

**What actually happened:**
[Paste the parameter counts for each layer count]

**My interpretation:**
[Which parts grow with depth? Which model will train more slowly and why?]

### Comprehension Questions

**1. Why does one attention head need multiple heads (multi-head attention)?**
[Your answer]

**2. What is the role of the feed-forward layer compared to attention?**
[Your answer]

**3. What is the purpose of residual connections?**
[Your answer]

---

## Mission 07 · Bring It to Life

**Date completed:** [Date]
**Final checkpoint passed:** [Yes / No]

### Final Checkpoint Verification

- [ ] Training and validation losses are finite
- [ ] Both improve during at least part of training
- [ ] The model generates without exceeding the context window
- [ ] Low and high temperatures produce visibly different samples
- [ ] The checkpoint saves successfully
- [ ] I can explain why this is a base model, not a chatbot

### Checkpoint Evidence
[Paste loss values, sample outputs, and temperature comparisons here]

### Final Experiment

**What I did:**
[Describe generating from random weights, trained bigram, and trained Transformer using the same prompt]

**The three outputs:**

**1. Random Transformer weights:**
[Paste output]

**2. Trained bigram model:**
[Paste output]

**3. Trained Transformer:**
[Paste output]


**My comparison:**
[Compare spelling, punctuation, structure, consistency, and repetition across the three stages. What does this three-stage comparison tell the story of?]

### Comprehension Questions

**1. What three questions must training answer? (What proves training worked?)**
[Your answer]

**2. What does temperature change, and what does it not change?**
[Your answer]

**3. Why is this a base model, not a chatbot?**
[Your answer]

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


