# MWP Episode Catalog

Complete metadata catalog for all [My Weird Prompts](https://myweirdprompts.com) podcast episodes — an AI-generated podcast exploring weird and wonderful topics.

## Dataset

`episodes.csv` contains metadata for **1,663 episodes** exported from the MWP production database.

### Columns

| Column | Description |
|--------|-------------|
| `episode_number` | Sequential episode number |
| `title` | Episode title |
| `slug` | URL-friendly identifier |
| `pub_date` | Publication date (YYYY-MM-DD) |
| `category` | Primary category (e.g., ai, geopolitics, technology, health) |
| `subcategory` | Optional subcategory within the primary category |
| `tags` | Semicolon-separated topic tags |
| `duration` | Episode duration (MM:SS) |
| `episode_url` | Full URL to the episode page |
| `description` | Short episode description |

### Categories

Episodes span a wide range of topics including: ai, geopolitics, technology, health, science, culture, economics, philosophy, audio-speech, history, and more.

## Note

This is a **point-in-time export** of the episode catalog. The live database (which powers [myweirdprompts.com](https://myweirdprompts.com)) contains the latest data including new episodes published after this export.

For a richer dataset with full transcripts, show notes, and embeddings, see the Hugging Face dataset: [My-Weird-Prompts/episodes](https://huggingface.co/datasets/My-Weird-Prompts/episodes).

## Links

- [myweirdprompts.com](https://myweirdprompts.com) — podcast website
- [My-Weird-Prompts on GitHub](https://github.com/My-Weird-Prompts) — GitHub organization

## License

This data is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
