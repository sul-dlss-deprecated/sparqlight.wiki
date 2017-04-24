
Sparqlight is a blacklight application to replace Solr documents with SPARQL results.

## Configuration changes

Sparqlight changes the default blacklight configuration, including:

```ruby
# app/controllers/catalog_controller.rb
configure_blacklight do |config|

  # Class for sending and receiving requests from a search index
  # sparqlite removes: config.repository_class = Blacklight::Solr::Repository
  config.repository_class = Blacklight::Sparql::Repository

  # Model that describes a Document
  config.document_model = ::SparqlDocument

  # Model that maps search index responses to the blacklight response model
  # sparqlite removes: config.response_model = Blacklight::Solr::Response
  config.response_model = Blacklight::Sparql::Response

  # Sparqlite removes:
  # Default parameters to send to solr for all search-like requests....
  # config.default_solr_params = { ... }

  # etc.
end
```

Sparqlite adds SPARQL prefixes and jsonld contexts, e.g.
```ruby
# app/controllers/catalog_controller.rb
configure_blacklight do |config|
  # etc.

  # Prefix definition for SPARQL queries
  config.sparql_prefixes = {
    skos: "http://www.w3.org/2004/02/skos/core#",
    dcterms: "http://purl.org/dc/terms/",
    # etc.
  }

  config.entity_class = "nmo:Denomination"

  # JSON-LD frame used for generating response documents
  config.frame = JSON.parse %({
    "@context": {
      "nmo": "http://nomisma.org/ontology#",
      "skos": "http://www.w3.org/2004/02/skos/core#",
      "dcterms": "http://purl.org/dc/terms/",
      "skos:prefLabel": {"@language": "en"},
      "skos:definition": {"@language": "en"}
    },
    "@type": "nmo:Denomination",
    "dcterms:isPartOf": {
      "@type": "nmo:FieldOfNumismatics"
    }
  })

  # etc.
end
```


### Facet Fields

Sparqlite modifies the configuration for facet fields:
```ruby
# app/controllers/catalog_controller.rb
configure_blacklight do |config|
  # etc.

  # Facet fields, may be bound when querying
  # * _field name_ is predicate or other distinguishing identifier
  # * `label` used for human-readible form label
  # * `variable` is the SPARQL variable associated with the field
  # * `patterns` (optional) are SPARQL triple patterns necessary to navigate
  #    between `?id` and `variable`. Defaults to a pattern composed of
  #    `?id`, `predicate` and `variable`.
  # * `predicate` defaults to _field name_, but may be set separately if
  #    multiple fields use the same predicate (i.e., in different entities)
  # * `filter_language` set to true, if the configured language should be
  #    used as a filter for the variable result if it is a language-tagged literal.
  config.add_facet_field 'num_label',
    label: 'Numismatics',
    variable: "?num_lab",
    patterns: [
      "?id dcterms:isPartOf ?num",
      "?num a nmo:FieldOfNumismatics",
      "?num skos:prefLabel ?num_lab"
    ],
    filter_language: true
  
  #etc.
end
```

### Index Fields

Sparqlite modifies the configuration for index fields:
```ruby
# app/controllers/catalog_controller.rb
configure_blacklight do |config|
  # etc.

  # Sparql fields to be displayed in the index (search results) view
  #   The ordering of the field names is the order of the display 
  # * _field name_ is predicate or other distinguishing identifier
  # * `variable` is the SPARQL variable associated with the field
  # * `predicate` defaults to field name, but may be set separately if
  #   multiple fields use the same predicate (i.e., in different entities)
  # * `patterns` (optional) are SPARQL triple patterns necessary to navigate
  #   between `?id` and `variable`. They default to using the _field name_ as the
  #   predicate relating `?id` and `variable`. These are also used in CONSTRUCT
  #   when generating RDF triples to frame.
  # * `filter_language` set to true, if the configured language should be used
  #   as a filter for the variable result if it is a language-tagged literal.
  config.add_index_field 'skos:prefLabel', label: 'Label', variable: "?lab", filter_language: true
  config.add_index_field 'skos:definition', label: 'Definition', variable: "?defn", filter_language: true
  config.add_index_field 'num_label',
    field: 'dcterms:isPartOf',
    helper_method: 'render_numismatics',
    label: 'Numismatics',
    variable: "?num_lab",
    patterns: [
      "?id dcterms:isPartOf ?num",
      "?num a nmo:FieldOfNumismatics",
      "?num skos:prefLabel ?num_lab"
    ],
    filter_language: true

  # etc.
end
```


### Show Fields

Sparqlite modifies the configuration for show fields:
```ruby
# app/controllers/catalog_controller.rb
configure_blacklight do |config|
  # etc.

  # Sparql fields to be displayed in the show (single result) view
  #   The ordering of the field names is the order of the display 
  config.add_show_field 'skos:prefLabel', label: 'Label', variable: "?lab", filter_language: true
  config.add_show_field 'skos:definition', label: 'Definition', variable: "?defn", filter_language: true
  config.add_show_field 'num_label',
    field: 'dcterms:isPartOf',
    helper_method: 'render_numismatics',
    label: 'Numismatics',
    variable: "?num_lab",
    patterns: [
      "?id dcterms:isPartOf ?num",
      "?num a nmo:FieldOfNumismatics",
      "?num skos:prefLabel ?num_lab"
    ],
    filter_language: true

  # etc.
end
```

