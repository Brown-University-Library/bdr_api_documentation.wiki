## Info

The BDR Search API is based on [Solr], one of the two most popular indexers in the world, so many developers will be familiar with it, and there are many online resources for how to structure queries (one [example-resource]). It doesn't support all of Solr's query features, but does support many useful ones.

If the query is badly formatted, a ‘400 / Bad Request’ response will be returned.

If the search is successful (even if there are no results), a ‘200 / OK’ response will be returned.

[Solr]: <https://en.wikipedia.org/wiki/Apache_Solr>
[example-resource]: <https://lucene.apache.org/solr/guide/8_1/common-query-parameters.html#common-query-parameters>


## Structure

`https://repository.library.brown.edu/api/search/?[ search-query ]`


## Examples

- Query on title with row-definition
	- url: <https://repository.library.brown.edu/api/search/?q=primary_title:irish&rows=25>
	- note that although over 100 results are found, only 25 are returned
	- note that each result shows some 50+ elements of each result. Let's say you really only wanted a link to the item-id,title, and description. You could get those filtered results via: <https://repository.library.brown.edu/api/search/?q=primary_title:irish&rows=25&fl=pid,primary_title,abstract>
		- added `&fl=pid,primary_title,abstract`
	- and to get to the next 25: <https://repository.library.brown.edu/api/search/?q=primary_title:irish&rows=25&fl=pid,primary_title,abstract&start=25>
		- added `&start=25` (0 through 24 were the first 25)

- Find items in a collection, only returning title and pid
	- url: <https://repository.library.brown.edu/api/search/?q=rel_is_member_of_collection_ssim:%22bdr:wum3gm43%22&fl=primary_title,pid>
	- sometimes can provide more flexibility to specify the data returned than using the collections-api.

- Find items in a collection where the title does _NOT_ contain the word 'Page'
	- url: <https://repository.library.brown.edu/api/search/?q=rel_is_member_of_collection_ssim:%22bdr:wum3gm43%22%20AND%20-primary_title:*Page*&fl=primary_title,pid>
	- specifies that only the `primary_title` and `pid` fields are returned.

- Find items in a collection for those items that are _NOT_ part of another collection
	- url: <https://repository.library.brown.edu/api/search/?q=rel_is_member_of_collection_ssim:%22bdr:wum3gm43%22+-rel_is_part_of_ssim:*&fl=primary_title,pid>