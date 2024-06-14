## Causal Language Model (CLM) 
CLM is an auto-regressive model trained to predict next token given sequence of previous tokens. 
Ex - GPT-2, GPT-3 
* Mainly used in text summarization/generation
* Unidirectional -> Consider only previous context not future context while predicting.
### Implementation 
* Training Phase -> input tokens are fed into model -> model predicts probability distribution of the next token
    * Loss is calculated on predicted token and actual token which are input tokens shifted by one position
* Architecture -> Transformer based decoder only model

## Masked Language Modeling (MLM)
Here, some tokens in input sequence is masked. Model learns to predict masked token based in previous and next tokens. 
Ex- BERT
* Bidirectional -> provides bidirectional context - considers both previous and future context while predicting. 
* Suitable for NER, sentiment analysis and text classification. 
### Implementation 
* Training Phase -> Certain percentage of tokens are randomly masked. Model is trained to predict original masked tokens 
    * Loss is calculated on predicted token and actual token which were masked.
* Architecture > Transformer based Encoder only model. They are bi-directional -> attend to all tokens in the input sequence forward/backward.

## Sequence-to-Sequence (seq2seq) Modeling
Consist of encoder decoder model. can be transformer based for simple LSTM based. 
Ex - BART (Transformer architecture), LSTM (original seq2seq model).
This approach is commonly used in tasks like machine translation, summarization, and question-answering



