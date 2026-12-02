# Open Notebook

A Biorouter extension for open-notebook.

Retired. This extension no longer calls an open-notebook server and only reports that it is retired. Remove it.

Current version: **0.2.0**

> **Retired.** Open Notebook was retired on 2026-11-22 and no longer calls any service. Why: Biorouter's built-in Knowledge extension now holds notes and sources. Use instead: Use the built-in Knowledge extension.

This is the final release of a retired Biorouter extension. It replaces every
earlier tool with one, `opennotebook_status`, which shows the notice above. It holds no
credentials, reads no setting and calls no service. Remove the extension in
Biorouter once you no longer need the notice.

## Tools

- `opennotebook_status`: shows why Open Notebook was retired and what to use instead. It calls no service.

## Bundled skills

Every skill an earlier release bundled is kept, and each now says where its content
moved. An update never deletes a file an earlier version installed, so keeping the
paths is what replaces the old instructions.

## Develop and release

```bash
uv sync
uv run python -m unittest discover -s tests -v
uv run python scripts/build_brxt.py
```

Do not edit `src/opennotebookagent/_kit/` or `tests/kit_testing/`: they are vendored from the BRXT
adapter kit in the Biorouter repository (`scripts/brxt-adapter-kit/`).

## Provenance and credits

Made by the Baranzini Lab (Wanjun Gu, UCSF).

Original work of the Baranzini Lab.

Version 0.2.0 of `opennotebookagent` reports that this extension is retired.

The extension and the Biorouter BRXT adapter kit 1.0.0 used for this release are licensed under Apache-2.0.

### Data and services

Version 0.1.0 used the Open Notebook server API from the Open Notebook project (lfnovo/open-notebook). The terms of the institution or person operating the server applied.

### Earlier versions

Version 0.1.0 drew its choice of service from Scientific Agent Skills by K-Dense Inc.

Timothy Kassis, Vinayak Agarwal, Yuhuan He, Darshil Patel and Aubrey M. Brueckner. Scientific Agent Skills: A Library of Procedural Knowledge for Research Agents. arXiv:2609.00065 (2026). doi:10.48550/arXiv.2609.00065

### Contributors

- Wanjun Gu, Baranzini Lab, UCSF: author

This extension's copyright line and licence are in `LICENSE` and `NOTICE`.

Curated and organized by Wanjun Gu, Baranzini Lab, UCSF.

## License

Apache-2.0. See `LICENSE` and `NOTICE`.
