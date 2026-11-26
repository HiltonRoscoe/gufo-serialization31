# Clause map

Pinned edition: XSLT and XQuery Serialization 3.1, W3C Recommendation 21 March 2017, `references/REC-xslt-xquery-serialization-31-20170321.html`.

Board IRI `https://hiltonroscoe.com/ns/gufo/serialization#`. Prefix `ser31`, confirmed on the board before any class. No other namespace is introduced.

XDM is imported at `0347265648c9e1944aefffd180132b10e2f08540`. The spine imports `https://hiltonroscoe.com/ns/gufo/xdm#`. The gate binds that IRI to `ontology/data-model.ttl` of that commit, because the XDM spine file declares no class. Item, sequence, node, and document node are not redeclared. This ontology does not import XPath 3.1 and does not wait for it.

## Incorporated documents

| Document | Where this recommendation uses it | Row |
| --- | --- | --- |
| XQuery and XPath Data Model 3.1, 21 March 2017 | Input sequence and result tree | T1. Import `https://hiltonroscoe.com/ns/gufo/xdm#`. Cited edition equals modeled edition. |
| XQuery and XPath Functions and Operators 3.1, 21 March 2017 | Casts, array flattening, normalization, URI escaping | T1. No import. Owner `https://hiltonroscoe.com/ns/gufo/xpath-functions#`. |
| XML Path Language (XPath) 3.1, 21 March 2017 | Parameter extraction expressions | Not imported. The static context and the dynamic context are not classes here. |
| XQuery 3.1, 21 March 2017 | Host language | T4. Citation only. |
| XSLT 3.0, Candidate Recommendation 7 February 2017 | Host language | T2. The cited text is the candidate recommendation, not the recommendation of 8 June 2017. Not imported. |
| XML 1.0 (Fifth Edition), 26 November 2008, or XML 1.1 (Second Edition), 16 August 2006 | Version parameter | T2. The pair is not one modeled edition. Neither ontology is imported. No document class. |
| Namespaces in XML 1.0 (Third Edition), 8 December 2009, or Namespaces in XML 1.1 (Second Edition), 16 August 2006 | Follows the XML version | T2. Not imported. Expanded names stay `xdm:ExpandedQName`. |
| XML Schema Part 1: Structures Second Edition, 28 October 2004 | Appendix B | Recorded. The 5 April 2012 structures edition is a different document and is not imported. |
| XSD 1.1 Part 2: Datatypes, 5 April 2012 | Atomic values, through XDM | Cited edition equals the modeled edition. This spine does not import it. |

## Modules

| File | Role |
| --- | --- |
| `ontology/foundational.ttl` | Spine. Imports gUFO, markup, and XDM. No domain class. |
| `ontology/serialization.ttl` | Output methods, parameters, sequence normalization, character maps, errors. |
| `ontology/serialization-abox.ttl` | Examples. |
| `ontology/references.ttl` | Citation records. Not in the reasoned graph. |
| `ontology/clauses.ttl` | Leaf manifest. |
| `ontology/coverage.ttl` | One entry per leaf. |

## gUFO

Particular, then stereotype. The serialization run is the event. An output method, the parameter namespace, and a character map are types, and none is a subclass of an abstract individual. A parameter is a quality and uses `ser31:parameterValue`, a subproperty of `gufo:hasQualityValue`. A process gloss is an event. The archetype placeholder document class is not declared. A result tree is `xdm:DocumentNode`.

The octet production is recorded on clause 4. It is not an axiom.

## Leaves

| Clause | Status | Term or reason |
| --- | --- | --- |
| 1 | encoded | `ser31:Serialization`, `ser31:SerializationLanguage`, `ser31:SerializationRecommendation` |
| 1.1 | recorded | RFC 2119 keywords are not classes of this language. |
| 1.2 | encoded | `ser31:ParameterNamespace` |
| 2 | encoded | `ser31:SequenceNormalization` |
| 3 | encoded | `ser31:SerializationParameter` and the 21 parameter classes |
| 3.1 | recorded | Extraction expressions are XPath, XQuery, or XSLT. XPath 3.1 is not imported. |
| 4 | recorded | The byte-production procedure is not an OWL axiom. |
| 5 | encoded | `ser31:XmlOutputMethod` |
| 5.1 | recorded | Parameter applicability does not compute a value. |
| 6 | encoded | `ser31:XhtmlOutputMethod` |
| 6.1 | recorded | Parameter applicability does not compute a value. |
| 7 | encoded | `ser31:HtmlOutputMethod` |
| 7.1 | recorded | HTML element writing is a character procedure. |
| 7.2 | recorded | HTML attribute writing is a character procedure. |
| 7.3 | recorded | HTML character-data writing is a character procedure. |
| 7.4 | recorded | Parameter applicability does not compute a value. |
| 8 | encoded | `ser31:TextOutputMethod` |
| 8.1 | recorded | Parameter applicability does not compute a value. |
| 9 | encoded | `ser31:JsonOutputMethod` |
| 9.1 | recorded | Parameter applicability does not compute a value. |
| 10 | encoded | `ser31:AdaptiveOutputMethod` |
| 10.1 | recorded | Parameter applicability does not compute a value. |
| 11 | encoded | `ser31:CharacterMap` |
| 12 | encoded | `ser31:Serializer`, `ser31:HostLanguage`, `ser31:SerializationError` |
| A.1 | recorded | Citation records, not domain classes. |
| A.2 | recorded | Informative citations, not domain classes. |
| B | recorded | The 28 October 2004 schema is not the 5 April 2012 structures edition. |
| C | encoded | `ser31:SerializationError` |
| D | recorded | URI attribute names come from the HTML candidate recommendation. |
| E.1 | recorded | Non-normative checklist. |
| E.2 | recorded | Non-normative checklist. |
| F.1 | recorded | Non-normative change log. |
| F.2 | recorded | Non-normative change log. |
| F.3 | recorded | Non-normative change log. |
| F.4 | recorded | Non-normative change log. |
