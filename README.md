# Persian News Search Engine

A Python information retrieval project that ranks Persian news articles in response to a text query. The Jupyter notebook covers the full workflow from normalizing Persian text and building a positional inverted index to ranking matching articles and displaying their titles and URLs.

## How it works

1. **Preprocess text.** Normalize Persian character variants, punctuation, and spacing, then tokenize the text and use Parsivar for stemming. The notebook removes the 50 most frequent terms in the corpus as stop words and applies the same preprocessing to queries.
2. **Build a positional inverted index.** Store the document IDs and token positions for each indexed term, then calculate TF-IDF weights for document terms.
3. **Rank results.** Score matching documents using query term frequencies and document TF-IDF weights. The scoring function is labeled cosine similarity in the notebook and uses document token counts and the number of distinct query terms for normalization.
4. **Display the top matches.** Print each result's document ID, title, source URL, and score.

The notebook also builds champion lists of up to 150 documents per term ranked by TF-IDF divided by document token count. The scoring function supports these lists as an optional candidate set, while the default search uses full postings.

## Required files

Place these files in the same directory and start Jupyter from that directory.

| File | Purpose |
| --- | --- |
| [IR(1).ipynb](IR%281%29.ipynb) | Preprocessing, indexing, ranking, and example queries |
| `IR_data_news_12k.json` | UTF-8 news corpus with records keyed by article ID |
| `verbs.json` | Verb lookup used by the spacing normalizer |
| `words.json` | Word lookup used by the spacing normalizer |

Each corpus record must have `content`, `title`, and `url` fields. The notebook indexes article content and uses the titles and URLs to display matches. Running the notebook from scratch requires all three JSON files.

## Run locally

With Python 3 installed, run the following from the project directory.

```bash
python3 -m pip install notebook parsivar
python3 -m notebook
```

Open `IR(1).ipynb` and run the cells in order to build the index and see the included search examples. After the query functions are defined, try a search in a new cell.

```python
execute_search_engine("استقلال و پرسپولیس", 5)
```

This asks for up to five ranked articles. If a query has no terms after preprocessing, the notebook prints `Need more details`.
