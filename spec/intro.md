## Introduction

This section is informative.

Several ToIP specifications describe parts of the same system and use the same vocabulary. When each specification carries its own copy of a definition, the copies diverge. This glossary holds the shared definitions in one place.

A term belongs here when two or more specifications use it with the same meaning. A term that only one specification uses stays in that specification. A term already defined in the [ToIP Main Glossary](https://glossary.trustoverip.org) or the [ToIP General IT Glossary](https://trustoverip.github.io/ctwg-general-glossary) is referenced from there and is not redefined here.

## Using This Glossary From a Specification

This section is informative.

This glossary is published with [Spec-Up-T](https://trustoverip.github.io/spec-up-t-website/), and a Spec-Up-T specification consumes it as an external specification. Add this entry to the `external_specs` array in the specification's `specs.json`:

```json
{
  "external_spec": "VTI_Glossary",
  "gh_page": "https://trustoverip.github.io/vti-glossary/",
  "url": "https://github.com/trustoverip/vti-glossary"
}
```

A specification can then use a term in either of two ways:

- **Transclude it.** Create a file in the specification's terms directory whose first line is `\[[tref: VTI_Glossary, VTI]]`. The definition is copied into the specification's own Terminology section when the specification is rendered, and ordinary `\[[ref: VTI]]` references in the text resolve to it.
- **Link to it.** Write `\[[xref: VTI_Glossary, VTI]]` anywhere in the text. The term becomes a link to its definition in this glossary.

In both cases the term name is the first name in the term's definition tag, shown as the original term in the list below. It is matched without regard to case.

A specification picks up a changed definition the next time that specification is rendered, not when this glossary changes.

## Maintaining This Glossary

This section is informative.

- Each term is one file in `spec/terms-definitions/`. The first line is a `\[[def: term, alias, ...]]` tag and each paragraph of the definition starts with `~`.
- Every term in this glossary is defined here with a `def` tag. A term MUST NOT be transcluded into this glossary with a `tref` tag, because a specification cannot transclude a term that is itself transcluded.
- A definition may link to a term in another glossary with an `xref` tag.
- The first name in a `def` tag is the name specifications reference. Renaming it breaks every specification that uses the term, and those specifications still render without failing. To change how a term is displayed, add an alias instead.
