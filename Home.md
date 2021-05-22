Welcome to the LIT wiki!

# Activities

Based on [ActivityPub](https://www.w3.org/TR/activitypub/). Showing standardized Activities.

## `Create` Activity

```
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "type": "Create",
  "id": "https://example.net/~mallory/87374",
  "actor": "https://example.net/~mallory",
  "object": {
    "id": "https://example.com/~mallory/note/72",
    "type": "article",
    "content": {
      author: "",
      title: "",
      journal: "",
      year: "",
      volume: "",
    },
  },
}

```