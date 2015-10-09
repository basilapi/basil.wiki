Basil is now online as a public service at http://basil.kmi.open.ac.uk

Documentation is coming soon...

## SPARQL variable name convention for WEB API parameters mapping
The conventions is based on the underscore character: '_', and can be easily learned by examples:

 - `?_<name>` The variable specifies the API parameter <name> (mandatory, by de- fault). The value is incorporated in the query as plain literal.
 - `?__<name>` The parameter 'name' is optional.
 - `?_<name>_iri` The variable is substituted with the parameter value as a IRI.
 - `?_<name>_<lang>` The parameter value is considered as literal with the language 'lang' (e.g., en,it,es, etc.).
 - `?_<name>_<xsd-datatype>` The specification includes an XSD data type (e.g., integer,date, etc.) .
 - `?_<name>_<prefix>_<type>` The specification includes a custom data type: prefix:type (e.g., rdf:HTML).