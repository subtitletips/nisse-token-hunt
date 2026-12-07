# Nisse's Token Hunt

A free Christmas game about how AI reads text. AI language models don't read letters or whole words; they read **tokens**, pieces of words. Guess where the AI cuts 19 words (Christmas words and AI words, Danish and English), then see the real cuts.

- **Play:** https://subtitletips.github.io/nisse-token-hunt/
- Long Danish compounds often get cut into more tokens than their English twins: *kontekstvindue* is 6 tokens, *context window* is 2.

The token cuts come from OpenAI's open tokenizer **o200k_base** (via [gpt-tokenizer](https://www.npmjs.com/package/gpt-tokenizer)). Other models, Claude included, cut a little differently.

Everything runs in your browser. No sign-up, no tracking.

From the Nisse's Subtitle Advent Calendar. Glædelig jul!
