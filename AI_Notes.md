# AI Notes

## Transformers

Generative PRE-TRAINED transformer. 2017

GPT enables text understanding.

Supervised learning - labeled data

Unsupervised - zero shot classification 
- find hidden patterns, structure
- find natural grouping
- Clustering similar data
- Association of related data
- Dimension Reduction.

Breakthrough 2017:
Generative Pre Train, on huge corpus, combined with discriminative fine tuning, with task transformer - achieved on each task.

> No changes to model! Only transformers.

Avoiding "discriminative trained models" in favor of generative PRE-TRAINED models with an external TASK transformer!

And solves unsupervised learning for data without labels and annotations.

### Two stage training 

1. Learn vocabulary parameters, size

2. Adapt params to training examples

MODEL Architecture 

Transformer.

- syntactic parsing

- stochastic gradient descent 
- fits line to data to determine training embed. 
- Not all the data, just a subset to fit line.

- multi layer decoder
- multi head self attention on input
- feedforward to output
- token embed matrix
- position embed matrix

Softmax - activation fn sigmoid 
Normalized between 0 and 1
Returns probability.

How close lines intersect in embeddings.

Two matrices 
Token embed matrix - position of embedd
Position matrix, position in query
- combined gives meaning of text

CoLA determines grammatical or not.


Reinforcement learning rewards and penalties - trial and error

From rule based systems, to probability in statistical models, matrix embedded space. Deep learning models. Tokenizer models.

Cosine similarly math. Embedding vector trigger function math. Probability math 
Softmax. Lora onnx BPE back propagation attention. Encoder decoder. 

Multi head attention , self attention.
Sine and cosine linear functions.
Positional transform
Sine for even index
Cosine for odd index
Normalization 01

NLP - human language understand 
Convert to numbers for
Computer understand 

Tokens, words, subwords, characters 
Generate math embeddings from tokens.

Vocabulary 50,000 words 

UNK - any token outside VOCABULARY 

Subword, byte pair encoding for UNK.
Character is large number tokens.

Embeddings for neural Network.

ML models only understand numbers not text.

Convert text to numbers = understanding.

Attention is - super embeddings.

Convert words, but also position, order relation of words for meaning.

Sequence to sequence and attention mech

Tokens become dense vectors.

OVERRIDE CHARACTER ENCODING.

Similar words have similar vectors.

Custom TOKENIZER types

BPE TOKENIZER 

WordPiece TOKENIZER 

SentencePiece TOKENIZER 

aSYMBOLZa TOKENIZER 

NLTK library NLP toolkit 

Many different ML architecture, bert robert CNN RNN.

Different encoding, decoding TOKENIZERS.

Metaspace TOKENIZER replaces space with underscore.

BPE TOKENIZER uses frequency of toks to determine words in TRAINING embeddings then either knows the WORDS or does not.

Need to train transformer.

PRE-TRAINED auto TOKENIZER bert gpt

BPE solves rich vocabulary problem by making patterns of the TOKENS. 

To ascribed meaning with numbers, that represent dense vectors in embed space.

Most frequent token pair up to number of tokens allowed.

WordPiece uses probability distribution not frequency.

# NLP

LLMs, with GPT and Llama, shifted task specific models to general purpose models.

Careful text representation to learn.
AMBIGUITY cliche sarcasm culture humor

Solution - hybrid language 
Optimize the input

Part-of-Speech TAGGING.

NAMED ENTITY RECOGNITION 

Billions of parameters, enables general purpose. 

Can learn from PROMPT.
In context learning.

### EMERGENT ABILITIES 

Context windows.

Paradigm Shift in NLP, to single large model - not small specialized models.

Because fine tuned.

Preprocessing - computer readable 
Postprocessing - human readable

Fill mask , bert - guess the word.

Grouped_Entities - find things.
PER, ORG, LOC...

Pipeline() is wrapper for multi use 
It connect model with pre post processing.

Model is cached.

Zero shot - classify with zero prior training - probability of labels of guessed CONTEXT.

NER named entity recognition 

## architecture 

Gpt auto regressive
Bert auto encode
T5 seq to seq

Self supervised - no human to label data

Statistical understanding of training lang 

Transfer learning OR fine tuning same

Types of LLM
1. Encoder only BERT
2. Decoder only GPT llama
3. Encoder decoder t5 bart

MLP multilayer perception is each layer with hidden layers in feed Forward architecture to solve non linear problems.

BERT encoder understands text
GPt decoder generates TEXT 
T5 combines both seq to seq tasks

Bert for text token classification 

Transformer designed for TRANSLATION.

### attn

ATTENTION allows for relevant txt to be calculated for each word in txt.
While decoding.
Recurrence no longer necessary RNN.
Attn put in transformer, not RNN.
Sequences processed in parallel 

SOLVED: long range dependency. 
Words not weighted equally.
Each word interacts with every other word.
Capture context and meaning.

Morphological reasoning.

In hyper dimensional space 
50000 tokens

Meaning between tokens based on linear math across 12000 dimensions 

EMBEDDING LAYER - only locs in matrix
Position encoding - tells about attention. Passed to hidden layers to infer relationships and grammatical structure.

Geometry captures abstract regularities of language.

### subword

Middle solution between word and characters 

RULE: common words NOT SPLIT, rare and long words SPLIT for ROOTS.

Splitting MEANZ off IDEAZ, dog | dogs
Same IDEAZ diff MEANZ. ROOT and completion.

### prefix quandary:
Example: Token, TOKENIZER, Tokenization, Tokenizing, tokenized,
Tokenizers, Tokens, Tokenizations.

- Tokenz, Tokenizer, Tokenization

> What is that doing?

### suffix quandary 
Tokenization modernization immunization.

### linked simultaneously 

Each captures dimensionality.

WordPiece ##ization

Reduces vocabulary size.


### BPE

Original Text Compress Algo

### Tokenizer library can customize 

Normalize clean data pre-train

COMPONENTS can attach.

### normalized

Lowercasing

Keep track of mapping, of generated tokens back to input txt.

Replace Regexp

Bertnormalizer

Sequence - combine multiple pre tokenizer.

ByteLevel - use sequence. 

Remaps bytes to chars.

"Represent Anything with 256 tokens"

### models

WordLevel, BPE, WordPiece, Unigram.

Algorithm to tokenize.

BPE, start at chars, merge most frequent, creating tokens, from most frequent pairs in corpus. Uses subword tokens for new words. Smaller VOCABULARY less UNK.

### post process

Changes b4 LLM.

CLS - classifier, beginning. Unique. Conclusion.

SEP - separator, end of sequence or different segments.

### decoders

Know how to go from is to input.

### assistant 


Conversational AI system

Statistical map of LANGUAGE.

FINE-TUNING 
Arxiv corpus

Transfer learning

Encoder decoder

Encoder creates embeddings has self attention and bidirectional 
Is sequence to sequence 

Encoder is input
Decoder is output

Attention layer is CONTEXT for each word 

Mask, hides attention, pad, etc.

Model is architecture and checkpoint 

Statistical probability between words.

Token classification is ENTITY. NER.
As token classification head
Linear layer to predict label.

Text classification is bert encoder.

Questions - span class head to predict answer in context.

Summary - text infilling corruption.

Bidirectional is auto encoding.
Feature Tensor is number 
And contextualized representation 

768 vector holds meaning by self attention mechanism.

NLU natural language understand 

Encoder mlm mask lang model.

Predict hidden word. Bi direction of sequence forward and backwards.

Encoder : sentiment analysis.

Decoder: text generation.

Trainer: pytorch train loop.

Need model, data, collator pre process

Logits are predictions.


