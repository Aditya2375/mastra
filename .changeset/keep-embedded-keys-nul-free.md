---
'@mastra/core': patch
---

Fixed a resumed agent run failing with `JSON keys collide after PostgreSQL normalization` when semantic recall is on and the run had suspended, for example for a tool that needs approval. The record of already embedded messages now uses a separator that PostgreSQL JSON storage keeps, so a resumed run recognizes the messages it already embedded instead of embedding them a second time.
