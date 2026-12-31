
# Transformer Architecture

A Transformer is a neural network architecture designed to understand relationships between tokens and process sequences efficiently using attention mechanisms.

## 2. What problem does it solve?

Before Transformers, many sequence-processing models used architectures such as RNNs and LSTMs.

Some limitations included:
- Processing sequences step by step.
- Difficulty capturing long-range relationships.
- Limited parallel processing during training.

Transformers introduced attention-based processing, allowing tokens to interact with other tokens without relying on sequential recurrent processing.

## 3. Major Building Blocks

The major building blocks are:

1. **Input Embeddings:** Convert token IDs into numerical vectors.
2. **Positional Encoding:** Provides information about token positions.
3. **Self-Attention:** Determines how tokens relate to other tokens.
4. **Multi-Head Attention:** Allows the model to learn different types of relationships.
5. **Feed-Forward Network:** Further processes each token's representation.
6. **Residual Connections and Layer Normalization:** Help stabilize and improve deep-network training.
7. **Output Layer:** Produces predictions, such as the next token in a GPT-style model.

# Self-Attention

- Self-Attention allows each token in a sequence to understand its relationship with other tokens. 
- It uses Query, Key, and Value vectors to identify relevant information and combine it into a contextual representation. 
- This helps the Transformer understand the meaning of words based on their surrounding context."

**Easy Recall:** Tokens interact → Find relevant context → Build contextual meaning.

## Transformer Architecture Diagrams

**1. Transformer Encoder-Decoder Architecture**
![Transformer Encoder-Decoder Architecture](Images/Transformer_Encoder_Decoder.png)

**2. Transformer Attention Layer**

![Transformer Attention Laye](Images/Attention_Layer.png)
---

# Transformer Architecture – Interview Questions

### 1. Why do Transformers use Attention?

- **Answer:**

  "Transformers use Attention because understanding individual words alone is not enough. Attention helps each token focus on other relevant tokens and understand their relationships. This allows the model to capture context and make better predictions."

---

### 2. How does a Transformer understand the different meanings of the same word?

- **Answer:**

  "Transformers understand words based on their surrounding context. For example, 'bank' can mean a financial institution or the side of a river. Words like 'money' or 'river' help the model understand the intended meaning. Self-Attention helps capture these relationships."

---

### 3. How does Attention decide which tokens are important?

- **Answer:**

  "Attention uses three vectors: Query, Key, and Value. Query represents what information a token is looking for, Key helps measure how relevant other tokens are, and Value contains the actual information. The model compares Queries with Keys, calculates attention weights using Softmax, and uses those weights to combine the Values."

---

### 4. How does Attention identify relevant words in a sentence?

**Example:**

"The cat sat on the mat because it was tired."

- **Answer:**

  "When the model processes the word 'it', it uses its Query to compare against the Keys of other tokens. Based on the attention scores, it assigns different weights to those tokens. The word 'cat' may receive a higher weight because it provides relevant context. This helps the model build a better understanding of the sentence."

---

### 5. Why do Transformers use Multi-Head Attention instead of a single attention head?

- **Answer:**

  "Transformers use Multi-Head Attention because a single attention head may not capture every relationship effectively. Multiple heads perform attention in parallel and can learn different patterns in the same input. Their outputs are combined to create a richer representation of the context."

---

### 6. What is the difference between Self-Attention and Multi-Head Attention?

- **Answer:**

  "Self-Attention allows tokens within the same sequence to understand their relationships with one another. Multi-Head Attention performs multiple attention operations in parallel, allowing the model to capture different patterns at the same time. In simple terms, Self-Attention explains how tokens interact, while Multi-Head Attention captures multiple relationships simultaneously."

---

### 7. Why is Positional Encoding important in Transformers?

- **Answer:**

  "Self-Attention does not inherently understand the original order of tokens. For example, 'I love AI' and 'AI love I' contain the same words but have different meanings. Positional Encoding adds position information to token representations, helping the Transformer understand the order of words in a sentence."

---

### 8. What are the major limitations of Transformer architecture?

- **Answer:**

  "Transformers require significant computational power and memory, especially when processing long sequences. Their self-attention mechanism becomes expensive as the sequence length increases. They also have context window limitations and can sometimes generate incorrect information. So, despite their strong performance, resource usage and reliability remain important challenges."

---

### 9. Why are Transformers computationally expensive, and how does their complexity affect performance?

- **Answer:**

  "Transformers are computationally expensive mainly because self-attention compares tokens with other tokens in a sequence. Its computation and attention memory generally grow quadratically with sequence length. This increases GPU usage, memory consumption, and inference latency. As a result, processing longer inputs requires more resources and can increase operational costs."

---

### 10. What trade-offs would you consider when deploying a Transformer model in production?

- **Answer:**

  "When deploying a Transformer in production, I would balance model accuracy, inference latency, memory usage, and operating cost. A larger model may provide better results but require more resources. I would consider techniques like quantization, batching, and KV caching to improve efficiency. The final choice would depend on the application's accuracy requirements, traffic, latency targets, and available infrastructure."


# Transformer Optimization Techniques

## 1. KV Caching

**Interview Answer:**

"KV Caching stores previously computed Key and Value vectors so the model doesn't need to recompute them for every new token. It reduces repeated computation and speeds up text generation, but requires additional GPU memory."

**Easy Recall:** Reuse past Keys and Values → Faster generation.

---

## 2. Quantization

**Interview Answer:**

"Quantization reduces the numerical precision of model weights, such as converting FP32 to INT8 or INT4. It reduces model size and memory usage, often improving inference speed, with a possible trade-off in accuracy."

**Easy Recall:** Lower precision → Less memory → Lower cost.

---

## 3. Batching

**Interview Answer:**

"Batching processes multiple requests together instead of handling each request separately. It improves GPU utilization and throughput, but larger batches can increase waiting time and memory usage."

**Easy Recall:** Process requests together → Better throughput.

---

# Quick Interview Revision

| Technique | Main purpose | Trade-off |
|---|---|---|
| KV Caching | Faster token generation | More GPU memory |
| Quantization | Reduce model size and memory | Possible accuracy loss |
| Batching | Improve throughput | Possible latency increase |