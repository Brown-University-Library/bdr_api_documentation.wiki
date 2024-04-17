## Item API info

(Be sure to read the `JSON Note` on the [[Overview]] page.)

The item-api returns data about an item, such as primary_title and object_type.

If the item-id is not found, or is a private object, a 403 Forbidden response will be returned.

Structure: `https://repository.library.brown.edu/api/items/[ item-id ]/`

## Example

<https://repository.library.brown.edu/api/items/bdr:80246/>

This will return data like...

```
{
  "pid": "bdr:80246",
  "fed_created_dsi": "2012-07-02T08:20:56.449Z",
  "object_created_dsi": "2012-07-02T08:20:56.449Z",
  "fed_last_modified_dsi": "2023-02-18T22:02:41.302Z",
  "object_last_modified_dsi": "2023-02-18T22:02:41.302Z",
  "storage_location_ssi": "ocfl",
  "fed_object_size_lsi": 163363692,
  "object_size_lsi": 163363692,
  "rel_content_models_ssim": [
    "commonMetadata",
    "image-compound",
    "archiveMETS",
    "masterImage"
  ],
  "rel_object_type_ssi": "image",
  "object_type": "image",
[snip]
```

This is just the first few lines of some 400+ lines of information.

---