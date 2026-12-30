# Network Reader

[Open Network Reader](https://iyalvan.github.io/network/) · [Reading paths](https://iyalvan.github.io/network/#paths)

An independent field guide to the US cable and broadband business. Follow how a build decision, a price change or a new service affects customers and the economics of a network.

The library combines operator filings, trade publications, engineering resources, interviews, research and people to follow. The reading paths connect three sources to one question.

## Using the guide

- Press `/` to search, then narrow the results by topic or format.
- Use the bookmark icon to save sources in this browser.
- Choose **Export bookmarks** to download the current selection as browser bookmarks. Open **Saved** first to export your personal list.

## Maintaining the directory

The page is a standalone `index.html`. Open it directly in a browser to preview changes. It has no build step or external JavaScript dependencies.

1. Append a row to the `catalog` array. Each row holds the display title, canonical HTTPS URL, format key, topic codes and a short reading note.
2. Use the keys in `formats` and `topics`. A source can have several topic codes. Write a note that tells the reader what to look for.
3. Keep the first six featured entries aligned with `feature`. Reading paths use zero-based catalog positions. If you reorder or remove entries, update the affected paths.
4. Check each new link and test search, saved items and reading paths. Refresh the review date when revisiting the collection.

GitHub Pages serves the root of `gh-pages`. To release an update from a reviewed `main` branch, fast-forward `gh-pages` to the same commit and confirm the Pages workflow succeeds. If the branches have diverged, inspect both sets of changes before publishing.
