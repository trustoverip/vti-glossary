# Verifiable Trust Infrastructure (VTI) Glossary

**📖 Read the glossary: <https://trustoverip.github.io/vti-glossary/>**

This repository holds the shared glossary for the ToIP Verifiable Trust Infrastructure (VTI) and Decentralized Trust Graph (DTG) specifications. A term that more than one specification relies on is defined once here, and each specification references or transcludes it instead of keeping its own copy.

The glossary is a [Spec-Up-T](https://trustoverip.github.io/spec-up-t-website/) document. It is rebuilt on every push to `main` by the *Render and Deploy* workflow, which renders to the `gh-pages` branch. `docs/` is build output and is never committed to `main`.

## Using a term in a specification

Add the glossary to `external_specs` in the specification's `specs.json`:

```json
{
  "external_spec": "VTI_Glossary",
  "gh_page": "https://trustoverip.github.io/vti-glossary/",
  "url": "https://github.com/trustoverip/vti-glossary"
}
```

Then either transclude the term or link to it:

- **Transclude:** create a file in the specification's `spec/terms-definitions/` whose first line is `[[tref: VTI_Glossary, VTI]]`. The definition is copied into that specification's Terminology section, and its existing `[[ref: VTI]]` references keep working.
- **Link:** write `[[xref: VTI_Glossary, VTI]]` anywhere in the text.

Use the first name in the term's `[[def: ...]]` tag. A specification picks up a changed definition the next time it is rendered, so re-run its *Render and Deploy* workflow after a definition changes here.

## Adding or changing a term

- Each term is one file in `spec/terms-definitions/`. The first line is `[[def: term, alias, ...]]` and each paragraph of the definition starts with `~`.
- Define every term here with `[[def: ...]]`. Do not `tref` a term into this glossary from another glossary: a specification cannot transclude a term that is itself transcluded. A term that already exists in the [ToIP Main Glossary](https://glossary.trustoverip.org) is referenced from there by the specifications directly.
- Do not rename the first name in a `[[def: ...]]` tag once specifications use it. The specifications that reference it still render, with a "term not found" message in place of the definition. Add an alias instead.
- Per the DTGWG's Joint Development Foundation charter, source code contributions to this repository are subject to the [Developer Certificate of Origin version 1.1](http://developercertificate.org/). Sign off each commit (`git commit -s`) to certify it.

## Building locally

```bash
npm install
npm run render
```

The rendered glossary is written to `docs/index.html`.
