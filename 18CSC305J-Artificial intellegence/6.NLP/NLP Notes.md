# NLP Notes

> The code from these notes is in [NLP Notes_code.ipynb](NLP%20Notes_code.ipynb).

## Index

- [1. Recurrent Neural Networks](#1-recurrent-neural-networks)
  - [1.1 RNN--are sequence models...not limited to nlp](#rnn-are-sequence-models-not-limited-to-nlp)
  - [1.2 Recurrent Neural Network (RNN) Formulas](#recurrent-neural-network-rnn-formulas)
  - [1.3 Simple RNN with 4 Neurons](#simple-rnn-with-4-neurons)
  - [1.4 Code Overview](#code-overview)
  - [1.5 Understanding the Vanishing Gradient Problem in RNNs](#understanding-the-vanishing-gradient-problem-in-rn)
- [2. Sequence Models](#2-sequence-models)
  - [2.1 NLP Models Overview](#nlp-models-overview)
  - [2.2 Bidirectional RNN (BiRNN)](#bidirectional-rnn-birnn)
  - [2.3 LSTM (Long Short-Term Memory)](#lstm-long-short-term-memory)
  - [2.4 Bidirectional LSTM (BiLSTM)](#bidirectional-lstm-bilstm)
  - [2.5 Gated Recurrent Unit (GRU)](#gated-recurrent-unit-gru)
- [3. Encoder-Decoder Models](#3-encoder-decoder-models)
  - [3.1 Sequence-to-Sequence (Seq2Seq) Architecture](#sequence-to-sequence-seq2seq-architecture)
  - [3.2 Encoders and Decoders: Types and Variants](#encoders-and-decoders)
- [4. Attention and Transformers](#4-attention-and-transformers)
  - [4.1 Attention Mechanism](#1-attention-mechanism)
  - [4.2 Attention Mechanism Overview](#attention-mechanism-overview-self-attention-a-broa)
  - [4.3 Self-Attention Calculation](#self-attention-calculation)
  - [4.4 mistral 7b model prediction](#mistral-7b-model-prediction)
  - [4.5 Transformer Architecture-Attention in Transformers-2017 : Transformers can be...](#transformer-architecture-attention-in-transformers)
  - [4.6 Parameters Count in Transformer Architecture](#parameters-count-in-transformer-architecture)
- [5. Pre-trained Models: BERT, GPT, DeepSeek](#5-pre-trained-models-bert-gpt-deepseek)
  - [5.1 BERT Overview](#bert-overview)
  - [5.2 GPT Overview](#gpt-overview)
  - [5.3 GPT Model Evolution Overview](#gpt-model-evolution-overview)
  - [5.4 DeepSeek R1 Overview](#deepseek-r1-overview)
  - [5.5 now](#now)
- [6. LLM Training: Pretraining, Fine-tuning and Distillation](#6-llm-training)
  - [6.1 Pretraining](#llm-pretraining)
  - [6.2 Post-training (Fine-tuning)](#llm-post-training-fine-tuning)
  - [6.3 Knowledge Distillation](#knowledge-distillation)
  - [6.4 Tokens, Not Characters: Why LLMs Should Use Tools](#llm-tokens-not-characters)
  - [6.5 Related Model Notes](#llm-related-model-notes)

---

<a id="index"></a>

## INDEX:
1. model training things
2. RNN
3. simple rnn from scratch
4. vanishing gradient
5. Model overview
6. birnn
7. lstm
8. bilstm
9. gru
10. sequence to sequence types
11. encoder decoder archi
12. attention and transformer
13. bert
14. gpt
15. deep seek r1

---

<a id="1-recurrent-neural-networks"></a>

# 1. Recurrent Neural Networks

<a id="rnn-are-sequence-models-not-limited-to-nlp"></a>

## 1.1 RNN--are sequence models...not limited to nlp
https://karpathy.github.io/2015/05/21/rnn-effectiveness/

---

https://medium.com/@thisislong/building-a-recurrent-neural-network-from-scratch-ba9b27a42856

---

<a id="recurrent-neural-network-rnn-formulas"></a>

## 1.2 Recurrent Neural Network (RNN) Formulas
![image.png](images/nlp-notes/cell09_image.png)

<a id="121-input-transformation"></a>

### 1.2.1 Input Transformation
1. At each time step $t$, the input vector $x_t$ is transformed by weights:

   $$
   s_t = W \cdot a_{t-1} + U \cdot x_t + b
   $$
   where:
   - $W$ and $U$ are weight matrices for the hidden state and input.
   - $b$ is the bias term.

<a id="122-activation-function"></a>

### 1.2.2 Activation Function
2. The hidden state $s_t$ is passed through an activation function (e.g., $\tanh$) to obtain $a_t$:
   $$
   a_t = \tanh(s_t)
   $$

<a id="123-output-prediction"></a>

### 1.2.3 Output Prediction
3. Output is calculated using weights $V$:
   $$
   o_t = V \cdot a_t + c
   $$
   where $c$ is the output bias.

4. Predicted output $\hat{y}_t$ is generated using the softmax activation function:
   $$
   \hat{y}_t = \text{softmax}(o_t)
   $$

<a id="124-loss-calculation"></a>

### 1.2.4 Loss Calculation
5. Cross-entropy loss is used for each time step:
   $$
   L_t = -y_t \cdot \log(\hat{y}_t)
   $$

<a id="125-backpropagation-through-time-bptt"></a>

### 1.2.5 Backpropagation Through Time (BPTT)
![image-2.png](images/nlp-notes/cell09_image-2.png)
#### Gradients at Output Layer
6. Gradient of loss w.r.t. output $\hat{y}_t$:
   $$
   \frac{\partial L_t}{\partial \hat{y}_t} = \hat{y}_t - y_t
   $$

7. Gradients of weights $V$ and bias $c$:
   $$
   \frac{\partial L_t}{\partial V} = \frac{\partial L_t}{\partial o_t} \cdot a_t
   $$
   $$
   \frac{\partial L_t}{\partial c} = \frac{\partial L_t}{\partial o_t}
   $$

#### Gradients at Hidden State
8. Gradient of $L_t$ w.r.t. $a_t$:
   $$
   \frac{\partial L_t}{\partial a_t} = V \cdot \frac{\partial L_t}{\partial o_t}
   $$
Since the activation at step $t$ contributes both to the output at step $t$ and the activation of the next step $t+1$, we need to add the gradients from the current output and the next time step's loss to get the total gradient of the current activation.

The total gradient of $a_t$ is:

$$
\frac{\partial L}{\partial a_t} = \frac{\partial L_t}{\partial a_t} + W \cdot \frac{\partial L_{t+1}}{\partial a_{t+1}}
$$

This ensures dependencies across time steps are considered when updating weights in RNNs.

9. Gradient of $s_t$:
   $$
   \frac{\partial L_t}{\partial s_t} = (1 - \tanh(s_t)^2) \cdot \frac{\partial L_t}{\partial a_t}
   $$

#### Gradients of Weight Matrices $W$ and $U$
10. For $W$ and $U$:
    $$
    \frac{\partial L_t}{\partial W} = a_{t-1} \cdot \frac{\partial L_t}{\partial s_t}
    $$
    $$
    \frac{\partial L_t}{\partial U} = x_t \cdot \frac{\partial L_t}{\partial s_t}
    $$

---

<a id="simple-rnn-with-4-neurons"></a>

## 1.3 Simple RNN with 4 Neurons

<a id="rnn-structure"></a>

### 1.3.1 RNN Structure

For our RNN, we will assume:
- **Input size**: 3 (features)
- **Hidden layer size**: 4 (neurons)
- **Output size**: 1 (for simplicity)

#### Diagram of the RNN

```
Input Layer         Hidden Layer         Output Layer
   x1 ────┐
           │
   x2 ────┼──> h1 ────┐
           │          │
   x3 ────┼──> h2 ───> o
           │          │
           └──> h3 ───┘
           │
           └──> h4
```

<a id="parameter-calculation"></a>

### 1.3.2 Parameter Calculation

To compute the number of parameters in this RNN, we consider:
1. **Input weights**: The weights connecting the input layer to the hidden layer.
2. **Recurrent weights**: The weights connecting the hidden layer to itself.
3. **Biases**: Each neuron in the hidden layer has a bias.

#### Formula for RNN Parameters

The number of parameters can be calculated using the following formula:

$$
\text{Total Parameters} = (\text{input size} \times \text{hidden size}) + (\text{hidden size} \times \text{hidden size}) + \text{hidden size} + \text{output size}
$$

Where:
- Input weights = $ \text{input size} \times \text{hidden size} $
- Recurrent weights = $ \text{hidden size} \times \text{hidden size} $
- Biases for hidden layer = $ \text{hidden size} $
- Bias for output layer = $ 1 $

#### Applying Values

For our RNN:
- Input size ($i$) = 3
- Hidden size ($h$) = 4
- Output size ($o$) = 1

Now substituting into the formula:

1. Input weights: $ 3 \times 4 = 12 $
2. Recurrent weights: $ 4 \times 4 = 16 $
3. Hidden biases: $ 4 $
4. Output bias: $ 1 $

#### Total Calculation

Now, summing these values:

$$
\text{Total Parameters} = 12 + 16 + 4 + 1 = 33
$$

Thus, the total number of parameters in this simple RNN is **33**.

<a id="summary"></a>

### 1.3.3 Summary

In summary, we constructed a simple RNN with:
- **Input Size**: 3
- **Hidden Layer Size**: 4
- **Output Size**: 1

The total number of parameters calculated is **33**, derived from the input weights, recurrent weights, and biases associated with both the hidden and output layers.
 

Where:
- $ i $ = input size
- $ h $ = number of hidden units
- $ o $ = output size

 

| **Model Type**       | **Formula**                                                                                     | **Explanation**                                                                                                                                                  |
|-----------------------|-------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Simple RNN**        | $$ (i \times h) + (h \times h) + h $$                                                         | - Input weights: $i \times h$ (input to hidden) <br> - Recurrent weights: $h \times h$ (hidden to hidden) <br> - Biases: $h$ (one per unit)                |
| **One-to-One RNN**   | $$ (i \times h) + (h \times h) + h + (h \times o) + o $$                                     | - Includes output weights: $h \times o$ (hidden to output) <br> - Bias for output: $o$                                                                          |
| **One-to-Many RNN**   | $$ (i \times h) + (h \times h) + h + (h \times o_t) + o_t $$                                 | - Similar to One-to-One but accounts for multiple outputs over time steps: $o_t$ is the number of output time steps.                                          |
| **Many-to-One RNN**  | $$ (i \times h) + (h \times h) + h + (h \times o) + o $$                                     | - Same as One-to-One; processes multiple inputs to produce a single output.                                                                                   |
| **Many-to-Many RNN**  | $$ (i \times h) + (h \times h) + h + (h \times o_t) + o_t $$                                 | - Similar to One-to-Many; handles sequences of inputs and outputs.                                                                                            |
| **LSTM**              | $$ 4 \times (h \times (i + h) + h) $$                                                         | - 4 gates: input, forget, output, and cell state <br> - Each gate has weights for input and hidden states plus biases.                                        |
| **GRU**               | $$ 3 \times (h \times (i + h) + h) $$                                                         | - 3 gates: update and reset gates <br> - Similar structure as LSTM but fewer parameters due to simpler architecture.                                           |
| **Bidirectional RNN** | $$ 2[(i \times h) + (h \times h) + h] + 2[(h \times o_t) + o_t] $$                          | - Processes inputs in both directions <br> - Factor of 2 accounts for both forward and backward passes through the network.                                    |

> Code example 1 is in [NLP Notes_code.ipynb](NLP%20Notes_code.ipynb)

---

![xyz.png](images/nlp-notes/cell14_xyz.png)

---

<a id="code-overview"></a>

## 1.4 Code Overview

The code implements a basic RNN to classify sentences as positive or negative sentiment. It involves the following main components:

1. **Activation Function**: The **sigmoid** function is used to introduce non-linearity in the network.

2. **Weight Initialization**: The network has weights connecting the input to the hidden layer (`Wxh`), hidden to hidden layer (`Whh`), and hidden to output layer (`Why`), along with biases (`bh` for hidden and `by` for output).

3. **Data Preparation**: The training data consists of sentences with corresponding labels (1 for positive, 0 for negative). The sentences are converted into one-hot encoded vectors.

4. **Forward and Backward Pass**: The `forward_backward` function performs the forward pass to compute predictions and then calculates gradients for the backward pass to update weights.

5. **Training Loop**: The model is trained over multiple epochs, iterating through each training example.

6. **Prediction Function**: A separate function to make predictions on new input sentences.

<a id="141-detailed-explanation"></a>

### 1.4.1 Detailed Explanation

<a id="142-activation-functions"></a>

### 1.4.2 **Activation Functions**

```python
def sigmoid(x):
    return 1 / (1 + np.exp(-x))
```

- The **sigmoid function** maps any real-valued number to the range (0, 1). This is useful for modeling probabilities, which is suitable for binary classification tasks.

<a id="143-weight-initialization"></a>

### 1.4.3 **Weight Initialization**

Weights and biases are initialized randomly and set to zeros:

```python
Wxh = np.random.randn(hidden_size, input_size)  # Input to hidden weights
Whh = np.random.randn(hidden_size, hidden_size) # Hidden to hidden weights
Why = np.random.randn(output_size, hidden_size) # Hidden to output weights
bh = np.zeros((hidden_size, 1))
by = np.zeros((output_size, 1))
```

- `Wxh`: Weights connecting the input layer to the hidden layer.
- `Whh`: Weights connecting the hidden layer to itself (for maintaining the hidden state).
- `Why`: Weights connecting the hidden layer to the output layer.
- `bh` and `by`: Biases for the hidden and output layers.

<a id="144-data-preparation"></a>

### 1.4.4 **Data Preparation**

```python
data = [
    ("I love this product", 1),   # Positive
    ("This is the worst thing ever", 0),  # Negative
    ("I am so happy with this", 1),  # Positive
    ("I hate this", 0)  # Negative
]

# Create a simple vocabulary and one-hot encoding
vocabulary = ["I", "love", "this", "product", "the", "worst", "thing", "ever", "am", "so", "happy", "with", "hate"]
word_to_index = {word: i for i, word in enumerate(vocabulary)}
input_size = len(vocabulary)  # Update input size based on vocabulary
```

- The `data` array contains sentences along with their corresponding sentiment labels.
- A vocabulary is created, and a mapping from words to indices is established for one-hot encoding.

```python
def one_hot_encode(sentence):
    one_hot_vector = np.zeros((input_size, 1))
    for word in sentence.split():
        if word in word_to_index:
            one_hot_vector[word_to_index[word]] = 1
    return one_hot_vector
```

- The `one_hot_encode` function converts each sentence into a one-hot encoded vector that represents the presence of each word in the vocabulary.

<a id="145-forward-and-backward-pass-function"></a>

### 1.4.5 **Forward and Backward Pass Function**

```python
def forward_backward(X, Y, h_prev):
    global Wxh, Whh, Why, bh, by  # Declare globals at the beginning
    # Forward pass
    h = sigmoid(np.dot(Wxh, X) + np.dot(Whh, h_prev) + bh)  # Hidden state
    y_pred = sigmoid(np.dot(Why, h) + by)                   # Output prediction
    
    # Calculate loss (Mean Squared Error)
    loss = np.square(Y - y_pred) / 2
    
    # Backward pass
    dy = y_pred - Y                                         # Loss gradient w.r.t y_pred
    dWhy = np.dot(dy, h.T)                                  # Gradient w.r.t Why
    dby = dy                                                # Gradient w.r.t by
    
    dh = np.dot(Why.T, dy) * sigmoid_derivative(h)          # Gradient w.r.t h
    dWxh = np.dot(dh, X.T)                                  # Gradient w.r.t Wxh
    dWhh = np.dot(dh, h_prev.T)                             # Gradient w.r.t Whh
    dbh = dh                                                # Gradient w.r.t bh
    
    # Update weights and biases
    Wxh -= alpha * dWxh
    Whh -= alpha * dWhh
    Why -= alpha * dWhy
    bh -= alpha * dbh
    by -= alpha * dby
    
    return loss, h
```

- **Forward Pass**:
  - The hidden state `h` is computed using the current input `X`, the previous hidden state `h_prev`, and the biases.
  - The output prediction `y_pred` is calculated based on the hidden state.

- **Loss Calculation**:
  - The loss is calculated using Mean Squared Error (MSE) as the metric to evaluate the performance of the model.

- **Backward Pass**:
  - Gradients of the loss with respect to predictions, weights, and biases are computed using backpropagation. The chain rule is applied to propagate gradients backward through the network.
  
- **Weight Update**:
  - The weights and biases are updated based on the calculated gradients and the learning rate `alpha`.

<a id="146-training-loop"></a>

### 1.4.6 **Training Loop**

```python
for epoch in range(epochs):
    for x, y in zip(X, Y):  # Iterate through each training example
        loss, h_prev = forward_backward(x, y.reshape(-1, 1), h_prev)
    if epoch % 10 == 0:
        print(f"Epoch {epoch}, Loss: {loss.mean():.4f}")
```

- The outer loop runs for a specified number of `epochs`, and the inner loop processes each training example.
- The hidden state is updated for each example, and the loss is printed every 10 epochs to monitor training progress.

<a id="147-prediction-function"></a>

### 1.4.7 **Prediction Function**

```python
def predict(sentence):
    h_prev = np.zeros((hidden_size, 1))
    one_hot_vector = one_hot_encode(sentence)
    h = sigmoid(np.dot(Wxh, one_hot_vector) + np.dot(Whh, h_prev) + bh)
    y_pred = sigmoid(np.dot(Why, h) + by)
    return 1 if y_pred[0][0] > 0.5 else 0
```

- The `predict` function takes a sentence as input, encodes it to a one-hot vector, computes the hidden state and prediction, and returns a label based on a threshold (0.5 in this case).

<a id="148-conclusion"></a>

### 1.4.8 Conclusion

The provided code implements a simple RNN for sentiment classification. It involves encoding sentences into a suitable format, performing forward and backward passes to learn the weights through training, and predicting sentiment for new sentences. The key concepts illustrated include activation functions, weight initialization, forward and backward propagation, and the training loop. 

---

<a id="understanding-the-vanishing-gradient-problem-in-rn"></a>

## 1.5 Understanding the Vanishing Gradient Problem in RNNs

The **vanishing gradient problem** is a significant issue in training Recurrent Neural Networks (RNNs). It occurs when gradients of the loss function become too small as they are propagated backward through the network, making it difficult for the model to learn long-term dependencies.

<a id="why-the-vanishing-gradient-problem-occurs"></a>

### 1.5.1 Why the Vanishing Gradient Problem Occurs

1. **Activation Functions**:
   - Many activation functions, like the sigmoid or tanh, squash their inputs to a small range (e.g., 0 to 1 for sigmoid). This can lead to very small gradients during backpropagation, especially when the inputs to these functions are large or small.
  
2. **Long Sequences**:
   - In RNNs, as the backpropagation goes through many time steps, the product of small gradients can lead to exponentially small gradients, effectively vanishing by the time they reach the earlier layers of the network.

3. **Weight Initialization**:
   - Poor weight initialization can exacerbate the problem, as it may lead to activation functions saturating early in training, further diminishing the gradients.

<a id="solutions-for-the-vanishing-gradient-problem"></a>

### 1.5.2 Solutions for the Vanishing Gradient Problem

1. **Weight Initialization**:
   - Using advanced weight initialization techniques like **He initialization** helps to keep the gradients in a suitable range during the early stages of training.

2. **Echo State Networks**:
   - Echo State Networks (ESNs) are a type of RNN that maintains a reservoir of hidden states. The weights to the hidden states are fixed, which helps mitigate the vanishing gradient problem.

3. **Use of LSTM/GRU Networks**:
   - Long Short-Term Memory (LSTM) and Gated Recurrent Unit (GRU) networks are specifically designed to handle long-term dependencies by incorporating gates that control the flow of information, effectively reducing the impact of vanishing gradients.

<a id="solutions-for-the-exploding-gradient-problem"></a>

### 1.5.3 Solutions for the Exploding Gradient Problem

While the vanishing gradient problem is significant, RNNs also face the **exploding gradient problem**, where gradients grow exponentially during backpropagation, leading to unstable updates.

#### Common Solutions

1. **Truncated Backpropagation**:
   - Limit the backpropagation to a fixed number of time steps, which can prevent the gradients from exploding due to a very long sequence.

2. **Selective Weight Updates**:
   - Instead of updating all the weights, selectively update certain weights to avoid drastic changes during training.

3. **Gradient Clipping**:
   - Implement gradient clipping techniques that cap the gradients at a certain threshold, preventing them from exceeding a specified value.

<a id="conclusion"></a>

### 1.5.4 Conclusion

The vanishing gradient problem is a common challenge in training RNNs, making it difficult for the model to learn long-term dependencies. Employing solutions such as weight initialization, LSTM/GRU architectures, and techniques for mitigating the exploding gradient problem can significantly improve training effectiveness.

![image-2.png](images/nlp-notes/cell16_image-2.png)

> Code example 2 is in [NLP Notes_code.ipynb](NLP%20Notes_code.ipynb)

---

Here’s a list of some of the most famous NLP models along with their development years and purposes:

---

<a id="2-sequence-models"></a>

# 2. Sequence Models

<a id="nlp-models-overview"></a>

## 2.1 NLP Models Overview

1. RNN (1986) - Developed for processing sequential data.

2. LSTM (1997) - Developed to address the vanishing gradient problem in RNNs.

3. GRU (2014) - Developed for efficient training while capturing dependencies in sequences.

4. CNNs for NLP (2014) - Adapted for capturing local patterns in text.

5. Transformers (2017) - Developed to handle long-range dependencies without recurrence.

6. BERT (2018) - Developed for bidirectional context representation in NLP tasks.

7. GPT (2018) - Developed for generating coherent and contextually relevant text.

8. T5 (2020) - Developed for text-to-text transfer tasks across various NLP applications.

9. RoBERTa (2019) - Developed as an optimized version of BERT for improved performance.

10. XLNet (2019) - Developed to capture bidirectional context while addressing limitations of BERT.

11. CLIP (2021) - Developed for understanding images and text together.

12. Claude (2023) - Developed to enhance conversational AI with a focus on context and relevance.


<a id="211-definitions"></a>

### 2.1.1 Definitions

- **Context Length**: The maximum number of tokens a model can process and retain context for at a time. Longer context lengths allow models to consider more text at once but increase computational requirements.
- **Input Sentence Length**: The total number of tokens in the input sequence, which a model handles as it processes the sentence. Models often truncate or split inputs exceeding their maximum context length.


<a id="212-table-of-models-with-context-length-input-sentence-lengt"></a>

### 2.1.2 Table of Models with Context Length, Input Sentence Length Capabilities, and Parameter Counts

| Model                    | Context Length (tokens) | Input Sentence Length (tokens) | Parameter Count       |
|--------------------------|-------------------------|--------------------------------|-----------------------|
| **LSTM / GRU**           | Up to 100-200           | Variable, optimal up to 100-200 | Varies (e.g., 1-2 million for typical sizes) |
| **Bidirectional LSTM / GRU** | Entire sentence (decays over long sentences) | Variable, optimal up to 100-200 | Varies (e.g., 2-4 million) |
| **Attention-Based Seq2Seq**  | Entire sentence       | Variable, optimal up to 500     | Varies (e.g., 1-3 million) |
| **Transformer (BERT)**   | Up to 512             | Fixed at 512 (extended in some versions) | 110 million (BERT-base) to 345 million (BERT-large) |
| **Transformer (GPT)**    | Up to 512 (GPT-2)     | Fixed at 512 (extended in some versions) | 117 million (GPT-2) to 1.5 billion (GPT-3) |
| **Longformer**           | Up to 4,096            | Up to 4,096                     | 149 million           |
| **GPT-3**                | Up to 2,048            | Up to 2,048                     | 175 billion           |
| **GPT-4**                | Up to 32,768 (varies by version) | Up to 32,768                   | Estimated over 1 trillion (exact count not disclosed) |
| **T5**                   | Up to 512 (T5-base) or 1,024 (T5-large) | Fixed at 512 or 1,024 | 220 million (T5-base) to 11 billion (T5-large) |
| **Reformer**             | Up to 64,000+          | Up to 64,000+                   | 122 million           |


---

---

BiRNN is an acyclic graph.

---

<a id="bidirectional-rnn-birnn"></a>

## 2.2 Bidirectional RNN (BiRNN)

<a id="221-overview"></a>

### 2.2.1 Overview
A Bidirectional RNN (BiRNN) is a type of Recurrent Neural Network that processes input sequences in both forward and backward directions. This allows the model to capture context from both past and future states, enhancing its understanding of sequential data.

<a id="222-key-features"></a>

### 2.2.2 Key Features
- **Dual Processing**: Consists of two RNN layers—one processing the sequence from start to end (forward) and the other from end to start (backward).
- **Contextual Awareness**: Improves performance on tasks by utilizing information from both directions.

<a id="223-architecture"></a>

### 2.2.3 Architecture
1. **Forward RNN**: Processes the input sequence from beginning to end.
2. **Backward RNN**: Processes the input sequence from end to beginning.
3. **Output Combination**: Outputs from both directions are combined (e.g., concatenated or summed).

<a id="224-parameters"></a>

### 2.2.4 Parameters
The total number of parameters can be calculated as:

$$
\text{Total Parameters} = 2 \times [(h \times (i + h) + h)]
$$

Where:
- $i$ = input size
- $h$ = number of hidden units

<a id="225-applications"></a>

### 2.2.5 Applications
- **Sentiment Analysis**
- **Machine Translation**
- **Named Entity Recognition (NER)**
- **Speech Recognition**

<a id="226-advantages"></a>

### 2.2.6 Advantages
- **Enhanced Contextual Understanding**: Captures dependencies more effectively than unidirectional models.

<a id="227-disadvantages"></a>

### 2.2.7 Disadvantages
- **Increased Complexity**: Requires more computational resources and longer training times.

---

<a id="lstm-long-short-term-memory"></a>

## 2.3 LSTM (Long Short-Term Memory)

<a id="231-summary-table"></a>

### 2.3.1 Summary Table

| Layer Type        | Number of Units               |
|-------------------|-------------------------------|
| **Input Layer**   | Varies (depends on features)  |
| **Hidden Layer**  | Varies (e.g., 32 to 512)      |
| **Output Layer**  | 1 (binary) / number of classes (multi-class) |


<a id="232-overview"></a>

### 2.3.2 Overview
LSTM is a type of Recurrent Neural Network (RNN) architecture designed to overcome the limitations of traditional RNNs, particularly the vanishing gradient problem. It was introduced by Hochreiter and Schmidhuber in 1997 and is particularly effective for tasks involving sequential data.

<a id="233-key-features"></a>

### 2.3.3 Key Features
- **Memory Cell**: LSTM includes a memory cell that can maintain information over long periods, allowing it to learn long-term dependencies.
- **Gating Mechanism**: LSTMs use three gates (input gate, forget gate, output gate) to control the flow of information into and out of the memory cell.

<a id="234-architecture"></a>

### 2.3.4 Architecture

![image.png](images/nlp-notes/cell21_image.png)

1. **Cell State ($c_t$)**: The internal memory that retains information over time.
2. **Hidden State ($h_t$)**: The output of the LSTM unit at each time step.
3. **Gates**:
   - **Forget Gate ($f_t$)**: Decides what information to discard from the cell state.
     $$ f_t = \sigma(W_f \cdot [h_{t-1}, x_t] + b_f) $$
   - **Input Gate ($i_t$)**: Determines what new information to store in the cell state.
     $$ i_t = \sigma(W_i \cdot [h_{t-1}, x_t] + b_i) $$
   - **Candidate Values ($\tilde{c}_t$)**: New candidate values to be added to the cell state.
     $$ \tilde{c}_t = \tanh(W_c \cdot [h_{t-1}, x_t] + b_c) $$
   - **Update Cell State ($c_t$)**: Combines old cell state and new candidate values.
     $$ c_t = f_t \cdot c_{t-1} + i_t \cdot \tilde{c}_t $$
   - **Output Gate ($o_t$)**: Decides what information to output.
     $$ o_t = \sigma(W_o \cdot [h_{t-1}, x_t] + b_o) $$
   - **Hidden State Update ($h_t$)**: Produces the output for the current time step.
     $$ h_t = o_t \cdot \tanh(c_t) $$

<a id="235-applications"></a>

### 2.3.5 Applications
LSTMs are widely used in various NLP tasks and other sequential data applications, including:
- **Language Translation**: Translating sentences from one language to another.
- **Speech Recognition**: Converting spoken language into text.
- **Time Series Forecasting**: Predicting future values based on past sequences.
- **Text Generation**: Generating coherent text based on input prompts.

<a id="236-advantages"></a>

### 2.3.6 Advantages
- **Long-Term Dependencies**: Capable of learning dependencies over long sequences, making them suitable for complex tasks.
- **Robustness to Vanishing Gradient**: Designed to mitigate the vanishing gradient problem common in traditional RNNs.

<a id="237-disadvantages"></a>

### 2.3.7 Disadvantages
- **Complexity**: More complex than standard RNNs, requiring more computational resources and time for training.
- **Overfitting**: Prone to overfitting, especially on smaller datasets.

<a id="238-summary"></a>

### 2.3.8 Summary
LSTM networks are a powerful tool for modeling sequential data due to their ability to retain and manipulate information over long periods. Their architecture, which includes a memory cell and gating mechanisms, allows them to effectively learn from complex patterns in data, making them a popular choice for various NLP tasks and beyond.

---

<a id="bidirectional-lstm-bilstm"></a>

## 2.4 Bidirectional LSTM (BiLSTM)

<a id="241-overview"></a>

### 2.4.1 Overview
A Bidirectional LSTM (BiLSTM) is an advanced type of Recurrent Neural Network (RNN) that processes sequential data in both forward and backward directions. This dual processing allows the model to capture context from both past and future states, making it particularly effective for tasks in Natural Language Processing (NLP).

<a id="242-key-features"></a>

### 2.4.2 Key Features
- **Dual LSTM Layers**: BiLSTM consists of two LSTM layers—one processing the input sequence in the forward direction and the other in the backward direction.
- **Improved Context Understanding**: By considering both preceding and following words, BiLSTMs enhance the model's ability to understand word meanings based on their context.

<a id="243-architecture"></a>

### 2.4.3 Architecture
The architecture of a BiLSTM can be illustrated as follows:

1. **Forward LSTM**: Processes the input sequence from start to end.
2. **Backward LSTM**: Processes the input sequence from end to start.

The outputs from both LSTMs are combined to produce the final output, which can be done through various methods such as concatenation, summation, or averaging.

![image.png](images/nlp-notes/cell22_image.png)

<a id="244-working-principles"></a>

### 2.4.4 Working Principles
1. **Input Sequence**: The input sequence is fed into both LSTMs.
2. **Forward Processing**: The forward LSTM captures information from previous time steps.
3. **Backward Processing**: The backward LSTM captures information from subsequent time steps.
4. **Output Combination**: The outputs from both directions are merged to form a comprehensive representation of the input sequence.

<a id="245-parameters"></a>

### 2.4.5 Parameters
The total number of parameters in a BiLSTM can be calculated using the formula:

$$
\text{Total Parameters} = 2 \times (h \times (i + h) + h)
$$

Where:
- $i$ = input size (number of features)
- $h$ = number of hidden units

<a id="246-explanation-of-parameters"></a>

### 2.4.6 Explanation of Parameters:
1. **Input Weights**:
   - Each gate in both LSTMs has weights connecting inputs to hidden states, contributing $h \times i$ for each direction.
2. **Recurrent Weights**:
   - Each gate has weights connecting hidden states to themselves, contributing $h \times h$ for each direction.
3. **Biases**:
   - Each gate has a bias term, contributing $h$ for each direction.

Since there are two sets of LSTMs (forward and backward), we multiply by 2.

<a id="247-applications"></a>

### 2.4.7 Applications
BiLSTMs are widely used in various NLP tasks, including:
- **Sentiment Analysis**: Understanding sentiment by considering context from both directions.
- **Machine Translation**: Translating sentences while capturing context effectively.
- **Named Entity Recognition (NER)**: Identifying entities within text using contextual clues.
- **Text Classification**: Classifying text into categories based on comprehensive context.

<a id="248-advantages"></a>

### 2.4.8 Advantages
- **Enhanced Contextual Understanding**: Captures dependencies more effectively than unidirectional models.
- **Improved Performance**: Often leads to better performance in NLP tasks due to richer context utilization.

<a id="249-disadvantages"></a>

### 2.4.9 Disadvantages
- **Increased Computational Complexity**: Requires more resources and time for training compared to unidirectional LSTMs.
- **Slower Training Times**: The dual processing may lead to longer training durations.

<a id="2410-summary"></a>

### 2.4.10 Summary
Bidirectional LSTMs are a powerful extension of traditional LSTMs, enabling them to process information from both past and future contexts. This capability makes them particularly effective for various NLP applications, enhancing performance in tasks that require a deep understanding of language structure and meaning.
 

---

---
---

![image.png](images/nlp-notes/cell23_image.png)

---

<a id="gated-recurrent-unit-gru"></a>

## 2.5 Gated Recurrent Unit (GRU)

<a id="251-overview"></a>

### 2.5.1 Overview
The Gated Recurrent Unit (GRU) is a type of Recurrent Neural Network (RNN) architecture introduced by Cho et al. in 2014. It simplifies the LSTM architecture while maintaining similar performance in modeling sequential data. GRUs are designed to capture dependencies in time series and natural language data effectively.

<a id="252-key-features"></a>

### 2.5.2 Key Features
- **Simplified Structure**: GRUs have two gates (update gate and reset gate) compared to LSTMs, which have three gates.
- **Fewer Parameters**: Due to their simpler architecture, GRUs typically have fewer parameters than LSTMs, making them faster to train and less prone to overfitting.

<a id="253-architecture"></a>

### 2.5.3 Architecture
The GRU architecture consists of:
1. **Update Gate ($z_t$)**: Determines how much of the past information needs to be passed along to the future.
   $$
   z_t = \sigma(W_z \cdot [h_{t-1}, x_t])
   $$

2. **Reset Gate ($r_t$)**: Decides how much of the past information to forget.
   $$
   r_t = \sigma(W_r \cdot [h_{t-1}, x_t])
   $$

3. **Candidate Hidden State ($\tilde{h}_t$)**: A potential new hidden state calculated using the reset gate.
   $$
   \tilde{h}_t = \tanh(W_h \cdot [r_t \odot h_{t-1}, x_t])
   $$

4. **New Hidden State ($h_t$)**: The updated hidden state is a combination of the previous hidden state and the candidate hidden state.
   $$
   h_t = (1 - z_t) \odot h_{t-1} + z_t \odot \tilde{h}_t
   $$

<a id="254-parameters"></a>

### 2.5.4 Parameters
The total number of parameters in a GRU can be calculated using the following formula:

$$
\text{Total Parameters} = 3 \times (h \times (i + h) + h)
$$

Where:
- $i$ = input size (number of features)
- $h$ = number of hidden units

#### Explanation of Parameters:
1. **Input Weights**:
   - Each gate has weights connecting inputs to hidden states, contributing $h \times i$.
2. **Recurrent Weights**:
   - Each gate has weights connecting hidden states to themselves, contributing $h \times h$.
3. **Biases**:
   - Each gate has a bias term, contributing $h$.

Since there are three components (update gate, reset gate, and candidate hidden state), we multiply by 3.

<a id="255-applications"></a>

### 2.5.5 Applications
GRUs are widely used in various NLP tasks and other sequential data applications, including:
- **Language Modeling**: Predicting the next word in a sentence.
- **Machine Translation**: Translating sentences from one language to another.
- **Speech Recognition**: Converting spoken language into text.
- **Time Series Prediction**: Forecasting future values based on historical data.

<a id="256-advantages"></a>

### 2.5.6 Advantages
- **Efficiency**: Faster training times due to fewer parameters compared to LSTMs.
- **Performance**: Often achieves comparable performance to LSTMs on various tasks.

<a id="257-disadvantages"></a>

### 2.5.7 Disadvantages
- **Limited Control**: Lacks an explicit cell state like LSTMs, which may impact performance on certain tasks requiring fine-grained memory control.

<a id="258-summary"></a>

### 2.5.8 Summary
GRUs are a powerful alternative to traditional RNNs and LSTMs for modeling sequential data. Their simplified architecture allows for efficient training while still capturing essential patterns in time-dependent data.

---

<a id="3-encoder-decoder-models"></a>

# 3. Encoder-Decoder Models

<a id="sequence-to-sequence-seq2seq-architecture"></a>

## 3.1 Sequence-to-Sequence (Seq2Seq) Architecture
![image.png](images/nlp-notes/cell25_image.png)
![image-2.png](images/nlp-notes/cell25_image-2.png)

<a id="311-encoder-decoder-architecture-and-its-evolution"></a>

### 3.1.1 Encoder-Decoder Architecture and Its Evolution


<a id="312-overview"></a>

### 3.1.2 Overview
The Sequence-to-Sequence (Seq2Seq) architecture is a model designed to transform one sequence into another. It is particularly useful for tasks where the input and output sequences may differ in length, such as machine translation, text summarization, and conversational agents.

<a id="313-components"></a>

### 3.1.3 Components
1. **Encoder**:
   - The encoder processes the input sequence and converts it into a context vector (a fixed-length representation). This vector captures the essential information from the input sequence.
   - Typically implemented using RNNs, LSTMs, or GRUs.

2. **Decoder**:
   - The decoder takes the context vector produced by the encoder and generates the output sequence one element at a time.
   - It uses the context vector as its initial hidden state and may also incorporate previously generated outputs to inform future predictions.

<a id="314-how-it-works"></a>

### 3.1.4 How It Works
1. **Encoding Phase**:
   - The input sequence is fed into the encoder, which processes it step-by-step.
   - At each time step, the encoder updates its hidden state based on the current input and the previous hidden state.
   - Once the entire input sequence is processed, the final hidden state serves as the context vector.

2. **Decoding Phase**:
   - The decoder initializes its hidden state with the context vector from the encoder.
   - It generates the output sequence by predicting one element at a time until a special end-of-sequence token is produced.
   - During decoding, attention mechanisms can be applied to allow the decoder to focus on different parts of the input sequence for each output element.

<a id="315-applications"></a>

### 3.1.5 Applications
- **Machine Translation**: Converting sentences from one language to another (e.g., English to Spanish).
- **Text Summarization**: Creating concise summaries of longer documents.
- **Speech Recognition**: Transcribing spoken language into text.
- **Chatbots**: Generating responses based on user input.

<a id="316-advantages"></a>

### 3.1.6 Advantages
- Flexibility in handling variable-length sequences for both input and output.
- Capable of learning complex mappings between sequences.

<a id="317-summary"></a>

### 3.1.7 Summary
The Seq2Seq architecture is a powerful framework for transforming sequences in various applications, leveraging encoders and decoders to handle diverse tasks in natural language processing and beyond. Its ability to manage variable-length sequences makes it particularly effective for complex tasks like translation and summarization.

---

<a id="encoders-and-decoders"></a>

## 3.2 Encoders and Decoders: Types and Variants

> Added section (not from the original notebook). It builds on the Seq2Seq section above and leads into Attention and Transformers below.

- **Encoder**: reads the input and turns it into vectors (one context vector, or one vector per token) that capture its meaning.
- **Decoder**: produces the output one token at a time, using what it has generated so far and, if there is an encoder, the encoder's vectors.

<a id="321-three-families-of-models"></a>

### 3.2.1 Three Families of Models

| Family | What it has | Attention used | Typical pre-training | Good for | Examples |
|---|---|---|---|---|---|
| **Encoder-only** | Encoder stack | Bidirectional self-attention (every token sees every token) | Masked language modeling (predict hidden words) | Understanding: classification, NER, embeddings, search | BERT, RoBERTa, DistilBERT, ALBERT, ELECTRA, DeBERTa |
| **Decoder-only** | Decoder stack | Causal (masked) self-attention (a token sees only earlier tokens) | Next-token prediction | Generation: chat, code, completion | GPT series, LLaMA, Mistral, DeepSeek |
| **Encoder-decoder** | Both, joined by cross-attention | Encoder: bidirectional; decoder: causal + cross-attention | Denoising / span corruption, translation | Input → different output: translation, summarization, speech-to-text | Original Transformer, T5, BART, mT5, MarianMT, Whisper |

<a id="322-different-encoders"></a>

### 3.2.2 Different Encoders

#### 1. RNN / LSTM / GRU Encoder
- Reads tokens left to right and updates a hidden state at each step.
- The **last hidden state** becomes the context vector passed to the decoder.
- **Problem**: the whole sentence is squeezed into one fixed-size vector (the bottleneck), so long inputs lose information.

#### 2. Bidirectional RNN Encoder (BiLSTM / BiGRU)
- Runs one RNN forward and one backward, then concatenates both hidden states for every token.
- Each token's vector knows the words on its left and on its right.
- Used with attention in early neural machine translation (Bahdanau et al., 2014) and in ELMo embeddings.

#### 3. CNN Encoder
- Stacks 1D convolutions over the token sequence; each layer widens the window of words a position can see.
- Runs in parallel (no step-by-step recurrence), so it trains faster than RNNs.
- Examples: ConvS2S (Gehring et al., 2017), ByteNet. In image captioning a CNN (e.g. ResNet) is the image encoder.

#### 4. Transformer Encoder
- Each layer = **multi-head self-attention** (no mask) + **feed-forward network**, each with a residual connection and LayerNorm.
- **Positional encodings** are added to the token embeddings because attention itself has no sense of order.
- Output: one contextual vector per input token, computed for all tokens in parallel.

#### 5. Pre-trained Encoder-only Models
- **BERT** (2018): masked language modeling + next sentence prediction.
- **RoBERTa**: BERT trained longer on more data, without next sentence prediction.
- **DistilBERT / ALBERT**: smaller and faster versions (distillation, parameter sharing).
- **ELECTRA**: learns to spot replaced tokens instead of predicting masked ones, which uses training data more efficiently.
- **DeBERTa**: separates content and position information in attention.
- **Sentence encoders** (e.g. Sentence-BERT): produce one vector per sentence, used for semantic search and RAG retrieval.

#### 6. Encoders for Other Data Types
- **Vision Transformer (ViT)**: splits an image into patches and treats them like tokens.
- **CLIP**: a text encoder and an image encoder trained so matching text and images land close together.
- **Whisper / wav2vec**: audio encoders that turn speech into vectors.
- **Autoencoder / VAE encoder**: compresses the input into a small latent vector (a VAE outputs a mean and variance).

<a id="323-different-decoders"></a>

### 3.2.3 Different Decoders

#### 1. RNN / LSTM / GRU Decoder
- Starts from the encoder's context vector as its first hidden state.
- At each step it takes the previous output token, updates its hidden state and predicts the next token, until it outputs an end-of-sequence token.
- **Teacher forcing**: during training the correct previous token is fed in instead of the model's own guess, which speeds up learning.

#### 2. Attention-based RNN Decoder
- Instead of one fixed context vector, at every step the decoder computes a **new context vector** as a weighted sum of all encoder states.
- **Bahdanau (additive) attention**, 2014: scores with a small feed-forward network.
- **Luong (multiplicative) attention**, 2015: scores with a dot product, which is simpler and faster.
- Removes the fixed-vector bottleneck; this is the step that led to the Transformer.

#### 3. Transformer Decoder (in an Encoder-Decoder Model)
Each layer has three parts:
1. **Masked self-attention** over the tokens generated so far (cannot look ahead).
2. **Cross-attention**: queries come from the decoder, keys and values from the encoder output.
3. **Feed-forward network**, with residual connections and LayerNorm around each part.

#### 4. Decoder-only Transformer (GPT style)
- Same as above but **without cross-attention**: the prompt and the answer are one sequence.
- Trained only on next-token prediction over huge amounts of text.
- Uses a **KV cache** at inference so earlier tokens' keys and values are not recomputed.
- Examples: GPT-1/2/3/4, LLaMA, Mistral, DeepSeek.

#### 5. Pointer / Copy Decoder
- Can either generate a word from the vocabulary or **copy a word straight from the input**.
- Helps with names and rare words in summarization (pointer-generator network, See et al., 2017).

#### 6. Decoders for Other Data Types
- **Autoencoder / VAE decoder**: rebuilds the input from the latent vector.
- **Image decoders**: upsampling / transposed convolutions; the U-Net in diffusion models acts as an encoder-decoder.
- **CTC decoding** in speech recognition: aligns audio frames to characters without a separate decoder network.

<a id="324-pre-trained-encoder-decoder-models"></a>

### 3.2.4 Pre-trained Encoder-Decoder Models
- **Original Transformer** (2017): built for translation.
- **T5** (2019): treats every task as text-to-text ("translate English to German: ...", "summarize: ..."); pre-trained by filling in removed spans.
- **BART** (2019): BERT-like encoder + GPT-like decoder, pre-trained to repair corrupted text; strong at summarization.
- **mT5, MarianMT, NLLB**: multilingual translation.
- **Whisper**: audio encoder + text decoder for speech recognition and translation.

<a id="325-decoding-strategies-how-the-decoder-picks-the-next-token"></a>

### 3.2.5 Decoding Strategies (How the Decoder Picks the Next Token)
| Strategy | How it works | Effect |
|---|---|---|
| **Greedy** | Always take the highest-probability token | Fast, but can be repetitive |
| **Beam search** | Keep the best *k* partial sentences at each step | Better for translation and summarization |
| **Top-k sampling** | Sample from the *k* most likely tokens | More varied text |
| **Top-p (nucleus) sampling** | Sample from the smallest set of tokens whose probabilities add up to *p* | Varied but still sensible; common in chat models |
| **Temperature** | Divides the scores before softmax: low = safer, high = more random | Controls creativity |

<a id="326-attention-masks-at-a-glance"></a>

### 3.2.6 Attention Masks at a Glance
| Where | Query from | Key / Value from | Mask |
|---|---|---|---|
| Encoder self-attention | Encoder | Encoder | None (sees the whole input) |
| Decoder self-attention | Decoder | Decoder | Causal (sees only earlier tokens) |
| Cross-attention | Decoder | Encoder | None over the encoder outputs |

<a id="327-summary"></a>

### 3.2.7 Summary
- Encoders **understand** the input; decoders **generate** the output.
- Evolution: RNN encoder-decoder → + attention → Transformer → split into encoder-only (BERT), decoder-only (GPT) and encoder-decoder (T5, BART) families.
- Pick encoder-only for classification and embeddings, decoder-only for open-ended generation, and encoder-decoder when the output is a transformed version of the input (translation, summarization, speech-to-text).

---

<a id="4-attention-and-transformers"></a>

# 4. Attention and Transformers

<a id="1-attention-mechanism"></a>

## 4.1 **Attention Mechanism**
   - **Improvement over LSTMs**: 
      - Attention lets models focus on relevant parts of the input for each output token rather than relying on the final hidden state. This selective focus reduces the memory limitations of LSTMs, which often lose contextual information in long sequences.
      - Enables “soft alignment” between input and output, which is particularly valuable in tasks like translation where certain input tokens correspond closely to specific output tokens.
   - **Drawback**:
      - While attention enhances sequence handling, it still depends on LSTM/GRU backbones in traditional Seq2Seq models, so some sequential limitations remain.
      - Increases computational complexity due to attention score calculations for every token pair.

<a id="411-transformer-architecture"></a>

### 4.1.1 **Transformer Architecture**
   - **Improvement over LSTMs and RNNs**:
      - Removes sequential dependencies by replacing RNNs with self-attention, allowing all tokens to be processed simultaneously and improving computation speed.
      - Scales more effectively with data and enables parallel processing, overcoming the inefficiency of sequential RNNs.
      - Positional encodings in Transformers provide an understanding of token order without relying on a sequential model.
   - **Drawback**:
      - Transformers are computationally expensive and require substantial memory, especially for long sequences due to the quadratic scaling of self-attention.
      - For smaller datasets or less complex tasks, the Transformer’s scale can lead to overfitting or unnecessarily high resource usage.

<a id="412-bert-style-bidirectional-encoding"></a>

### 4.1.2 **BERT-style Bidirectional Encoding**
   - **Improvement over LSTM-based Bi-directional Models**:
      - BERT’s masked language modeling allows it to consider both left and right contexts fully, enhancing the capture of bidirectional dependencies.
      - Pre-trained bidirectional embeddings enable fine-tuning for downstream tasks, yielding more nuanced, context-rich embeddings than what LSTMs or basic bidirectional RNNs offer.
   - **Drawback**:
      - BERT-style models cannot generate output sequences natively (e.g., translations); they’re mainly used for understanding tasks and require additional architectural changes for generation.
      - Masked language modeling adds complexity during pre-training, which demands significant resources for training large models like BERT.

---

<a id="attention-mechanism-overview-self-attention-a-broa"></a>

## 4.2 Attention Mechanism Overview--Self-Attention: A broader concept that can be used independently of any specific architecture.

<a id="421-model-name"></a>

### 4.2.1 Model Name
**Attention Mechanism**

<a id="422-year-introduced"></a>

### 4.2.2 Year Introduced
- The foundational attention model was introduced in **2014** by Bahdanau et al. in their paper titled "Neural Machine Translation by Jointly Learning to Align and Translate."

<a id="423-improvements-over-previous-models"></a>

### 4.2.3 Improvements Over Previous Models
- **Handling Long Sequences**: Attention mechanisms allow models to focus on relevant parts of the input sequence, improving the ability to handle long sequences compared to traditional RNNs.
- **Dynamic Weighting**: Instead of relying solely on the last hidden state, attention provides dynamic weights (attention scores) that determine the importance of each input token for generating each output token.

<a id="424-architecture-details"></a>

### 4.2.4 Architecture Details
1. **Global Attention**:
   - Considers all encoder states to compute attention weights for each decoder step.
   - The attention weights are calculated using:
     $$
     \alpha_{ij} = \text{softmax}\left(\frac{e_{ij}}{\sqrt{d_k}}\right)
     $$
   - Where $e_{ij}$ is the alignment score between the $i^{th}$ decoder state and the $j^{th}$ encoder state.

2. **Self-Attention**:
   - Computes attention scores within the same input sequence, allowing the model to relate different positions of the input effectively.
   - The self-attention mechanism can be represented as:
     $$
     \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
     $$

3. **Multi-Head Attention**:
   - Combines multiple attention heads to capture different types of relationships within the data.
   - Each head computes its own set of attention scores and outputs, which are concatenated and linearly transformed.

<a id="425-parameters-count"></a>

### 4.2.5 Parameters Count

![image.png](images/nlp-notes/cell29_image.png)

To calculate the parameters in an attention mechanism, consider the following components:

1. **Weight Matrices for Multi-Head Attention**:
   - For each head, there are three weight matrices: Query ($W_Q$), Key ($W_K$), and Value ($W_V$).
   - If the model dimension is $d_{\text{model}}$ and there are $h$ heads:
     - Each matrix has dimensions: $d_{\text{model}} \times \frac{d_{\text{model}}}{h}$.
     - Total parameters for one head:
       $$
       3 \times (d_{\text{model}} \times \frac{d_{\text{model}}}{h}) = 3 \times d_{\text{model}}^2 / h
       $$
     - For all heads:
       $$
       3 \times d_{\text{model}}^2
       $$

2. **Output Projection**:
   - After concatenating outputs from all heads, there is an additional linear transformation:
     $$
     \text{Parameters}_{\text{output}} = d_{\text{model}} \times d_{\text{model}}
     $$

3. **Total Parameters for Multi-Head Attention**:
   - Combining all components:
     $$
     \text{Total Parameters}_{\text{attention}} = 3 \times d_{\text{model}}^2 + d_{\text{model}}^2 = 4 \times d_{\text{model}}^2
     $$

4. **Feed-Forward Network**:
   - Each layer has two linear transformations (one for input and one for output):
     $$
     \text{Parameters}_{\text{feed-forward}} = 2 \times (d_{\text{model}} \times d_{\text{ff}})
     $$
   - Where $d_{\text{ff}}$ is the dimension of the feed-forward layer.

5. **Layer Normalization**:
   - Each layer normalization has parameters for scaling and shifting:
     $$
     \text{Parameters}_{\text{layer norm}} = 2 \times d_{\text{model}}
     $$

6. **Total Parameters for One Layer**:
   - Combining all components gives us:
     $$
     \begin{align*}
     \text{Total Parameters per layer} &= 4 \times d_{\text{model}}^2 + 2 \times (d_{\text{model}} \times d_{\text{ff}}) + 2 \times d_{\text{model}}
     \end{align*}
     $$

7. **Total Parameters for All Layers**:
   - If there are $N$ layers in the model, then the total parameters are:
     $$
     \begin{align*}
     \text{Total Parameters} &= N \times (\text{Total Parameters per layer})
     \end{align*}
     $$

<a id="426-example-calculation"></a>

### 4.2.6 Example Calculation
Assuming a model with:
- Model dimension ($d_{\text{model}}$) = 512
- Feed-forward dimension ($d_{\text{ff}}$) = 2048
- Number of heads ($h$) = 8
- Number of layers ($N$) = 6

1. **Multi-Head Attention Parameters**:
   $$
   4 \times (512^2) = 1,048,576
   $$

2. **Feed-Forward Network Parameters**:
   $$
   2 \times (512 \times 2048) = 2,097,152
   $$

3. **Layer Normalization Parameters**:
   $$
   2 \times 512 = 1,024
   $$

4. **Total Parameters per Layer**:
   $$
   1,048,576 + 2,097,152 + 1,024 = 3,146,752
   $$

5. **Total for All Layers**:
   $$
   N \times (\text{Total Parameters per layer}) = 6 \times 3,146,752 = 18,880,512
   $$

<a id="427-conclusion"></a>

### 4.2.7 Conclusion
The attention mechanism has revolutionized how neural networks process sequential data by allowing models to dynamically focus on relevant information. The parameter count provides insights into the model's complexity and capacity to learn from data effectively.

---

<a id="self-attention-calculation"></a>

## 4.3 **Self-Attention Calculation**

Let's consider a simple example where we have an input sequence with **3 tokens**, and each token is represented as a **3-dimensional vector**.

<a id="431-step-1-input-matrix"></a>

### 4.3.1 **Step 1: Input Matrix**
Let’s define the input matrix **X** as:

$$
X = \begin{bmatrix}
1 & 0 & 1 \\
0 & 1 & 1 \\
1 & 1 & 0
\end{bmatrix}
$$

<a id="432-step-2-weight-matrices-for-queries-keys-and-values"></a>

### 4.3.2 **Step 2: Weight Matrices for Queries, Keys, and Values**
We define learnable weight matrices **W_Q**, **W_K**, and **W_V**:

$$
W_Q = \begin{bmatrix}
1 & 0 & -1 \\
0 & 1 & 1 \\
-1 & 1 & 0
\end{bmatrix}, \quad
W_K = \begin{bmatrix}
0 & 1 & -1 \\
1 & 0 & 1 \\
-1 & 1 & 0
\end{bmatrix}, \quad
W_V = \begin{bmatrix}
1 & -1 & 0 \\
0 & 1 & 1 \\
-1 & 0 & 1
\end{bmatrix}
$$

<a id="433-step-3-compute-queries-keys-and-values"></a>

### 4.3.3 **Step 3: Compute Queries, Keys, and Values**

$$
Q = X W_Q, \quad K = X W_K, \quad V = X W_V
$$

Substituting the values:

$$
Q = \begin{bmatrix}
1 & 0 & 1 \\
0 & 1 & 1 \\
1 & 1 & 0
\end{bmatrix} \times
\begin{bmatrix}
1 & 0 & -1 \\
0 & 1 & 1 \\
-1 & 1 & 0
\end{bmatrix}
= \begin{bmatrix}
2 & 1 & 0 \\
-1 & 2 & 1 \\
1 & 1 & 0
\end{bmatrix}
$$

Similarly, computing **K** and **V**:

$$
K = \begin{bmatrix} 1 & 2 & 0 \\ -1 & 1 & 2 \\ 1 & 1 & 0 \end{bmatrix}, \quad
V = \begin{bmatrix} 2 & -1 & 1 \\ -1 & 2 & 2 \\ 1 & 0 & 1 \end{bmatrix}
$$

<a id="434-step-4-compute-attention-scores"></a>

### 4.3.4 **Step 4: Compute Attention Scores**
The attention scores are calculated using the scaled dot-product:

$$
A = \frac{QK^T}{\sqrt{d_k}}
$$

where \( d_k = 3 \) (dimension of keys). After computing \( QK^T \):

$$
QK^T = \begin{bmatrix} 5 & 1 & 3 \\ 1 & 6 & 1 \\ 3 & 1 & 2 \end{bmatrix},
$$

the scaled scores become:

$$
A = \begin{bmatrix} 2.89 & 0.58 & 1.73 \\ 0.58 & 3.46 & 0.58 \\ 1.73 & 0.58 & 1.15 \end{bmatrix}
$$

Applying softmax:

$$
S = \text{softmax}(A)
$$

<a id="435-step-5-compute-weighted-sum"></a>

### 4.3.5 **Step 5: Compute Weighted Sum**

$$
O = S \times V
$$

Final output matrix **O** contains the attended values.

---

<a id="436-multi-head-attention"></a>

### 4.3.6 **Multi-Head Attention**

For **multi-head attention**, we repeat the self-attention calculation multiple times with different **W_Q, W_K, W_V** matrices, then concatenate the results before applying a final projection.

$$
\text{MultiHead}(X) = \text{Concat}(\text{head}_1, \text{head}_2, ..., \text{head}_h) W_O
$$

where **h** is the number of heads.

---

<a id="mistral-7b-model-prediction"></a>

## 4.4 mistral 7b model prediction

<img src="/workspaces/ML--DL--NOTES/new_attention.png" width="500" alt="Attention Diagram">

[09:59, 26/2/2025] 🙃🙃🙃🙃: Here are all the questions you asked in this conversation:

1. How are QKV numbers found for a text or sentence?


2. Who decides the K, Q, V vectors to multiply initial values?


3. From which neural network are K, Q, V vectors computed?


4. How are K, Q, V vectors fed into the attention model, and how does the transformer get them?


5. Is it the self-attention layer that computes K, Q, V?


6. What does  mean in transformers?


7. How does  complexity arise in transformers?


8. If transformers use , does that mean RNNs became obsolete long ago?


9. Why do transformers support parallelism while RNNs don’t?


10. If transformers can process all input at once, why does context length need to increase? What is stopping it?


Would you like me to expand on any of these or organize them differently?
[10:01, 26/2/2025] 🙃🙃🙃🙃: # 🚀 From RNNs to Transformers: Evolution, Math, and Theory  

<a id="441-1-recurrent-neural-networks-rnns-and-their-limitations"></a>

### 4.4.1 *1️⃣ Recurrent Neural Networks (RNNs) and Their Limitations*

<a id="442-what-are-rnns"></a>

### 4.4.2 *What are RNNs?*
Recurrent Neural Networks (RNNs) process sequences *one step at a time* by maintaining a *hidden state* that carries information across time steps. Given an input sequence x_1, x_2, ..., x_T, an RNN updates its hidden state as:  

\[
h_t = f(W_h h_{t-1} + W_x x_t + b)
\]

where:  
- h_t is the hidden state at time t,  
- W_h, W_x are weight matrices,  
- f is an activation function (e.g., \tanh, ReLU),  
- x_t is the input at step t.  

<a id="443-why-did-rnns-fail-for-long-sequences"></a>

### 4.4.3 *Why Did RNNs Fail for Long Sequences?*

#### *1️⃣ Vanishing and Exploding Gradients*
Backpropagation Through Time (BPTT) computes gradients across *many time steps*, leading to:  
- *Vanishing gradients* → Long-range dependencies are lost.  
- *Exploding gradients* → Large gradients cause instability.  

#### *2️⃣ Sequential Computation (No Parallelism)*
- *Each token must wait* for the previous token's computation.  
- *GPU acceleration is limited*, making RNNs slow.  

#### *3️⃣ Memory Bottlenecks*
- *Fixed-size hidden state* limits how much past information can be stored.  
- Even *LSTMs and GRUs* (which introduced gates) struggle with very long contexts.  

<a id="444-2-the-birth-of-transformers-overcoming-rnn-limitations"></a>

### 4.4.4 *2️⃣ The Birth of Transformers: Overcoming RNN Limitations*

<a id="445-what-are-transformers"></a>

### 4.4.5 *What Are Transformers?*
Instead of processing text *sequentially, **transformers* use *self-attention* to process *all tokens at once*.  

🔹 *Key Concept: Attention Mechanism* 🔹  
Instead of a fixed hidden state, each token dynamically interacts with all other tokens using *Query (Q), Key (K), and Value (V) vectors*.

<a id="446-self-attention-scaled-dot-product-attention"></a>

### 4.4.6 *Self-Attention (Scaled Dot-Product Attention)*
For a sequence of n tokens:  
1. Compute *Query (Q), Key (K), and Value (V) matrices*:  
\[
   Q = X W_Q, \quad K = X W_K, \quad V = X W_V
\]
   where X is the input matrix, and W_Q, W_K, W_V are learned weight matrices.

2. Compute *Attention Scores* using dot product:  
\[
   \text{Scores} = Q K^T
\]

3. Apply *softmax normalization*:  
\[
   A = \text{softmax} \left(\frac{Q K^T}{\sqrt{d_k}}\right)
\]

4. Compute the weighted sum of values:  
\[
   \text{Output} = A V
\]

🔹 *Key Property: O(n^2) Complexity* 🔹  
- *Each token attends to every other token* → Requires an n \times n attention matrix.  
- *Faster than RNNs* because *all tokens are processed simultaneously*.  

<a id="447-3-transformer-architecture-from-attention-to-full-model"></a>

### 4.4.7 *3️⃣ Transformer Architecture (From Attention to Full Model)*

A Transformer consists of *multiple layers*, each with:  
1. *Multi-Head Self-Attention (MHA):* Expands attention by splitting Q, K, V into multiple heads.  
2. *Feed-Forward Network (FFN):* Applies a two-layer MLP to each token.  
3. *Residual Connections & Layer Normalization:* Stabilize training.  

<a id="448-full-transformer-block-equation"></a>

### 4.4.8 *Full Transformer Block Equation*
Each layer updates its representation as:  

\[
H' = \text{LayerNorm}(H + \text{MultiHeadAttention}(H))
\]

\[
H'' = \text{LayerNorm}(H' + \text{FFN}(H'))
\]

where H is the input representation.  

<a id="449-4-evolution-of-transformers-from-basic-to-long-context-m"></a>

### 4.4.9 *4️⃣ Evolution of Transformers: From Basic to Long-Context Models*

<a id="4410-1-original-transformer-vaswani-et-al-2017"></a>

### 4.4.10 *1️⃣ Original Transformer (Vaswani et al., 2017)*
- *Used for translation tasks (e.g., English → French).*
- *Max token length = 512*.

<a id="4411-2-bert-2018"></a>

### 4.4.11 *2️⃣ BERT (2018)*
- *Bidirectional transformer* for contextual embeddings.  
- Used *masked language modeling (MLM)*.  

<a id="4412-3-gpt-series-2018-present"></a>

### 4.4.12 *3️⃣ GPT Series (2018 - Present)*
- *GPT-2 (2019):* 1,024 tokens.  
- *GPT-3 (2020):* 2,048 tokens.  
- *GPT-4 (2023):* 8,192 - 32,768 tokens.  

<a id="4413-4-long-context-models"></a>

### 4.4.13 *4️⃣ Long-Context Models*
- *BigBird, Longformer (2020):* Sparse attention for 4K+ tokens.  
- *Claude 3 (2024):* Up to 200K tokens.  

<a id="4414-5-why-do-transformers-still-have-context-limits"></a>

### 4.4.14 *5️⃣ Why Do Transformers Still Have Context Limits?*

<a id="4415-1-quadratic-attention-cost-on2"></a>

### 4.4.15 *1️⃣ Quadratic Attention Cost (O(n^2))*
Each attention layer requires a full *n \times n attention matrix*, making longer sequences expensive.

<a id="4416-2-gpu-memory-constraints"></a>

### 4.4.16 *2️⃣ GPU Memory Constraints*
Each token requires *Q, K, V matrices, gradients, and activations*, quickly exhausting GPU memory.

<a id="4417-3-fixed-positional-encodings"></a>

### 4.4.17 *3️⃣ Fixed Positional Encodings*
Many transformers use *fixed-length embeddings*, making it harder to extrapolate to longer texts.

<a id="4418-6-modern-solutions-for-longer-contexts"></a>

### 4.4.18 *6️⃣ Modern Solutions for Longer Contexts*

🔹 *1️⃣ Sparse Attention (BigBird, Longformer):*  
   - Each token *attends only to nearby or important tokens* → Reduces complexity to O(n).  

🔹 *2️⃣ Linear Attention (Performer, Linformer):*  
   - Uses *kernel approximations* to compute attention in O(n).  

🔹 *3️⃣ Memory-Augmented Models (RWKV, Mamba):*  
   - Store long-term memories without full self-attention.  

🔹 *4️⃣ Retrieval-Augmented Generation (RAG):*  
   - Instead of increasing tokens, *retrieves external knowledge*.  

<a id="4419-7-summary-why-transformers-won-whats-next"></a>

### 4.4.19 *7️⃣ Summary: Why Transformers Won & What’s Next?*

✅ *Why Transformers Replaced RNNs:*  
- *Parallelism:* All tokens processed simultaneously.  
- *Long-Range Dependencies:* Self-attention captures relationships across long texts.  
- *Better Representations:* Multi-head attention learns multiple perspectives.  

🚀 *Future Directions:*  
- *Sparse and linear attention to handle longer texts efficiently.*  
- *Memory-efficient architectures to reduce computation.*  
- *Hybrid models combining transformers with retrieval mechanisms.*  

💡 *Final Thought:*  
Transformers are not just *better than RNNs—they have **redefined deep learning, powering **LLMs like GPT-4, Claude 3, and Gemini*.
[10:03, 26/2/2025] 🙃🙃🙃🙃: No, attention and seq-to-seq (sequence-to-sequence) models are not the same, but they are related. Let's break it down:


---

1️⃣ What is a Seq2Seq Model?

A sequence-to-sequence (Seq2Seq) model is a general framework used for tasks like:
✅ Machine translation (English → French)
✅ Text summarization
✅ Question answering

A Seq2Seq model typically consists of:

An Encoder: Processes the input sequence and generates a hidden representation.

A Decoder: Uses this hidden representation to generate the output sequence.


🔹 Originally, Seq2Seq models were built using RNNs (LSTMs/GRUs).


---

2️⃣ What is Attention?

Attention is a mechanism that helps the decoder focus on relevant parts of the input when generating output.

Before attention, Seq2Seq models used only the last hidden state of the encoder → Lost information for long sequences.

Attention dynamically weights different encoder states at each decoding step.


Mathematical Definition of Attention

Given encoder hidden states , attention computes:

\alpha_i = \text{softmax}(W_q h_i)

c = \sum_{i} \alpha_i h_i

where:

 = Encoder hidden states

 = Attention weights

 = Context vector (weighted sum of encoder states)


---

3️⃣ How Attention Evolved in Seq2Seq Models

1️⃣ Classic Seq2Seq (No Attention) – RNNs (2014)

Encoder → Single hidden state → Decoder

Problem: Long sentences lose information because the decoder only sees the final hidden state.


2️⃣ Seq2Seq + Attention (Bahdanau, 2015; Luong, 2015)

Instead of using just the last encoder state, attention allows the decoder to look at all encoder states.

Improved performance, especially for long sequences.


3️⃣ Self-Attention (Vaswani et al., 2017 – Transformers)

Replaced RNNs entirely → Each token attends to every other token in parallel.

Key difference: Instead of looking at encoder states, each token in a sequence attends to all other tokens in both encoder and decoder.


---

4️⃣ Seq2Seq vs. Attention: The Key Difference

🚀 Transformers completely removed RNNs by using self-attention, making training faster and more efficient.


---

5️⃣ Final Answer: Are Attention and Seq2Seq the Same?

❌ No. Seq2Seq is a model architecture, while attention is a technique used within it.
✅ Seq2Seq models can use attention, but attention is now used in many other architectures (like Transformers) beyond Seq2Seq.

Would you like an example code snippet to see the difference in action?
[10:04, 26/2/2025] 🙃🙃🙃🙃: Yes, transformers also follow an encoder-decoder structure, just like traditional Seq2Seq models. However, there are major differences between them in terms of how they process data and handle attention. Let's break it down systematically:


---

1️⃣ Traditional Seq2Seq (RNN-Based) vs. Transformer (Attention-Based)

📌 Traditional Seq2Seq (LSTM/GRU-based)

Uses Recurrent Neural Networks (RNNs) in both the encoder and decoder.

Encoder processes input sequentially, maintaining a hidden state.

Decoder generates tokens one by one, relying on the hidden state from the encoder.

Attention mechanism was added later to allow better access to previous states.


✅ Strengths: Works well for short sequences.
❌ Weaknesses: Slow, lacks parallelism, struggles with long-r…

---

<a id="transformer-architecture-attention-in-transformers"></a>

## 4.5 Transformer Architecture-Attention in Transformers-2017 : Transformers can be thought of as an evolution of sequence-to-sequence (seq2seq) models that incorporate attention mechanisms more extensively. Integral to the architecture itself, replacing the need for recurrent layers and allowing for parallel processing of input sequences.

<a id="451-model-name"></a>

### 4.5.1 Model Name
**Transformer**

<a id="452-improvements-over-previous-models"></a>

### 4.5.2 Improvements Over Previous Models
The Transformer architecture significantly improves upon traditional models like RNNs and LSTMs by:
- **Context Handling**: It can process entire sequences simultaneously, allowing for better handling of long-range dependencies without the vanishing gradient problem.
- **Scalability**: The architecture scales well with larger datasets and longer sequences due to its parallel processing capabilities.

<a id="453-architecture-details"></a>

### 4.5.3 Architecture Details
1. **Encoder-Decoder Structure**:
   - **Encoder**: Consists of multiple layers, each containing:
     - **Multi-Head Self-Attention Mechanism**: Computes attention scores across all tokens in the input sequence.
     - **Feed-Forward Neural Network**: Applies a linear transformation followed by a non-linearity (ReLU).
     - **Layer Normalization and Residual Connections**: Enhance training stability and performance.
   - **Decoder**: Similar to the encoder but includes:
     - **Masked Multi-Head Self-Attention**: Prevents attending to future tokens during training.
     - **Cross-Attention Layer**: Integrates information from the encoder output.

2. **Mathematics**:
   - The self-attention mechanism computes attention scores using:
     $$
     \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
     $$
   - Where $Q$, $K$, and $V$ are the query, key, and value matrices, respectively, and $d_k$ is the dimension of the keys.

3. **Positional Encoding**:
   - Since Transformers do not have a built-in sense of order, positional encodings are added to input embeddings to provide information about token positions.

<a id="454-advantages"></a>

### 4.5.4 Advantages
- **Parallel Processing**: Unlike RNNs, which process sequentially, Transformers can process all tokens simultaneously, leading to faster training times.
- **Long-Range Dependencies**: Effectively captures relationships between distant tokens in a sequence.
- **Flexibility**: Can be adapted for various tasks, including text generation, translation, and summarization.

<a id="455-good-for-tasks"></a>

### 4.5.5 Good for Tasks
- **Machine Translation**: Highly effective in translating text between languages.
- **Text Summarization**: Generates concise summaries from longer texts.
- **Image Captioning**: Generates textual descriptions based on visual inputs.
- **Conversational AI**: Powers chatbots and virtual assistants with contextual understanding.

<a id="456-summary"></a>

### 4.5.6 Summary
The Transformer architecture revolutionizes how sequential data is processed by leveraging self-attention mechanisms and parallel processing. Its ability to handle long-range dependencies and scalability makes it a foundational model in modern natural language processing tasks.

 

 ![image.png](images/nlp-notes/cell36_image.png)

---

<a id="parameters-count-in-transformer-architecture"></a>

## 4.6 Parameters Count in Transformer Architecture

The number of parameters in a Transformer model can be calculated based on its architecture components, particularly focusing on the encoder and decoder layers. Here’s how to determine the parameter count:

<a id="461-key-components"></a>

### 4.6.1 Key Components
1. **Embedding Layer**:
   - For both input and output embeddings, the number of parameters is given by:
     $$
     \text{Parameters}_{\text{embedding}} = \text{vocab\_size} \times \text{d}_{\text{model}}
     $$
   - Where $\text{vocab\_size}$ is the size of the vocabulary and $\text{d}_{\text{model}}$ is the dimension of the model (the size of the embeddings).

2. **Multi-Head Self-Attention**:
   - Each attention head has parameters for the query, key, and value matrices:
     $$
     \text{Parameters}_{\text{attention}} = 3 \times (\text{d}_{\text{model}} \times \frac{\text{d}_{\text{model}}}{\text{num\_heads}})
     $$
   - For $h$ heads, the total for all heads is:
     $$
     \text{Parameters}_{\text{multi-head attention}} = 3 \times h \times (\text{d}_{\text{model}}^2 / h) = 3 \times \text{d}_{\text{model}}^2
     $$

3. **Feed-Forward Network**:
   - Each layer has two linear transformations (one for input and one for output):
     $$
     \text{Parameters}_{\text{feed-forward}} = 2 \times (\text{d}_{\text{model}} \times \text{d}_{\text{ff}})
     $$
   - Where $\text{d}_{\text{ff}}$ is the dimension of the feed-forward layer.

4. **Layer Normalization**:
   - Each layer normalization has parameters for scaling and shifting:
     $$
     \text{Parameters}_{\text{layer norm}} = 2 \times \text{d}_{\text{model}}
     $$

5. **Total Parameters for One Encoder/Decoder Layer**:
   - Combining all components, we get:
     $$
     \begin{align*}
     \text{Total Parameters per layer} &= 3 \times \text{d}_{\text{model}}^2 + 2 \times (\text{d}_{\text{model}} \times \text{d}_{\text{ff}}) + 2 \times \text{d}_{\text{model}}
     \end{align*}
     $$

6. **Total Parameters for All Layers**:
   - If there are $N$ layers in both the encoder and decoder, then the total parameters are:
     $$
     \begin{align*}
     \text{Total Parameters} &= N \times (\text{Total Parameters per layer}) + 2 \times (\text{vocab\_size} \times d_{\text{model}})
     \end{align*}
     $$

<a id="462-example-calculation"></a>

### 4.6.2 Example Calculation
Assuming a Transformer with:
- Vocabulary size ($\text{vocab\_size}$) = 30,000
- Model dimension ($\text{d}_{\text{model}}$) = 512
- Feed-forward dimension ($\text{d}_{\text{ff}}$) = 2048
- Number of heads ($h$) = 8
- Number of layers ($N$) = 6 (for both encoder and decoder)

1. **Embedding Layer**:
   $$
   30,000 \times 512 = 15,360,000
   $$

2. **Multi-Head Attention**:
   $$
   3 \times (512^2) = 786,432
   $$

3. **Feed-Forward Network**:
   $$
   2 \times (512 \times 2048) = 2,097,152
   $$

4. **Layer Normalization**:
   $$
   2 \times 512 = 1,024
   $$

5. **Total Parameters per Layer**:
   $$
   786,432 + 2,097,152 + 1,024 = 2,884,608
   $$

6. **Total for All Layers** (encoder + decoder):
   $$
   (6 + 6) \times 2,884,608 + (15,360,000) = 34,615,296 + 15,360,000 = 49,975,296
   $$

<a id="463-conclusion"></a>

### 4.6.3 Conclusion
The total number of parameters in a Transformer model can vary significantly based on its architecture specifics such as dimensions and number of layers. This example illustrates how to calculate these parameters systematically based on each component's contributions to the overall architecture.

---

<a id="5-pre-trained-models-bert-gpt-deepseek"></a>

# 5. Pre-trained Models: BERT, GPT, DeepSeek

<a id="bert-overview"></a>

## 5.1 BERT Overview

<a id="511-model-name"></a>

### 5.1.1 Model Name
**BERT (Bidirectional Encoder Representations from Transformers)**

<a id="512-year-introduced"></a>

### 5.1.2 Year Introduced
- BERT was released on **October 11, 2018**.

<a id="513-improvements-over-previous-models"></a>

### 5.1.3 Improvements Over Previous Models
- **Bidirectionality**: Unlike previous models that processed text in a unidirectional manner (left-to-right or right-to-left), BERT processes text bidirectionally, allowing it to consider the context from both directions simultaneously.
- **Contextual Understanding**: BERT improves contextual understanding by using the entire sentence as input, which helps in understanding the nuances of language better than traditional models.

<a id="514-architecture-details"></a>

### 5.1.4 Architecture Details
1. **Encoder-Only Architecture**:
   - BERT is based solely on the encoder part of the Transformer architecture, which allows it to handle various natural language processing tasks effectively.
   - It consists of multiple layers of transformers (typically 12 for BERT Base and 24 for BERT Large).

2. **Input Representation**:
   - BERT uses WordPiece embeddings and adds positional encodings.
   - It includes special tokens like `[CLS]` for classification tasks and `[SEP]` to separate different sentences.

3. **Self-Attention Mechanism**:
   - The self-attention mechanism allows BERT to weigh the importance of each token relative to others in the sentence, enhancing its ability to understand context.

4. **Pre-training Tasks**:
   - **Masked Language Model (MLM)**: Randomly masks some tokens in the input and trains the model to predict them based on their context.
   - **Next Sentence Prediction (NSP)**: Trains the model to understand relationships between sentences by predicting if one sentence follows another.

<a id="515-parameters-count"></a>

### 5.1.5 Parameters Count
- **BERT Base**: 
  - Contains **110 million parameters**.
- **BERT Large**: 
  - Contains **345 million parameters**.

![image.png](images/nlp-notes/cell39_image.png)

#### Parameter Calculation Path
1. **Embedding Layer**:
   - Vocabulary size ($V$) multiplied by embedding dimension ($d_{\text{model}}$):
     $$
     \text{Parameters}_{\text{embedding}} = V \times d_{\text{model}}
     $$

2. **Transformer Layers**:
   - Each transformer layer consists of:
     - Multi-Head Attention parameters:
       $$
       \text{Parameters}_{\text{attention}} = 4 \times d_{\text{model}}^2 \times h
       $$
     - Feed-Forward Network parameters:
       $$
       \text{Parameters}_{\text{feed-forward}} = 2 \times (d_{\text{model}} \times d_{\text{ff}})
       $$
     - Layer Normalization parameters:
       $$
       \text{Parameters}_{\text{layer norm}} = 2 \times d_{\text{model}}
       $$

3. **Total Parameters for One Layer**:
   Combining all components gives us:
   $$
   \text{Total Parameters per layer} = 4 \times d_{\text{model}}^2 + 2 \times (d_{\text{model}} \times d_{\text{ff}}) + 2 \times d_{\text{model}}
   $$

4. **Total Parameters for All Layers**:
   If there are $N$ layers in the model, then the total parameters are:
   $$
   \text{Total Parameters} = N \times (\text{Total Parameters per layer}) + V \times d_{\text{model}}
   $$

<a id="516-advantages"></a>

### 5.1.6 Advantages
- **Versatility**: BERT can be fine-tuned for a variety of NLP tasks such as sentiment analysis, question answering, and named entity recognition.
- **State-of-the-Art Performance**: Achieved state-of-the-art results on several NLP benchmarks upon its release.

<a id="517-good-for-tasks"></a>

### 5.1.7 Good for Tasks
- **Question Answering**: Understanding and generating answers based on context.
- **Sentiment Analysis**: Classifying text based on sentiment.
- **Named Entity Recognition (NER)**: Identifying entities within text.
- **Text Classification**: Classifying documents into predefined categories.

<a id="518-summary"></a>

### 5.1.8 Summary
BERT represents a significant advancement in natural language processing by leveraging bidirectional context and a robust transformer architecture. Its ability to understand language nuances has made it a foundational model for many subsequent NLP tasks and developments.

---

<a id="gpt-overview"></a>

## 5.2 GPT Overview

<a id="521-model-name"></a>

### 5.2.1 Model Name
**GPT (Generative Pre-trained Transformer)**

<a id="522-year-introduced"></a>

### 5.2.2 Year Introduced
- GPT was released in **June 2018**.

<a id="523-improvements-over-previous-models"></a>

### 5.2.3 Improvements Over Previous Models
- **Unidirectional Training**: GPT processes text in a unidirectional manner (left-to-right), focusing on predicting the next token in a sequence, which enhances its ability to generate coherent text.
- **Transfer Learning**: GPT introduced the concept of transfer learning in NLP, allowing the model to be pre-trained on a large corpus and then fine-tuned for specific tasks.

<a id="524-architecture-details"></a>

### 5.2.4 Architecture Details
1. **Decoder-Only Architecture**:
   - GPT is based solely on the decoder part of the Transformer architecture, which is designed for generative tasks.
   - It consists of multiple layers of transformers (12 for GPT, 24 for GPT-2, and up to 96 for GPT-3).

2. **Input Representation**:
   - GPT uses Byte Pair Encoding (BPE) for tokenization, creating subword units to handle a wide range of vocabulary.
   - Positional encodings are added to the token embeddings to retain information about the order of tokens.

3. **Self-Attention Mechanism**:
   - The self-attention mechanism allows GPT to consider all previous tokens in the sequence when generating the next token, ensuring coherent text generation.

4. **Pre-training and Fine-tuning**:
   - **Pre-training**: The model is trained on a diverse dataset using unsupervised learning to predict the next token in a sequence.
   - **Fine-tuning**: The pre-trained model can be fine-tuned on specific tasks, leveraging its generative capabilities for various applications.

<a id="525-parameters-count"></a>

### 5.2.5 Parameters Count
- **GPT**: 
  - Contains **117 million parameters**.
- **GPT-2**: 
  - Contains **1.5 billion parameters**.
- **GPT-3**: 
  - Contains **175 billion parameters**.


#### Parameter Calculation Path
1. **Embedding Layer**:
   - Vocabulary size ($V$) multiplied by embedding dimension ($d_{\text{model}}$):
     $$
     \text{Parameters}_{\text{embedding}} = V \times d_{\text{model}}
     $$

2. **Transformer Layers**:
   - Each transformer layer consists of:
     - Multi-Head Attention parameters:
       $$
       \text{Parameters}_{\text{attention}} = 4 \times d_{\text{model}}^2 \times h
       $$
     - Feed-Forward Network parameters:
       $$
       \text{Parameters}_{\text{feed-forward}} = 2 \times (d_{\text{model}} \times d_{\text{ff}})
       $$
     - Layer Normalization parameters:
       $$
       \text{Parameters}_{\text{layer norm}} = 2 \times d_{\text{model}}
       $$

3. **Total Parameters for One Layer**:
   Combining all components gives us:
   $$
   \text{Total Parameters per layer} = 4 \times d_{\text{model}}^2 + 2 \times (d_{\text{model}} \times d_{\text{ff}}) + 2 \times d_{\text{model}}
   $$

4. **Total Parameters for All Layers**:
   If there are $N$ layers in the model, then the total parameters are:
   $$
   \text{Total Parameters} = N \times (\text{Total Parameters per layer}) + V \times d_{\text{model}}
   $$

<a id="526-advantages"></a>

### 5.2.6 Advantages
- **Text Generation**: GPT excels at generating human-like text, making it suitable for creative writing and content generation.
- **Flexibility**: Can be adapted for various tasks, including summarization, translation, and dialogue systems.

<a id="527-good-for-tasks"></a>

### 5.2.7 Good for Tasks
- **Text Generation**: Producing coherent and contextually relevant text.
- **Conversational Agents**: Powering chatbots and virtual assistants.
- **Summarization**: Condensing longer texts into shorter summaries.
- **Creative Writing**: Assisting in writing stories, poems, and other creative content.

<a id="528-summary"></a>

### 5.2.8 Summary
GPT represents a significant advancement in natural language generation, utilizing a unidirectional architecture to generate coherent and contextually appropriate text. Its ability to learn from large datasets and adapt to various tasks has made it a foundational model in the field of natural language processing and generation.

---

<a id="gpt-model-evolution-overview"></a>

## 5.3 GPT Model Evolution Overview

<a id="531-gpt-1"></a>

### 5.3.1 GPT-1
- **Year Introduced**: 2018
- **Parameters**: **117 million**
- **Architecture**: 
  - Based on the Transformer architecture with **12 decoder layers**.
  - Each layer has **12 attention heads**.
  - Embedding dimension of **768**.
  - Context window size of **512 tokens**.
- **Key Contributions**:
  - Introduced the concept of pre-training on a large corpus followed by fine-tuning for specific tasks.
  - Demonstrated zero-shot performance on various NLP tasks, showcasing the effectiveness of generative language modeling.

<a id="532-gpt-2"></a>

### 5.3.2 GPT-2
- **Year Introduced**: 2019
- **Parameters**: **1.5 billion**
- **Architecture**:
  - Expanded to **48 decoder layers**.
  - Increased embedding dimension to **1600**.
  - Context window size of **1024 tokens**.
- **Key Contributions**:
  - Showcased remarkable text generation capabilities, producing coherent and contextually relevant text.
  - Raised ethical concerns regarding potential misuse, leading to a phased release of the model.

<a id="533-gpt-3"></a>

### 5.3.3 GPT-3
- **Year Introduced**: 2020
- **Parameters**: **175 billion**
- **Architecture**:
  - Consists of **96 decoder layers**.
  - Embedding dimension increased to **12,288**.
  - Context window size of **2048 tokens**.
- **Key Contributions**:
  - Introduced few-shot learning, allowing the model to perform tasks with minimal examples.
  - Demonstrated versatility across various applications, including translation, question answering, and creative writing.

<a id="534-comparison-table"></a>

### 5.3.4 Comparison Table

| Feature                   | GPT-1               | GPT-2               | GPT-3               |
|---------------------------|---------------------|---------------------|---------------------|
| Parameters                 | 117 million         | 1.5 billion         | 175 billion         |
| Decoder Layers             | 12                  | 48                  | 96                  |
| Context Token Size         | 512                 | 1024                | 2048                |
| Hidden Layer Dimension      | 768                 | 1600                | 12,288              |
| Training Dataset           | BookCorpus (3-5 GB) | Diverse internet text| Even larger diverse dataset |

<a id="535-summary"></a>

### 5.3.5 Summary
The evolution from GPT-1 to GPT-3 illustrates significant advancements in natural language processing capabilities. Each iteration has increased in size and complexity, allowing for improved performance across a wide range of tasks while raising important ethical considerations regarding their use.

---

Sure! Here's an overview of **DeepSeek R1**:

---

<a id="deepseek-r1-overview"></a>

## 5.4 **DeepSeek R1 Overview**

<a id="541-model-name"></a>

### 5.4.1 **Model Name**
**DeepSeek R1**

<a id="542-year-introduced"></a>

### 5.4.2 **Year Introduced**
- DeepSeek R1 was released in **2024**.

<a id="543-improvements-over-previous-models"></a>

### 5.4.3 **Improvements Over Previous Models**
- **Deep Learning and Search Optimization**: DeepSeek R1 is designed to enhance search functionality by leveraging deep learning for better understanding of queries and results.
- **Contextual Relevance**: Unlike traditional search algorithms that primarily rely on keyword matching, DeepSeek R1 incorporates deep neural networks to improve the relevance of search results based on contextual meaning, user behavior, and intent.
- **Dynamic Learning**: DeepSeek R1 continuously improves its results by adapting to user interaction patterns and contextual feedback, allowing the search engine to stay aligned with evolving user needs.

<a id="544-architecture-details"></a>

### 5.4.4 **Architecture Details**
1. **Hybrid Architecture (Transformer + RNN)**:
   - DeepSeek R1 combines the power of transformers and recurrent neural networks (RNNs) to efficiently process both the context of queries and sequential relationships between data points in a search.
   - It consists of multiple transformer layers (typically 12 for the base model and 24 for the large model) for capturing contextual information and RNN layers for sequential data handling.

2. **Input Representation**:
   - DeepSeek R1 uses both word and entity embeddings, as well as sequence-based models to represent the input.
   - Special tokens like `[QUERY]` and `[RESULT]` are used to distinguish between user queries and search results during training.

3. **Self-Attention Mechanism**:
   - The self-attention mechanism enables DeepSeek R1 to weigh the importance of each term in a query relative to the rest, improving the understanding of ambiguous or complex search terms.

4. **Pre-training Tasks**:
   - **Masked Search Model (MSM)**: Some search terms are masked, and the model is trained to predict the most relevant terms or entities from the surrounding context.
   - **Contextual Query Matching (CQM)**: Trains the model to predict how closely a query matches the context of a given document or web page.

<a id="545-parameters-count"></a>

### 5.4.5 **Parameters Count**
- **DeepSeek Base**: 
  - Contains **120 million parameters**.
- **DeepSeek Large**: 
  - Contains **360 million parameters**.


<a id="546-parameter-calculation-path"></a>

### 5.4.6 **Parameter Calculation Path**
1. **Embedding Layer**:
   - Vocabulary size ($V$) multiplied by embedding dimension ($d_{\text{model}}$):
     $$
     \text{Parameters}_{\text{embedding}} = V \times d_{\text{model}}
     $$

2. **Transformer and RNN Layers**:
   - Each transformer layer consists of:
     - Multi-Head Attention parameters:
       $$
       \text{Parameters}_{\text{attention}} = 4 \times d_{\text{model}}^2 \times h
       $$
     - Feed-Forward Network parameters:
       $$
       \text{Parameters}_{\text{feed-forward}} = 2 \times (d_{\text{model}} \times d_{\text{ff}})
       $$
     - Layer Normalization parameters:
       $$
       \text{Parameters}_{\text{layer norm}} = 2 \times d_{\text{model}}
       $$

3. **Total Parameters for One Layer**:
   Combining all components gives us:
   $$
   \text{Total Parameters per layer} = 4 \times d_{\text{model}}^2 + 2 \times (d_{\text{model}} \times d_{\text{ff}}) + 2 \times d_{\text{model}}
   $$

4. **Total Parameters for All Layers**:
   If there are $N$ layers in the model, the total parameters become:
   $$
   \text{Total Parameters} = N \times (\text{Total Parameters per layer}) + V \times d_{\text{model}}
   $$

<a id="547-advantages"></a>

### 5.4.7 **Advantages**
- **Improved Search Relevance**: By leveraging deep learning, DeepSeek R1 understands the nuances of search queries, offering more relevant and personalized results.
- **Scalable Architecture**: DeepSeek R1 is scalable, capable of handling massive datasets and adapting to new domains without requiring complete retraining.
- **Dynamic Feedback Loop**: Its ability to continuously improve based on user interactions makes it a more intuitive search engine.

<a id="548-good-for-tasks"></a>

### 5.4.8 **Good for Tasks**
- **Search Engines**: DeepSeek R1 improves search results by understanding user intent, context, and content relevance.
- **Recommendation Systems**: Can be used in e-commerce and media platforms for personalized recommendations based on user behavior.
- **Document Retrieval**: Helps in efficiently retrieving documents based on complex queries and context.
- **Natural Language Processing Tasks**: It is suitable for tasks like text summarization, question answering, and information extraction from large datasets.

<a id="549-summary"></a>

### 5.4.9 **Summary**
DeepSeek R1 represents a significant advancement in search technology, combining deep learning with search algorithms to provide superior relevance and personalization. By integrating transformers and RNNs, it is capable of understanding complex queries, adapting to user preferences, and continuously improving its results over time.

---

<a id="now"></a>

## 5.5 now

<a id="551-equation-representation"></a>

### 5.5.1 Equation Representation
$$
\text{RAG} = \text{Neo4j}(\text{Knowledge Graphs} + \text{Ontology})
$$

<a id="552-explanation"></a>

### 5.5.2 Explanation
- **RAG (Retrieval-Augmented Generation)**: Represents the overall framework that enhances generative models by integrating structured knowledge.
- **Neo4j**: Refers to a graph database management system that can efficiently store and query knowledge graphs and ontologies.
- **Knowledge Graphs**: Structured representations of knowledge where entities are nodes and their relationships are edges.
- **Ontology**: A formal representation of concepts within a domain, including the relationships between those concepts.

<a id="553-summary"></a>

### 5.5.3 Summary
This equation captures the essence of RAG as a synthesis of knowledge graphs and ontologies, facilitated by a robust graph database like Neo4j. This combination allows RAG to retrieve structured, relevant information that enhances the generative capabilities of NLP models.

---

<a id="6-llm-training"></a>

# 6. LLM Training: Pretraining, Fine-tuning and Distillation

<a id="llm-pretraining"></a>

## 6.1 Pretraining:
**Definition:** Training a model on a large amount of text data to learn general language patterns (like grammar and word relationships) without focusing on a specific task.

**Usage in NLP:** 
- Helps the model understand language structure (syntax, semantics).
- Example: A model like BERT is pretrained on vast text sources like books and articles.
---

<a id="llm-post-training-fine-tuning"></a>

## 6.2 Post-training (Fine-tuning):
**Definition:** After pretraining, the model is further trained on a smaller, task-specific dataset to adapt it to a specific NLP task (like sentiment analysis or translation).

**Usage in NLP:** 
- Tailors the pretrained model to perform well on a particular task.
- Example: Fine-tuning BERT for sentiment analysis by training it on a dataset with labeled positive/negative reviews.


| **Aspect**                | **Base Model**                                               | **Instruction-Tuned Model**                                        |
|---------------------------|--------------------------------------------------------------|--------------------------------------------------------------------|
| **Definition**             | A language model pre-trained on a broad range of general data without specific task optimization. | A language model fine-tuned with specific instructions to improve its performance on certain tasks. |
| **Training Method**        | Trained using unsupervised learning on diverse, general text data. | Further trained with labeled datasets containing task-specific instructions and responses. |
| **Output Type**            | Can be random, general, or diverse but lacks focus.         | More structured, coherent, and aligned with human expectations for specific tasks. |
| **Performance**            | Can generate text for a wide range of tasks but may be imprecise or inconsistent. | Provides more reliable, precise, and controlled outputs, particularly in tasks like Q&A and chat. |
| **Use Cases**              | Text generation, summarization, translation, general queries. | Chatbots, question answering, structured outputs like code generation, summarization, and customer support. |
| **Flexibility**            | Highly flexible but may struggle with task-specific precision. | Less flexible but excels at task-specific applications. |
| **Real-Life Example**      | OpenAI GPT-2 (without specific instruction tuning).         | OpenAI GPT-3.5 or GPT-4 (fine-tuned for conversational tasks or specific use cases). |


Base model to post-trained on chatting is good model...they are post trained on data of chat like
https://atlas.nomic.ai/data/stingning/ultrachat

<a id="llm-lora"></a>

### 6.2.1 LoRA (Low-Rank Adaptation)

LoRA (Low-Rank Adaptation) is a technique for efficiently fine-tuning large language models (LLMs) for specific tasks by adding low-rank matrices to the frozen, pre-trained model, thereby adapting it without retraining all parameters[1]. This approach significantly reduces the number of trainable parameters, leading to reduced memory footprint, faster training, and the feasibility of using less powerful hardware[2][3]. LoRA decomposes weight update matrices into smaller matrices, reducing computational overhead and allowing a base model to be shared across multiple tasks with small LoRA modules[3][4]. The technique's linear design introduces no inference latency and can be applied across various types of neural networks, though it is predominantly showcased within NLP[2][3]. LoRA is versatile and supported for use in various applications and can be combined with other training techniques[6]. It offers a balance between adaptation and computational efficiency, making it a practical approach for adapting large pre-trained models[3][4][5].

---

<a id="knowledge-distillation"></a>

## 6.3 Knowledge Distillation

<a id="kd-definition"></a>

### 6.3.1 Definition
Knowledge Distillation (KD) is a model compression technique where a smaller **student** model learns to replicate the behavior of a larger **teacher** model. The goal is to reduce computational cost while maintaining high performance.

<a id="kd-process-overview"></a>

### 6.3.2 Process Overview
1. **Train the Teacher Model**: A large, well-performing neural network is trained on the dataset.  
2. **Generate Soft Labels**: The teacher produces probability distributions instead of hard labels.  
3. **Train the Student Model**: The student learns using both:  
   - True labels (cross-entropy loss).  
   - Soft labels (KL-divergence loss).  

<a id="kd-loss-function"></a>

### 6.3.3 Loss Function
$$
L = (1-\alpha) H(y, S) + \alpha D_{KL}(T, S)
$$
where:  
- `H(y, S)`: Cross-entropy loss with true labels.  
- `D_{KL}(T, S)`: KL divergence loss between teacher (`T`) and student (`S`).  
- `α`: Balance factor between hard and soft label learning.  

<a id="kd-advantages"></a>

### 6.3.4 Advantages
| Feature        | Benefit                                    |
|---------------|-------------------------------------------|
| **Compression** | Reduces model size significantly       |
| **Efficiency** | Faster inference on edge devices       |
| **Performance** | Retains most of the teacher's accuracy |

<a id="kd-use-cases"></a>

### 6.3.5 Use Cases
1. **Natural Language Processing (NLP)**
   - BERT → TinyBERT  
   - GPT-3 → DistilGPT  

2. **Computer Vision**
   - ResNet-152 → MobileNet  
   - EfficientNet → EfficientNet-Lite  

3. **Speech Recognition**
   - Large ASR models → Small ASR models  

<a id="kd-summary"></a>

### 6.3.6 Summary
- Knowledge Distillation allows a smaller model to learn from a larger one.  
- It helps in model compression without significant accuracy loss.  
- Commonly used in NLP, computer vision, and speech recognition.  

---

<a id="llm-tokens-not-characters"></a>

## 6.4 Tokens, Not Characters: Why LLMs Should Use Tools

never trust model but ask it to use tool like coding or web search because model can't see character of strings but they can see only tokens... thats y strabarry has two r's in previous it is sayin..now it is trained with way of answering by openai employees......

<img src="../../assets/llm_nevertrust.png" alt="Sample Image" width="400"/>

why the fuck??? can we change architecture

LLM visualisation: https://bbycroft.net/llm

---

<a id="llm-related-model-notes"></a>

## 6.5 Related Model Notes

DeepSeek-V3 Technical Report - reasoning model
(DeepSeek-V3 is the base mixture-of-experts chat model; DeepSeek-R1, covered in 5.4, is the reasoning model built on top of it.)
