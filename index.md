# Visual Guide to GPT notebooks

Use a notebook path from this index in the runbook’s `notebook` variable. [Colab testing runbook](docs/testing-notebooks-with-colab.md)

## Chapter 1 · N-grams and bag of words

- [Bigram language model](01_NGram_BoW/BiGram.ipynb)
- [Bag of words](01_NGram_BoW/BoW.ipynb)

## Chapter 2 · Word2Vec

- [Continuous bag of words (CBOW)](02_Word2Vec/CBOW.ipynb)
- [Skip-gram](02_Word2Vec/SkipGram.ipynb)
- [Skip-gram with an embedding layer](02_Word2Vec/SkipGram-Enbedding.ipynb)

## Chapter 3 · Neural language models

- [Neural probabilistic language model (NPLM)](03_NPLM/NPLM.ipynb)
- [Recurrent neural network language model (RNN)](03_NPLM/RNN.ipynb)

## Chapter 4 · Sequence-to-sequence models

- [Sequence-to-sequence translation](04_Seq2Seq/Seq2Seq.ipynb)

## Chapter 5 · Attention

- [Dot-product attention](05_Attention/Dot-Product_Attention.ipynb)
- [Scaled dot-product attention](05_Attention/Scaled_Dot-Product_Attention.ipynb)
- [Queries, keys, and values](05_Attention/QKV.ipynb)
- [Self-attention](05_Attention/Self-Attention.ipynb)
- [Multi-head self-attention](05_Attention/Multiheads-Self-Attention.ipynb)
- [Sequence-to-sequence translation with attention](05_Attention/Seq2Seq_with_Attention.ipynb)

## Chapter 6 · Transformer

- [Transformer for translation](06_Transformer/Transformer.ipynb)

## Chapter 7 · GPT and text generation

- [Transformer with greedy decoding](07_GPT/Transformer_with_GreedyDecoder.ipynb)
- [GPT on a small text corpus](07_GPT/GPT.ipynb) · Upload `07_GPT/lang.txt` as `/content/lang.txt`.
- [GPT on WikiText-2](07_GPT/WikiGPT.ipynb)

## Chapter 8 · ChatGPT training

- [Fine-tune pretrained GPT-2 for chat](08_ChatGPT/Pretrain_ChatGPT.ipynb) · Upload `08_ChatGPT/chat.txt` as `/content/chat.txt`.
- [Train a custom GPT for chat](08_ChatGPT/SelfTrain_ChatGPT.ipynb) · Upload `08_ChatGPT/chat.txt` and `08_ChatGPT/GPT_Model.py` to `/content`.

## Chapter 9 · OpenAI API

- [Chatbot using the OpenAI API](09_OpenAI_API/ChatBot.ipynb) · Set `OPENAI_API_KEY` in the runtime environment or Colab Secrets.
