Welcome to the LIT wiki!

# Activities

Based on [ActivityPub](https://www.w3.org/TR/activitypub/). Showing standardized Activities.

## `Create` Activity

Based on [ActivityPub](https://www.w3.org/TR/activitypub/#create-activity-outbox) and [Activity Vocabulary](https://www.w3.org/TR/activitystreams-vocabulary/#dfn-create). Modified to include literature specific fields in `content` of the `object`. Here shown a example based on bibtex type article. Different types of literature will present different fields in the `content`.

This needs comment by the Database and Client-Server Groups.

```
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "type": "Create",
  "id": "https://example.net/~mallory/87374",
  "actor": "https://example.net/~mallory",
  "object": {
    "id": "https://example.com/~mallory/article/72",
    "attributedTo": "https://example.net/~mallory",
    "type": "article",
    "content": {
      "author": "",
      "title": "",
      "journal": "",
      "year": "",
      "volume": "",
    },
  },
  "published": "2015-02-10T15:04:55Z",
  "cc": ["https://example.com/~erik/followers"],
}

```
