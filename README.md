## POTUS Chatbot - Conversational Q\&A over State of the Union Addresses

## Project Purpose:

To build a retrieval-based conversational system that lets users ask natural-language questions about U.S. presidential State of the Union(SOTU) addresses.

## Dataset:

1. The dataset contains SOTU addresses from 1790 - 2015.

## Goal:

1. Turning a large historical text corpus into an interactive, queryable resource.
2. Get accurate, context-grounded answers.

## Stages:

### Preprocessing:

1. **Process documents**
* split document into individual words, remove punctuation, remove not alphabetic token, remove short tokens(<4), and lowercase all words.
2. **Label Encoding**
* LabelEncoder(), and OneHotEncoder().
3. **NLTK**
* Tokenization, stopword removal.

### Vectorization(two parallel approaches):

1. **Count Vectorizer / TF -IDF Vectorizer:**  sparse, frequency-based representations for exact keyword matching (e.g., "who mentioned healthcare in 1994")
2. **Sentence Transformers :** dense semantic embeddings for meaning-based matching (e.g., "what did presidents say about economic recovery")
3. Wrap retrieval logic in a simple chat interface (notebook widget)

### Next Steps - Retrieval and Ranking :

1. **Cosine similarity:** Cosine similarity computed against both representations.
2. **Hybrid re-ranking:** Hybrid re-ranking that blends sparse and dense scores for better precision than either method alone.
3. **Retrieval quality:** Evaluate retrieval quality (qualitative spot-checks + top-k accuracy on a small labeled Q\&A test set).
4. **Hybrid scoring system:** Combine both into a hybrid scoring system i.e. TF-IDF/Count Vectorizer retrieval as a baseline and Sentence Transformer embedding retrieval as a second baseline.

