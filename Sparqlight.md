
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

  # Sparqlite adds:
  # Prefix definition for SPARQL queries
  config.sparql_prefixes = {
    skos: "http://www.w3.org/2004/02/skos/core#",
    dcterms: "http://purl.org/dc/terms/",
    # etc.
  }
```
