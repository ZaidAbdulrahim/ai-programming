# Reflection — LLM Final Project

**Student Name:** Zaid Abdulrahim
**GitHub Username:** ZaidAbdulrahim
**Repository:** https://github.com/ZaidAbdulrahim/ai-programming
**Semester:** Fall 2026

---

## Instructions

This reflection is the capstone of the entire course. It is worth 15% of your final project grade.

Before you begin writing, re-read the grading criteria:

| Criterion | Weight |
|-----------|--------|
| Addresses all four prompts thoroughly | 40% |
| Shows genuine synthesis (connects concepts, doesn't just restate) | 30% |
| Specific references to your own mission work | 20% |
| Writing quality (clear, organized, proofread) | 10% |

**Length:** 600–1,000 words total (approximately 150–250 words per prompt).

**Format:** Complete prose. No bullet points. No one-sentence answers.

**Honesty requirement:** If your honest answer to any prompt is "I don't think I learned anything here," write that—and then explain why. A thoughtful honest answer earns more credit than a polished non-answer.

---

## Prompt 1: The Black Box, Opened

In Lab 2, you built a Campus Resource Assistant where Gemini decided when to call a tool. At the time, that decision was a black box. Now you've built the internals of a language model yourself.

**Explain, in your own words, what was actually happening inside Gemini when it decided to call `get_campus_resource_info`.**

Which parts of the model you just built correspond to which parts of that decision-making process? Be specific about tokens, embeddings, attention, and next-token prediction.

### My Response

When we built the Campus Resource Assistant in Lab 2, I understood what Gemini was doing but did not understand how it was making its decisions internally. After building my own language model, I have a better understanding of that process.

Gemini must first break the student's question into tokens because the computer processes numerical values rather than letters or words directly. However, the numerical IDs alone do not provide enough information about the tokens. Embedding vectors allow the model to represent different features, while positional information helps it understand the order of the tokens.

The attention mechanism uses queries, keys, and values to determine which information is relevant. If a student asks where they can get tutoring, attention can help the model recognize the relationships between the words in that question.

Gemini can then use next-token prediction to generate a structured call to `get_campus_resource_info`. Unlike our Shakespeare model, Gemini has much broader training and is designed to follow instructions and use tools. The application executes the tool call and returns the information. Building my own Transformer helped me understand the principles behind this process rather than just observing the results through an API.

---

## Prompt 2: From One Dataset to Another

The lerabyte video trained on Grimm's Fairy Tales. You trained on Tiny Shakespeare. The code transferred; the results differed.

**What does this teach you about the difference between understanding a principle and memorizing a procedure?**

Give one concrete moment from your missions where you had to apply a concept rather than copy a step.

### My Response

Training on Tiny Shakespeare instead of Grimm's Fairy Tales taught me that understanding the principles behind a program is more important than memorizing the code. If I wanted to train the model on engineering textbooks, I could still use the same fundamental Transformer architecture. Tokenization, embeddings, attention, and next-token prediction would operate on the same principles. However, some adjustments might be necessary depending on the vocabulary, the amount of training data, and the purpose of the model.

One example of applying a concept rather than copying a step occurred in Mission 02, when I increased the block size from 8 to 64. Although the block size increased, the vocabulary size remained at 65. I understood that the vocabulary represents the unique characters available to the model, while the block size determines how many characters the model can examine together. It is the combination of characters that needs to expand to provide more context, not necessarily the vocabulary itself.

This experiment helped me understand that knowing what each parameter controls allows me to make adjustments based on what I want the model to accomplish. Simply memorizing the code would not give me that same understanding.

---

## Prompt 3: AI Code, Revisited

In Lab 4, we discussed SlopCodeBench and the idea that AI-generated code erodes and becomes verbose. You've now worked through seven missions of transformer code—some of which you may have written yourself, or prompted an AI to write.

**Reflect on the code quality of what you built.**

Did you notice any "erosion" or verbosity in the code you worked with? Where would a developer's understanding have caught a problem that a test runner might miss? What does this tell you about the relationship between understanding code and trusting it?

### My Response

For my current level of programming experience, I thought the quality of the code was pretty good. It was simple enough to allow me to learn the individual components of a Transformer without becoming overwhelmed. There may be more advanced or efficient ways of writing the code, but at this introductory stage, I do not have enough experience to identify all of those improvements. I did not notice significant code erosion during the project.

However, just because code runs does not necessarily mean it is functioning correctly or performing optimally. From what I have encountered, software often runs in a beta form and continues to be improved over time.

A good example from Mission 05 was the causal mask. Without the mask, the program could still run, but the model would have access to future characters that it was supposed to predict. A developer who understands attention could recognize this problem even if basic execution tests passed.

This connects to our discussion of SlopCodeBench in Lab 4 because it demonstrates why developers should not blindly trust AI-generated code. Understanding what the code is supposed to accomplish is just as important as getting it to run successfully.

---

## Prompt 4: The Honest Limitation

Your trained model is not ChatGPT. It can't follow instructions. It can't hold a conversation. It generates Shakespeare-ish text that drifts into nonsense.

**Why is it still valuable to build something this small and limited?**

What did you learn that you could not have learned from using Gemini's API? Be honest—if the answer is "nothing," explain why.

### My Response

What made this project valuable to me was learning the entire process and getting a better understanding of how language models actually function. We use AI a lot in this day and age, but many people do not understand what is happening under the hood. Using Gemini's API allowed me to see what AI could accomplish, but building my own model allowed me to see some of the processes that make those capabilities possible.

Through these missions, I gained familiarity with tokenization, embeddings, attention, training, loss, and next-token prediction. I also learned why our trained Shakespeare model has limitations despite having over 824,000 parameters.

I will probably need to revisit this material several more times before I fully grasp every concept. A lot of this information was brand new to me. However, I now have enough familiarity to follow conversations about language models or understand the material when I encounter it again in another course.

I am happy that I went through this class because having that foundation should make learning more advanced concepts easier in the future. I believe AI is the direction technology is moving toward, and starting the learning process now puts me ahead of the curve.

---

## Final Review Checklist

Before submitting, confirm:

- [x] All four prompts addressed
- [x] Total length is 600–1,000 words
- [x] Written in complete prose (no bullet points)
- [x] References specific moments from my missions
- [x] Connects to earlier labs (especially Lab 2 and Lab 4)
- [x] Proofread for clarity and correctness
- [x] This file is committed and pushed to GitHub
- [x] No secrets or tokens appear anywhere in this file

---

## The Question Behind the Reflection

The missions proved you could build a language model. This reflection proves something harder: that you understood what you built and why it matters.

Take the time to do it well.
