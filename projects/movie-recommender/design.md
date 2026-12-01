# System sketch

For six movies, keep a JSON catalog and scan every vector. This makes every score inspectable and gives us an exact ranking to compare against if the catalog grows.

```mermaid
flowchart TD
    C["Movie catalog"] --> I["Build index"]
    I --> E["Shared embedding model"]
    E -->|movie vectors| S["Local index by movie ID"]
    Q["Viewer query"] --> E
    E -->|query vector| R["Cosine ranking"]
    S --> R
    R --> T["Top titles"]
    C -->|title lookup| T
```

**When the catalog changes.** Validate unique IDs and nonempty titles and overviews. For each movie, encode its title, overview and tags in that order. Save the ID and vector together. Record the model revision, vector dimension and catalog hash once per index. Build the full replacement before swapping it in.

**When a viewer searches.** Trim the query, encode it with the same model revision, and compute cosine similarity against each movie vector. Sort by descending score, break ties by ascending ID and take up to three. Join IDs back to catalog titles. The query path reuses the index.

**Local interface.** `recommend(query, k=3)` returns a list of records with `id`, `title` and numeric `score`. Similarity is a ranking signal. Blank input or a nonpositive k gets a validation error. If k exceeds catalog size, return all available movies. An empty catalog yields an empty list. Reject an index with an incompatible model revision, catalog hash or vector dimension and ask for a rebuild.

**Small calculation.** For query vector [1, 0], movie A [3, 4] scores 3/5 = 0.6 and movie B [0, 2] scores 0. Divide the dot product by the product of the two vector lengths. Reject zero-length vectors before division. These numbers are a hand-check for the ranking code.
