Users can specify API parameters directly in the SPARQL query. Some variables will be replaced with input parameters in the GET/POST requests based on a set of conventions.
The syntax is based on the underscore character: '_', and can be easily learned by examples (`?` and `$` are equivalent):

 - `?_name` The variable specifies the API mandatory parameter _name_. The value is incorporated in the query as plain literal.
 - `?__name` The parameter _name_ is optional.
 - `?_name_iri` The variable is substituted with the parameter value as a IRI.
 - `?_name_literal` The parameter value is a plain literal (same as `?_name`).
 - `?_name_number` The parameter value is a number: `xsd:integer`, or `xsd:double` if it contains a dot.
 - `?_name_en` The parameter value is considered as literal with the language 'en' (any two-letter tag, e.g., en, it, es).
 - `?_name_integer` The parameter value is considered as literal and the XSD datatype 'integer' is added during substitution. Any XSD datatype can be used (e.g., `decimal`, `float`, `date`, `duration`).
 - `?_name_prefix_datatype` The parameter value is considered as literal and the datatype 'prefix:datatype' is added during substitution. The prefix must be declared in the query, according to the SPARQL syntax; `xsd` is always available, also when not declared. The local name may contain underscores (e.g., `?_amount_ex_due_date` is typed `ex:due_date`).
 - `SERVICE ?_endpoint_iri { ... }` A parameter used as the IRI of a SERVICE clause is supported only if enabled with the Java system property `-Dbasil.sparql.serviceParameters=true` (default: disabled). The value is always substituted as IRI. When enabled, the caller chooses which endpoint is queried: do not enable it on a public server unless this is intended.

**The underscore is reserved.** It separates the parts of the variable name, so a parameter name cannot contain it. For example, `?_first_name` is the parameter _first_ with an unknown suffix (substituted as plain literal), and `?_first_name_en` is the parameter _first_ typed `name:en`.

**Undeclared prefixes.** Since version 1.0.0-RC2, creating or updating an API with a `?_name_prefix_datatype` parameter whose prefix is not declared in the query fails with an error (HTTP 400). APIs stored with earlier versions are still loaded; such parameters are substituted as plain literals.

**Substitution is safe against injection.** Each value is serialised as an RDF term (escaped literal, IRI, or number) before the query is parsed, so a value cannot change the structure of the query.

Live example:

 - Specification: http://basil.kmi.open.ac.uk/app/#/basil/1jyiuzusozvqb
 - API: http://basil.kmi.open.ac.uk/basil/1jyiuzusozvqb/api-docs