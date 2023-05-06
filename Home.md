Welcome to the llm-knowledge-agent wiki!

This wiki will be used for notes, high-level architecture, etc. that will get broken down into specific issues.

# Description
An agent to research a given topic by doing [analytical and syntopic reading](https://fs.blog/how-to-read-a-book/#:~:text=4.-,Syntopical%20Reading,ideas%2C%20vocabulary%2C%20and%20arguments.), summarizing and extracting main points, connecting them together, and forming new knowledge outputs such as [zettels](https://zettelkasten.de/posts/overview/) or [evergreen notes](https://codex.erisianrite.com/Bins/Evergreen+Notes/What+Is+An+Evergreen+Note+Anyways).

# Workflows to support

0. Load existing knowledgebase into vector DB (Pinecone)
1. Given article text and output template, generate a literature note, interact with user to refine it (more detail, skip some detail, etc.)
2. Given article text and generated literature note, offer user to create evergreen notes/zettels, interact with user to refine them, based on detected assertions and main points
3. Given generated zettels, connect with rest of knowledgebase. Semantic search across existing knowledgebase for similar notes, and either connect via backlinks or integrate into same note (probably based on a similarity threshold). Interact with user to refine.

## Literature note
- Short (~20% min. 3 sentences) summary
- [Assertions](https://language.bel.bio/language/structure/)/arguments/points
- Topic

# Constraints
- Restrict input to article text
- Restrict output to [Obsidian markdown](https://www.markdownguide.org/tools/obsidian/)

# Future features
- Instead of providing article text, provide URL or file (PDF, etc.)
- Multimedia parsing
- Support for larger media (books, etc.)
- Outline + section summaries