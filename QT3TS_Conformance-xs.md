## QT3TS Conformance Summary - XSD-Features

| Tests | Passed | Skipped |
| --- | --- | --- |
| 164 | 137 | 27 |

## Ignore Reasons

The following table gives an overview of all reasons to exclude one of the bellow listed test cases from being executed. The reasons are referanced bellow by there *Reason Code*.

| Reason Code | Description | Number of Ignored Tests |
| --- | --- | --- |
| `SHE-XSD` | Schema-awareness is not supported by Saxon-HE | 5 |
| `RES-XP3-1` | The XPath engine supports only XPath 3.1. | 22 |



## Ignored Test Cases

The following table lists all test case (of the given test group) that are marked as pending. The reason are referenced by a reason code which can be looked up in the table above.

| Test-ID | Description | Ignore Reason Code |
| --- | --- | --- |
| `cbcl-anyURI-004` | Test parsing of subdelim characters in reg-name | RES-XP3-1 |
| `cbcl-anyURI-006` | Test parsing of subdelim characters in seqment | RES-XP3-1 |
| `cbcl-anyURI-009` | Test parsing of subdelim characters in query | RES-XP3-1 |
| `cbcl-anyURI-012` | Test parsing of subdelim characters in fragment | RES-XP3-1 |
| `xs-double-004` | Ensure +INF rejected in XSD 1.0 | SHE-XSD |
| `xs-double-005` | Parse a particular number known to cause trouble in Java and PHP. Some versions of Java go into an infinite loop on this one. You may be able to fix this by applying a Java patch: see http://www.oracle.com/technetwork/topics/security/alert-cve-2010-4476-305811.html | SHE-XSD |
| `xs-error-017` | xs:error in the signature of a function. | RES-XP3-1 |
| `xs-error-018` | xs:error in the signature of a function. | RES-XP3-1 |
| `xs-error-019` | xs:error in the signature of a function. | RES-XP3-1 |
| `xs-error-020` | xs:error in the signature of a function. | RES-XP3-1 |
| `xs-error-021` | xs:error in the signature of a function. | RES-XP3-1 |
| `xs-error-022` | xs:error in the signature of a function. | RES-XP3-1 |
| `xs-error-023` | xs:error in a variable type declaration. | RES-XP3-1 |
| `xs-error-025` | xs:error in a variable type declaration. | RES-XP3-1 |
| `xs-error-027` | xs:error in a variable type declaration. | RES-XP3-1 |
| `xs-error-028` | xs:error in a variable type declaration. | RES-XP3-1 |
| `xs-error-029` | xs:error in a variable type declaration. | RES-XP3-1 |
| `xs-error-031` | xs:error in a variable type declaration. | RES-XP3-1 |
| `xs-error-045` | typeswitch with xs:error. | RES-XP3-1 |
| `xs-error-046` | typeswitch with xs:error. | RES-XP3-1 |
| `xs-error-054` | xs:error in the signature of a function. | RES-XP3-1 |
| `xs-float-004` | Ensure +INF rejected in XSD 1.0 | SHE-XSD |
| `cbcl-normalizedstring-002` |  | RES-XP3-1 |
| `xs-numeric-020` | implicit conversion to xs:numeric from xs:untypedAtomic | RES-XP3-1 |
| `xs-numeric-021` | xs:numeric as an element type | SHE-XSD, SHE-XSD |
| `xs-numeric-022` | xs:numeric as an attribute type | SHE-XSD, SHE-XSD |
| `cbcl-token-002` |  | RES-XP3-1 |

