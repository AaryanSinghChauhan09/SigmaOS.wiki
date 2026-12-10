# Documentation Policy

## Where content belongs

- Source repositories contain implementations, machine-readable manifests, configuration, tests, and build workflows. Their only persistent source branch is `main`.
- Keep `.md` and `.txt` files off source `main`. Put guides, architecture decisions, contribution instructions, and release notes in that repository's GitHub Wiki.
- `COMPONENT.toml` is the component's machine-readable contract. The Wiki explains the contract but does not replace the manifest.
- The SigmaOS connector Wiki owns cross-component architecture, registry-generated component pages, fleet status, and shared contributor guidance.

## Update the connector Wiki

1. Check out the `SigmaOS.wiki` GitHub Wiki repository on `main`.
2. From the connector checkout, run `SIGMAOS_WIKI_DIR=/path/to/SigmaOS.wiki make sync-wiki` to regenerate the registry-derived component pages.
3. Review the generated diff and edit human-maintained pages in the Wiki checkout.
4. Run `python3 scripts/generate_component_wiki.py --wiki-dir /path/to/SigmaOS.wiki --check` from the connector.
5. Commit and push the Wiki checkout's `main` branch.

The connector's `Documentation Policy` workflow rejects tracked `.md` and `.txt` files. It does not write or push Wiki content.

## Component Wikis

Use `scripts/wiki_push.sh [SigmaOS-component ...]` to dry-run updates to Home pages for local component checkouts whose GitHub Wiki already has a `main` branch. Pass `--apply` to commit and push those selected pages. The script preserves other pages and skips unavailable wikis. It does not enable Wiki settings or change repository visibility. Review each result and component status before treating generated metadata as implementation evidence.
