# gUFO XSLT and XQuery Serialization 3.1

Namespace `https://hiltonroscoe.com/ns/gufo/serialization#`. Turtle prefix `ser31`, confirmed on the board before any class.

The pinned edition is XSLT and XQuery Serialization 3.1, W3C Recommendation 21 March 2017, in `references/REC-xslt-xquery-serialization-31-20170321.html`. The clause map is `docs/clause-map.md`.

The spine imports gUFO, markup, and XDM 3.1 at `0347265648c9e1944aefffd180132b10e2f08540`. Domain classes are in `ontology/serialization.ttl`. Output methods and parameters are classes. The octet production is recorded. Citation records are in `ontology/references.ttl` and are not part of the reasoned graph.

## Gate

```powershell
.\ci\gate.ps1
```

On this machine, `JAVA_HOME` must point at a JDK 25 and `./mvnw test` is the same gate. Sibling checkouts supply the imports named in `ci/upstream.lock`.

Definitions in the Turtle are original wording. `ser31:specQuote` is declared and unused.

## Layout

```
references/                         pinned recommendation
ontology/foundational.ttl           spine, no domain class
ontology/serialization.ttl          methods, parameters, normalization, character maps
ontology/serialization-abox.ttl     examples
ontology/references.ttl             citation records
ontology/clauses.ttl                leaf manifest
ontology/coverage.ttl               one entry per leaf
cq/foundational-cq.ttl              competency questions
```
