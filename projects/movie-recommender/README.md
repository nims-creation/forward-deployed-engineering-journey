# Netflix-style movie recommendations

**Status: design draft.** A viewer remembers the kind of story they want, but has no title in mind. Given “astronaut stuck far from home”, the first version should return up to three movies from a local catalog, ordered by how closely their stories match.

Inspired by [Coder Army FDE lesson 8](https://www.youtube.com/watch?v=EQihXl-HVUA), which introduces movie recommendations with vector embeddings. The fictional catalog, interfaces and build exercises here are choices for this learning project.

## Start here

1. Open [movies.json](movies.json). Guess which two titles should match the astronaut request. Write down why.
2. Read [the system sketch](design.md). Trace what happens when a movie is added, then trace what happens when a viewer searches.
3. Work through [the build checklist](build.md) one box at a time. Use [the checks](evaluation.md) to decide whether each change helped.

The first interface is a local command line. The design has one catalog and one search process. A later version can recommend from a favorite title or a viewer’s likes.
