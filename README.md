# Byte-Level BPE Tokenizer

A simple implementation of a **Byte-Level Byte Pair Encoding (BPE) tokenizer** built from scratch in Python.

The goal of this project was to understand how modern language model tokenizers learn subword units, construct vocabularies, encode unseen text, and decode token sequences back into their original text.

## Overview

BPE is a data-driven tokenization algorithm that starts with a base vocabulary and iteratively merges the most frequently occurring adjacent token pairs.

This implementation starts with the 256 possible byte values and learns additional tokens through repeated pair merging.

The tokenizer consists of three main operations:

- **Training:** Learns merge rules from a training corpus.
- **Encoding:** Applies the learned merge rules to convert new text into token IDs.
- **Decoding:** Reconstructs the original text from token IDs.

## How It Works

### 1. Byte-Level Representation

Input text is first encoded into UTF-8 bytes.

```python
byts = list(text.encode("utf-8"))
```

The initial vocabulary contains all 256 possible byte values, with IDs ranging from 0 to 255.

### 2. BPE Training

The training process repeatedly:

1. Counts the frequencies of adjacent token pairs.
2. Identifies the most frequent pair.
3. Merges its occurrences into a new token.
4. Adds the new token to the vocabulary.
5. Stores the merge rule for future encoding.

Each new token receives an ID starting from 256.

Training continues until the target vocabulary size is reached or no further merges are possible.

### 3. Encoding

Given new text, the tokenizer:

1. Converts it into UTF-8 bytes.
2. Applies the previously learned merge rules in their training order.
3. Returns the resulting sequence of token IDs.

No new merge rules are learned during encoding.

### 4. Decoding

Each token ID is mapped back to its corresponding byte sequence using the vocabulary.

The resulting bytes are concatenated and decoded using UTF-8.

## Example

```python
# Prepare training data
training_bytes = list(training_text.encode("utf-8"))

# Initialize and train tokenizer
tok = tokenizer(training_bytes, vocab_size=512)
tok.training()

# Encode new text
tokens = tok.encoding("The quick brown fox")

# Decode tokens
decoded = tok.decoding(tokens)

print(tokens)
print(decoded)
```

## Experiments

The implementation was tested using multilingual text containing:

- English
- Hindi
- Japanese
- Bengali
- Tamil
- Special symbols
- Emojis

A separate test corpus was used to evaluate encoding and decoding.

The round-trip test:

```python
tokens = tok.encoding(test_text)
decoded = tok.decoding(tokens)

assert decoded == test_text
```

The implementation successfully reconstructed the original test text.

One experiment reduced a test sequence from 873 UTF-8 bytes to 636 tokens using a vocabulary of 512 entries.

## Key Concepts Explored

- UTF-8 encoding and byte sequences
- Token IDs and vocabulary construction
- Adjacent pair frequency counting
- Iterative BPE merging
- Training versus inference
- Encoding and decoding
- Vocabulary size versus sequence length
- Unicode and multilingual text handling

## Limitations

This is an educational implementation, not a production-ready tokenizer.

It currently does not implement:

- Regex-based pre-tokenization
- Special token handling
- Optimized BPE encoding
- Streaming UTF-8 decoding
- Compatibility with existing pretrained tokenizers such as GPT-2

Its purpose is to understand the underlying algorithm rather than reproduce a production tokenizer.

## Future Improvements

- Implement pre-tokenization.
- Improve merge application efficiency.
- Add a tokenizer save/load mechanism.
- Implement compatibility with GPT-2's tokenizer specification.

## Tech Stack

- Python
- UTF-8
- `collections.Counter`

---

**Built from scratch to understand the mechanics of Byte-Level BPE tokenization.**
