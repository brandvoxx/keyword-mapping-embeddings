# Keyword Mapping with Embeddings

A Streamlit app that checks whether each keyword is mapped to the right page. It embeds your keywords, compares them with page embeddings from Screaming Frog, and flags keywords where another page on the site is a better semantic match than the current landing page.

## Inputs

- **Embeddings file**: Screaming Frog > Bulk Export > AI tab
- **Keyword file**: CSV or Excel with a keyword column and a landing URL column. The defaults are `Keyword` and `Landing URL`, and you can change both in the sidebar.
- **API key**: Gemini or OpenAI, matching the provider used in the crawl. The key is used only to embed your keywords and is not stored.

The app uses `gemini-embedding-001` or `text-embedding-3-small`.

## Settings

- **Strong match threshold**: 0.75 by default
- **Weak match threshold**: 0.55 by default
- **API batch size**: 20 by default. Lower it if you hit rate limits.

Long runs save a checkpoint, so you can resume where the last run stopped.

## Output

Three views: All Keywords, Weak (fix first) and Mismatches. The download, `keyword_relevance_scores.csv`, includes the current page relevance, the best match score, a relevance tier (Strong, Moderate or Weak) and a mismatch flag.

## Run it

```bash
pip install -r requirements.txt
streamlit run uc-3-km.py
```

## Related apps

- [Internal Linking with Embeddings](https://github.com/brandvoxx/internal-linking-embeddings)
- [Keyword Mapping with Embeddings](https://github.com/brandvoxx/keyword-mapping-embeddings)
- [Content Clustering with Embeddings](https://github.com/brandvoxx/content-clustering-embeddings)
- [Hreflang Mapping with Embeddings](https://github.com/brandvoxx/hreflang-mapping-embeddings)
- [SF Semantic Analyzer](https://github.com/brandvoxx/sf-semantic-analyzer)

## License

MIT. See [LICENSE](LICENSE).
