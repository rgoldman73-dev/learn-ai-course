---
title: "Build track: Neural Networks: Zero to Hero (Karpathy)"
---
# Build track: Neural Networks: Zero to Hero

**What it is.** Andrej Karpathy's free video course. You code and train neural networks in a blank notebook, starting from a 100-line autograd engine (micrograd) and ending with a GPT and its tokenizer. There are 8 lectures (about 15 hours of video), and the notebooks are in the repo. The README and notebooks are MIT-licensed (© 2022 Andrej Karpathy). The videos are standard YouTube.
[GitHub](https://github.com/karpathy/nn-zero-to-hero) · [YouTube playlist](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ)

It sits between the [Math track](#/track/mml) and [CS336](#/track/cs336). Learn AI explains what a model *does*; this track has you build a small one with your own hands, before CS336 scales that up.

> Honest limits: you need comfortable Python and a vague memory of high-school calculus. The exercises are in each video description, not in the repo. Lectures 7 and 8 have no notebook in the repo: use the Colab and code linked from the video. The course stops at a small GPT and does not cover fine-tuning, RLHF or agents. For those, go back to Learn AI m27–m28 and CS336. Video captions are searchable locally (`-s nnz`).

**Pace:** one lecture a week (each is 1–2.5 hours, and it takes 2–3× that to code along).

## Lessons

| # | Lesson | Video | Notebook | Learn AI module |
|---|---|---|---|---|
| 1 | Building micrograd: backprop from scratch | [video](https://www.youtube.com/watch?v=VMj-3S1tku0) | [part 1](https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/micrograd/micrograd_lecture_first_half_roughly.ipynb) · [part 2](https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/micrograd/micrograd_lecture_second_half_roughly.ipynb) · [micrograd repo](https://github.com/karpathy/micrograd) | [m01](#/module/m01) |
| 2 | makemore 1: bigram language model | [video](https://www.youtube.com/watch?v=PaCmpygFfXo) | [notebook](https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part1_bigrams.ipynb) | [m02](#/module/m02) |
| 3 | makemore 2: MLP | [video](https://youtu.be/TCH_1BHY58I) | [notebook](https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part2_mlp.ipynb) | [m01](#/module/m01) |
| 4 | makemore 3: activations, gradients, BatchNorm | [video](https://youtu.be/P6sfmUTpUmc) | [notebook](https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part3_bn.ipynb) | [m01](#/module/m01) |
| 5 | makemore 4: Becoming a Backprop Ninja | [video](https://youtu.be/q8SA3rM6ckI) | [notebook](https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part4_backprop.ipynb) · [exercise Colab](https://colab.research.google.com/drive/1WV2oi2fh9XXyldh02wupFQX0wh5ZC-z-?usp=sharing) | [m01](#/module/m01) |
| 6 | makemore 5: building a WaveNet | [video](https://youtu.be/t3YJ5hKiMQ0) | [notebook](https://github.com/karpathy/nn-zero-to-hero/blob/master/lectures/makemore/makemore_part5_cnn1.ipynb) | [m07](#/module/m07) |
| 7 | Let's build GPT from scratch | [video](https://www.youtube.com/watch?v=kCc8FmEb1nY) | none in repo; Colab and nanoGPT linked in the video description | [m02](#/module/m02), [m07](#/module/m07) |
| 8 | Let's build the GPT tokenizer | [video](https://www.youtube.com/watch?v=zduSFxRajkE) | [Colab](https://colab.research.google.com/drive/1y0KnCFZvGVf_odSfcNAws6kcDD7HsI0L?usp=sharing) · [minBPE](https://github.com/karpathy/minbpe) | [m02](#/module/m02) |

## Exercises (ours, plus Karpathy's in each video description)

1. **micrograd.** Add `tanh`, `exp` and `pow` to `Value`, and check every gradient against a finite-difference estimate. Train a 2-layer MLP on 4 points until the loss is under 0.01. *Ecology link (m01):* the loss is the fitness function and each step is one generation of selection.
2. **Bigrams.** Build the count-based and the neural bigram model and show they reach the same loss (about 2.45). Sample 10 names at temperature 0.5, 1 and 2. *(m02)*
3. **MLP.** Find a good learning rate with the LR-sweep plot, then beat a dev loss of 2.2 by changing only embedding size and hidden width. Keep a small table of what you tried.
4. **BatchNorm.** Remove the `fan_in` scaling and plot the tanh saturation histogram. Fix it with Kaiming init alone, then with BatchNorm alone, and explain the difference in two sentences.
5. **Backprop Ninja.** Do the exercise Colab without looking: derive `dlogits` for cross-entropy in one line and match PyTorch to 1e-6.
6. **WaveNet.** Change the hierarchy from groups of 2 to groups of 4 and compare the parameter count and dev loss.
7. **GPT.** Train the small GPT on a text you choose (for example your own notes). Then remove (a) positional embeddings and (b) residual connections, one at a time, and report what breaks. *(m07)*
8. **Tokenizer.** Train a BPE tokenizer with a 512-token vocabulary on the same text. Find three strings where GPT-4's tokenizer (tiktoken) and yours split differently and explain one LLM quirk that follows. *(m02)*

**Milestone:** you can explain, with your own code, every line between `loss.backward()` and a sampled token.
