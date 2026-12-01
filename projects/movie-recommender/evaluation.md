# How to check a change

Before looking at the scores, write down which stories you would recommend. The following judgments are examples for the [seed catalog](movies.json).

| Viewer request | Relevant IDs | What the wording tests |
| --- | --- | --- |
| Astronaut stuck far from home | m01, m02 | Space rescue |
| Something sweet about people finding love over food | m03, m04 | Mood and premise |
| A missing traveler and a trail of clues | m05, m06 | Paraphrase without the word train |

Run the same three requests against the same catalog for both rankers. For each request record the top two IDs and count how many belong to its relevant pair. Sum the three counts and divide by six for mean precision at two. Also keep the individual misses. These six movies are a smoke test. Add fresh requests before drawing broader conclusions.

| Ranker and model revision | Space top two | Food top two | Mystery top two | Mean precision at two |
| --- | --- | --- | --- | --- |
| Tag overlap | pending | pending | pending | pending |
| Embeddings | pending | pending | pending | pending |

Check ties with identical vectors and reversed catalog order. The smaller ID should still come first. Try blank input, k=0, k=10 and an empty catalog against the [interface contract](design.md). Edit one overview after indexing and verify that the stale index is detected.
