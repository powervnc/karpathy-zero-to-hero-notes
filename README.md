# Karpathy Zero to Hero — My Deep Learning Notes

This repository documents my hands-on study of Andrej Karpathy's [Neural Networks: Zero to Hero](https://github.com/karpathy/nn-zero-to-hero) series and [makemore](https://github.com/karpathy/makemore).

Built character-level language models in PyTorch to learn and generate names, while exploring neural-network training and optimization from first principles.

I wrote and annotated these notebooks as I worked through the material: implementing the ideas in PyTorch, explaining concepts in my own words, deriving gradients step by step, and experimenting with model initialization, activations, BatchNorm, and optimization. They include extensive code comments, written explanations, equations, handwritten diagrams, and saved experiment outputs—not just code snapshots. The course guided the topics; these notebooks are my own learning notes and implementations.

## Notebooks

### makemore

1. [Bigram character language model](notebooks/part-01-bigram-language-model.ipynb) — character counts and next-character probabilities.
2. [MLP character language model](notebooks/part-02-mlp-character-language-model.ipynb) — embeddings, batches, and train/validation/test splits.
3. [Activations, gradients, and BatchNorm](notebooks/part-03-activations-gradients-batchnorm.ipynb) — investigate activation and gradient behavior during training.
4. [Initialization and BatchNorm](notebooks/part-03-initialization-and-batchnorm.ipynb) — detailed experiments with weight initialization, activation distributions, and normalization.
5. [Manual backprop exercises](notebooks/part-04-manual-backprop-exercises.ipynb) — work through the gradient calculations and implement backpropagation by hand.
6. [WaveNet](notebooks/part-05-wavenet.ipynb) — hierarchical character context and a WaveNet-style model.

## Publication notes

Original notebook outputs and figures are retained. Most figures are my handwritten notes; other figures are included for educational use. Colab execution metadata that identifies my account has been removed. The notebook code and lesson structure are based on Karpathy's course materials. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution and license information.
