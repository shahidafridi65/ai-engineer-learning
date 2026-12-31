
# Tokenization

## 1. Introduction

Tokenization is the process of converting raw text into smaller units called tokens so that an LLM can process it.

An LLM cannot directly process human-readable text. It needs numerical representations.

### How Tokenization Works

The process works in three main stages:

1. **Tokenization:** Raw text is divided into tokens.
2. **Token ID Mapping:** Each token is mapped to a numerical ID from the tokenizer's vocabulary.
3. **Embedding:** These IDs are converted into numerical vectors, which are passed to the Transformer model.

---

## 2. Tokenization Approaches

### 1. Character-Level Tokenization

- Splits text into individual characters.
- **Example:** `CAT` → `C | A | T`
- **Advantage:** Small vocabulary.
- **Limitation:** Produces longer sequences.

### 2. Word-Level Tokenization

- Splits text into complete words.
- **Example:** `I love AI` → `I | love | AI`
- **Advantage:** Easy to understand.
- **Limitation:** Large vocabulary and difficulty handling unseen words.

### 3. Subword-Level Tokenization

- Splits words into smaller, reusable word pieces.
- **Example:** `playing` → `play | ing`
- **Advantage:** Balances vocabulary size and sequence length.
- **Limitation:** A word may be split into multiple tokens.

---

## 3. Important Tokenization Algorithms

### 1. BPE (Byte Pair Encoding)

- Repeatedly merges the most frequent adjacent token pairs.
- **Example:** `l o w e r` → `lo w e r` → `low er`
- **Core idea:** Frequently occurring character combinations become reusable tokens.
- **Easy recall:** **Merge frequent pairs.**

### 2. WordPiece

- Learns a vocabulary of subwords based on how well they explain the training data.
- Selects subword units using a likelihood-based objective.
- **Example:** `playing` → `play | ##ing`
- **Core idea:** Build useful subwords based on statistical likelihood.
- **Easy recall:** **Learn useful word pieces.**

### 3. Unigram

- Starts with a large candidate vocabulary of subwords.
- Removes less useful tokens while evaluating how well the vocabulary represents the data.
- **Example:** `playing` → `play | ing`
- **Core idea:** Find an effective vocabulary by removing less useful subwords.
- **Easy recall:** **Start large, remove less useful tokens.**

### 4. Byte-Level BPE

- Applies BPE to byte representations instead of directly starting with characters.
- Can represent arbitrary text, including unusual characters and unseen words.
- **Example:** Text → Bytes → BPE tokens.
- **Core idea:** Byte-based representation improves text coverage.
- **Easy recall:** **Bytes + BPE = Broad text coverage.**

---

## 4. Interview Questions & Answers

### Q1. Why do two different LLMs produce different token counts for the same sentence? Does fewer tokens mean a better tokenizer?

- **Answer:**

  Different LLMs produce different token counts because they use different tokenizers, vocabularies, and merging strategies. So, one tokenizer might represent an entire word as a single token, while another splits it into multiple subword tokens.

  Fewer tokens can reduce API costs and context-window usage, but it doesn't necessarily mean a better tokenizer.

  **A good tokenizer should balance token efficiency, language coverage, and overall model performance.**

---

### Q2. Your tokenizer performs well in English but produces more tokens for Telugu and Arabic. What production problems could this create, and how would you improve it?

- **Answer:**

  If a tokenizer performs well in English but generates more tokens for Telugu and Arabic, it indicates poor multilingual token efficiency.

  In production, this can lead to higher API costs, increased latency, context-window pressure, and potential input truncation.

  To improve it, I would first benchmark token efficiency across supported languages. Then, I would evaluate multilingual tokenizers based on token efficiency, language understanding, cost, and latency.

  If necessary, I would consider improving or retraining the tokenizer, while accounting for the model's retraining requirements.

  My goal would be to achieve consistent multilingual performance without compromising accuracy or operational efficiency.

---

### Q3. Model A uses fewer tokens but performs poorly in Telugu. Model B uses more tokens but understands Telugu much better. Which would you choose, and how would you justify your decision?

- **Answer:**

  I would choose **Model B** because understanding the user's language correctly is more important than simply minimizing token usage.

  Although Model B consumes more tokens, its better Telugu understanding can provide more accurate responses and a better user experience.

  However, I would compare both models based on accuracy, latency, and overall cost before making the final decision.

  If Model B delivers better quality at an acceptable operational cost, I would choose it.

  **Ultimately, I would prioritize language understanding and response quality over token efficiency alone.**

---

### Q4. Engineering: How does tokenization affect inference cost?

- **Answer:**

  "Tokenization determines how much text becomes tokens. Since LLM APIs charge based on token usage, more tokens mean higher costs and more context consumption. So, I optimize prompts and avoid sending unnecessary information."

---

### Q5. Architecture: How would you manage token limits in a RAG application?

- **Answer:**

  "I wouldn't send all retrieved documents to the LLM. I would retrieve relevant chunks, rerank them, and select only the most useful ones based on the token budget. I would also reserve space for instructions, conversation history, and the response."

---

### Q6. Advanced: What happens if a tokenizer and model vocabulary are incompatible?

- **Answer:**

  "An LLM depends on its tokenizer to convert text into the correct token IDs. If the tokenizer is incompatible, the model may receive IDs that don't match its learned embeddings, resulting in poor or incorrect outputs. That's why I always use the tokenizer designed for that model."

---

