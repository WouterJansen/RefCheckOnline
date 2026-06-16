# RefCheck

A simple web app for local validation of scientific references. It is created as a single-file static web app that can be deployed to static hosts such as to GitHub Pages. Everything runs locally and uses API calls for the cross referencing. Keys or other content are never sent anywhere except the respective APIs.

## APIs used 
all are free, no key required for basic use.

| API | Base URL | Key needed? |
|-----|----------|-------------|
| CrossRef | `api.crossref.org/works` | No (email for polite pool) |
| Semantic Scholar | `api.semanticscholar.org/graph/v1` | No (key for higher rate limits) |
| OpenAlex | `api.openalex.org/works` | No |
| arXiv | `export.arxiv.org/api/query` | No |

## Disclaimer

This app was completely vibe-coded and that this repository is provided as is, will not be actively updated and comes without warranty or support.
