# Find and Verify Literature

## Define the Search

Turn the user's question into a search that could change the answer. For a theorem, use the named result, premises and conclusion. For an empirical claim, search the phenomenon and setting, adding the comparator and measure when the claim concerns a difference. Use a supplied identifier or distinctive title first. Expand terms and follow references or citing papers when a relevant line of evidence is missing.

Choose sources for their coverage of the question. Use an appropriate field index, arXiv for relevant preprints, Crossref for bibliographic records and the publisher for the version of record. Apply the user's journal or date limits. For an overview, seek contrasting approaches, replications and negative findings. For a systematic review, define eligibility and screening criteria before selecting studies. Record the exact queries, sources, dates, filters and exclusion reasons so the search can be repeated. Bound claims about novelty or absence by the search actually performed.

## Identify the Work and Its Versions

Use available scholarly tools or public bibliographic interfaces. For a Crossref lookup, set `paper_query` to public bibliographic terms. Set `paper_doi` to a verified bare DOI to retrieve BibTeX.

```bash
curl -fsSG --data-urlencode "query.bibliographic=$paper_query" \
  --data 'rows=5' --data 'select=DOI,title,author,published' https://api.crossref.org/works
curl -fsSL -H 'Accept: application/x-bibtex' "https://doi.org/$paper_doi"
```

Check the title, ordered authors, date, venue and identifiers. Deduplicate by persistent ID, then by title, author and date. Link a preprint to its published version and check which one contains the relevant result. Inspect corrections or withdrawals that affect the claim. Use the existing bibliography key for the same work and preserve the metadata in the requested reference format. Leave unresolved fields open.

## Verify the Citation

Use metadata to locate the work. Then open the result, proof, figure or passage on which the proposed citation depends. Compare its assumptions, conditions and conclusion with the statement the user wants to support. Identify direct or partial support, background relevance and contrary evidence in plain language. When only an abstract is accessible, use it for the details it actually states. If the primary evidence supports a narrower claim, narrow the wording or locate another source before inserting the citation.

Crossref documents its [work records](https://www.crossref.org/documentation/retrieve-metadata/rest-api/) and [citation formats](https://www.crossref.org/documentation/retrieve-metadata/content-negotiation/).
