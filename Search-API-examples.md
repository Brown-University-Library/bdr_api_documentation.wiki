## Structure

`https://repository.library.brown.edu/api/search/?[ search-query ]`

## Examples

- Query on title with row-definition
	- url: <https://repository.library.brown.edu/api/search/?q=primary_title:irish&rows=25>
	- note: although over 100 results are found, only 25 are returned

The search query should be formatted the same way as standard Solr queries

[Solr query documentation](https://lucene.apache.org/solr/guide/8_1/common-query-parameters.html#common-query-parameters)

If the query is badly formatted, a ‘400 / Bad Request’ response will be returned.

If the search is successful (even if there are no results), a ‘200 / OK’ response will be returned.