# Build one piece at a time

Use any language you want to practice. A Python script and the standard JSON library are enough for the first two steps. Each box describes a future implementation commit.

- [ ] **Load the catalog.** Read [movies.json](movies.json), validate the IDs and required text fields, and print all six titles. Temporarily duplicate an ID to check the error. Restore the seed data afterward.
- [ ] **Build a baseline.** Lowercase and tokenize the query. Score each movie by the count of distinct query words that match its tags. Break ties by ID. Try “food romance”, inspect the first two titles, then record the three baseline queries in [evaluation.md](evaluation.md).
- [ ] **Index the movies.** Pick a sentence embedding model, record its identifier and revision and encode the six movie texts as specified in [design.md](design.md). Inspect the dimension and check that every ID has one nonzero vector.
- [ ] **Rank a query.** Start with the hand calculation in the design. Then encode a real query, sort by cosine similarity and print the top titles. Repeat a query and verify that no movie is encoded again.
- [ ] **Evaluate.** Fill in the second row of the evaluation table. Read the overviews for one surprising result and record a hypothesis. Change one input field and rerun before deciding whether to keep it.

## Pick the next feature

| Feature | Smallest change | Done when |
| --- | --- | --- |
| More like this | Use a selected movie vector as the query and exclude its ID | Choosing Last Orbit never returns Last Orbit itself |
| Genre filter | Restrict candidate IDs to movies with the requested tag before ranking | A food filter only returns movies tagged food |
| Personal picks | Average vectors of liked movies, exclude seen IDs and rank the rest | Two space likes change the ranking on an expanded catalog, and a new viewer can still search by text |

Before adding a web API, save one example request and its expected response from your working local version. That example can become the first API test.
