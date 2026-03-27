# ElasticSearch
Types of Fields: 
### String Data Types
#### Text Field (text)
A text field is designed for full-text search. When you index content in a text field, Elasticsearch's analyzer process breaks it down into individual tokens, a process that includes:
* Tokenizing: Splitting the text into individual words.
* Lowercasing: Converting all words to lowercase.
* Removing stop words: Filtering out common words like "the," "a," and "is."
* Stemming: Reducing words to their root form (e.g., "running," "ran," and "runs" all become "run").\

Because of this analysis, a text field is perfect for when a user's search query doesn't need to match the data exactly. For example, if a user searches for "running shoes," a text field can find a document containing "He was running to buy shoes" because the analyzer reduced both "running" and "ran" to the same root.
#### Keyword Field (keyword)
A keyword field is designed for exact matches. The content is indexed exactly as it is given, without any analysis. It's treated as a single, indivisible token. This makes it ideal for structured data like tags, IDs, email addresses, or product names where you need to search for an exact value.

keyword fields are also essential for sorting and aggregations, such as counting the number of documents per unique keyword. You can't sort or aggregate on a text field because the analyzed tokens don't represent the original value.

### Numeric Data Types
* long, integer, short, byte: For whole numbers of various sizes. Use the smallest type that fits your data to optimize storage.
* double, float, half_float, scaled_float: For floating-point numbers. scaled_float is great for financial data, as it uses a fixed scale to avoid precision issues.

### Date Types
* date: For date and time values. Elasticsearch can parse dates from various formats (e.g., "2023-08-21", "2023-08-21T14:30:00Z"). Dates are stored internally as a long representing milliseconds since the epoch, which allows for powerful range queries and aggregations

### Boolean
* Stores true or false values.
### Binary
* Stores Base64-encoded binary data.
### Range
* integer_range, float_range, long_range, double_range, date_range, ip_range.
* Stores ranges instead of single values.
### Complex Types
#### Object
The object data type in Elasticsearch is used to store JSON objects with nested fields. However, it doesn't work well with arrays of objects because of how it flattens the data during indexing.

```
{
  "group": [
    { "first": "Alex", "last": "Smith" },
    { "first": "Jane", "last": "Jones" }
  ]
}
```
When Elasticsearch indexes this with an object mapping, it will flatten the data into a single list of names and a single list of ages. The internal index will look something like this:\
group.first: ["Alex", "Jane"]\
group.last: ["Smith", "Jones"]\
A query for group.first: Alex AND group.last: Jones would incorrectly return this document as a match because both "Alex" and "Jones" exist in the document, even though they belong to different people in the original array. This is a common issue known as the "flattening problem.".\
### The Solution: The nested Type
A specialized type of object. Needed when you have an array of objects and want each object in the array to be treated as an independent entity.
By using the nested type, each object in the group array is indexed as a separate, hidden document. This means the relationship between "Alex" and "Smith" is maintained at the document level. When you query a nested field, Elasticsearch runs a query on these hidden documents.\
Therefore, a query for group where:\
* group.first is Alex AND group.last is Smith will match. ✅ It finds a single nested document where both conditions are true.
* group.first is Alex AND group.last is Jones will not match. ❌ It correctly understands that "Alex" and "Jones" are not in the same hidden document.
In Elasticsearch, "search as false" generally refers to configuring a field in your index mapping so that it is not indexed and therefore not searchable. This is achieved by setting the index mapping parameter to false for a specific field.
### Specializeddata Types
#### IP
* For storing IPv4/IPv6 addresses.
* Enables CIDR-based queries and range filters.
#### Geo
* geo_point: for lat/lon pairs (maps, distance queries).
* geo_shape: polygons, lines, complex regions.

This makes the nested data type essential for any use case where you have an array of structured objects and need to perform accurate queries that rely on the relationships between the fields within each object.

### Create a Mapping

```
// PUT /books/_mapping
{
  "properties": {
    "title": { "type": "text" },
    "author": { "type": "keyword" },
    "description": { "type": "text" },
    "price": { "type": "float" },
    "publish_date": { "type": "date" },
    "categories": { "type": "keyword" },
    "reviews": {
      "type": "nested",
      "properties": {
        "user": { "type": "keyword" },
        "rating": { "type": "integer" },
        "comment": { "type": "text" }
      }
    }
  }
}
```

#### Add Documents
```
// POST /books/_doc
{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "description": "A novel about the American Dream in the Jazz Age",
  "price": 9.99,
  "publish_date": "1925-04-10",
  "categories": ["Classic", "Fiction"],
  "reviews": [
    {
      "user": "reader1",
      "rating": 5,
      "comment": "A masterpiece!"
    },
    {
      "user": "reader2",
      "rating": 4,
      "comment": "Beautifully written, but a bit sad."
    }
  ]
}
```

Each of these requests will return a document ID along with data about how the document was persisted across the cluster.

```
// PUT /books/_doc/kLEHMYkBq7V9x4qGJOnh
{
  "title": "To Kill a Mockingbird",
  "author": "Harper Lee",
  "description": "A novel about racial injustice in the American South",
  "price": 13.99,
  "publish_date": "1960-07-11",
  "categories": ["Classic", "Fiction"],
  "reviews": [
    {
      "user": "reader3",
      "rating": 5,
      "comment": "Powerful and moving."
    }
  ]
}
```

#### Updating Documents
Updating a document is similar to creating a document, but you need to specify the document ID in the URL. We can raise our price by specifying the entire document:
```
// PUT /books/_doc/kLEHMYkBq7V9x4qGJOnh
{
  "title": "To Kill a Mockingbird",
  "author": "Harper Lee",
  "description": "A novel about racial injustice in the American South",
  "price": 13.99,
  "publish_date": "1960-07-11",
  "categories": ["Classic", "Fiction"],
  "reviews": [
    {
      "user": "reader3",
      "rating": 5,
      "comment": "Powerful and moving."
    }
  ]
}
```
And this might be appropriate in some instances, but it can be risky! If another process is updating the same document concurrently, you could overwrite their changes.\
If we want to guard against this we can use the _version field from above to specify that we only want to update the document if the version matches. The following request will only update the document if the version is 1. Otherwise it will throw an error. like ` PUT /books/_doc/kLEHMYkBq7V9x4qGJOnh?version=1`

#### Search
scoring is at the heart of Elasticsearch search.
Elasticsearch doesn’t just return matching docs — it gives each document a _score (relevance).That score determines ranking.\
🔹 The core formula: BM25
1. Term frequency (TF) → how often the term appears in a doc.
2. Inverse document frequency (IDF) → how rare the term is across all docs.
3. Field length normalization → shorter fields are more relevant.

```
// GET /books/_search
{
  "query": {
    "match": {
      "title": "Great"
    }
  }
}

GET /blog_posts/_search
{
  "query": {
    "nested": {
      "path": "comments", 
      "query": {
        "bool": {
          "must": [
            { "match": { "comments.user_name": "Alice" } },
            { "range": { "comments.rating": { "gte": 4 } } }
          ]
        }
      }
    }
  }
}

GET /blog_posts/_search
{
  "query": {
    "nested": {
      "path": "comments", 
      "query": {
        "bool": {
          "must": [
            { "match": { "comments.user_name": "Alice" } },
            { "range": { "comments.rating": { "gte": 4 } } }
          ]
        }
      }
    }
  }
}


```
Leaf Queries:/
* match: Full-text search with analysis.match_phrase and match are two distinct types of queries in Elasticsearch, each serving a different purpose. The key difference lies in how they handle multiple-word search terms.&
* term: Exact value match, no analysis.
* range: Searches within a range (e.g., dates, numbers).

Compound Queries:/
* Combine multiple queries.
* Control boolean logic (must, should, must_not, filter) and scoring.
Bool Query:/
* must → contributes to scoring (documents must match).
* must_not → excludes docs.
* filter → must match but does not affect score (cache-friendly).Unlike must, the scores of these queries are ignored, which makes them faster and ideal for filtering data. This is also a logical AND.
* should → Documents should match at least one of the queries in this clause. This is equivalent to a logical OR. If no other bool clauses (must, filter) are present, at least one should clause must match.

We can also search for books with "Great" in the title that are priced less than 15 dollars:
```
// GET /books/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "title": "Great" } },
        { "range": { "price": { "lte": 15 } } },
        { "term": {
            "category.keyword": "Dessert"
          }
        }
      ]
    }
  }
}
```
Finally, we can search within our nested "reviews" field for books with an "excellent" review:
```
{
  "query": {
    "bool": {
      "must": [
        { "match": { "category": "phone" } }
      ],
      "filter": [
        { "range": { "price": { "lte": 1000 } } }
      ],
      "must_not": [
        { "term": { "in_stock": false } }
      ]
    }
  }
}
```
dis_max query:/
* The Disjunction Max Query (dis_max) is used when you want to search across multiple fields and return documents that match any of the queries—but score them based on the best matching query, not all combined.
* queries: This is a list of sub-queries that will be executed.
* tie_breaker: This optional parameter is a float between 0.0 and 1.0. It allows for a small contribution from other matching sub-queries. For instance, if a document matches two queries with scores of 5 and 4, the final score would be 5+(4
times0.3)=6.2. A tie_breaker helps to slightly boost documents that match more than one query while still prioritizing the best single match.
```
GET /products/_search
{
  "query": {
    "dis_max": {
      "queries": [
        { "match": { "title": "brown leather jacket" } },
        { "match": { "description": "brown leather jacket" } },
        { "match": { "tags": "brown leather jacket" } }
      ],
      "tie_breaker": 0.3
    }
  }
}
```
constant_score query:/
```
{
  "query": {
    "constant_score": {
      "filter": {
        "term": { "status": "active" }
      },
      "boost": 2.0
    }
  }
}
```
This returns documents where status is "active," assigns them a constant score of 1 by default, but then multiplied by the boost factor (2.0 here) so all matching documents get the same score of 2, regardless of term relevance[elastic.co docs].



#### Basic Sorting
To sort results, you can use the sort parameter in your search query. Here's a basic example that sorts books by price in ascending order:\
```
// GET /books/_search
{
  "sort": [
    { "price": "asc" },
    { "publish_date": "desc" }
  ],
  "query": {
    "match_all": {}
  }
}
```
When dealing with nested fields, you need to use a nested sort. This ensures that the sort values come from the same nested object. Here's how you might sort books by their highest review rating
```
// GET /books/_search
{
  "sort": [
    {
      "reviews.rating": {
        "order": "desc",
        "mode": "max",
        "nested": {
          "path": "reviews"
        }
      }
    }
  ],
  "query": {
    "match_all": {}
  }
}
```
This is where the magic happens:
* reviews.rating: This is the field used for sorting. It's inside a nested field called reviews.
* order: "desc": Sorts results in descending order—highest ratings first.
* mode: "max": If a book has multiple reviews, this picks the maximum rating among them.
* nested.path: "reviews": Tells Elasticsearch that reviews is a nested object, so it knows how to traverse it properl
### Pagination
From/Size Pagination
```
// GET /my_index/_search
{
  "from": 0,
  "size": 10,
  "query": {
    "match": {
      "title": "elasticsearch"
    }
  }
}
```
search_after
```
// GET /my_index/_search
{
  "size": 10,
  "query": {
    "match": {
      "title": "elasticsearch"
    }
  },
  "sort": [
    {"date": "desc"},
    {"_id": "desc"}
  ],
  "search_after": [1463538857, "654323"]
}
```
In your initial query, you don't include the search_after parameter.gives you last docs sort keys
In the example above:
* 1463538857 is a timestamp (the date field's value for the last document in the previous page).
* "654323" is the _id of the last document in the previous page.
based on date key if any value is updated to new value. we will see them again in next page.(disadv)

#### Cursors
A Point-in-Time in Elasticsearch is like taking a consistent snapshot of the index at a specific moment.\
A PIT “freezes” the view of the index only for the client that is using that PIT ID.\
we create PIT index every user requests to see data.Index is created for individual users. One user can see old data and one user can see new data.\
📘 Example with PIT
Step 1: Open PIT
```
POST /my-index/_pit?keep_alive=1m
```
Response
```
{
  "id": "Xp9hQ1ABC12345xyz..."   // PIT ID
}
```
This id represents a frozen snapshot of the index.

Step 2: Fetch Page 1
```
POST /_search
{
  "size": 3,
  "pit": {
    "id": "Xp9hQ1ABC12345xyz...",
    "keep_alive": "1m"
  },
  "sort": [{ "created_at": "asc" }, { "_id": "asc" }]
}
```
Results: [Doc1, Doc2, Doc3]
Store the search_after cursor from last doc.
Step 3: Fetch Page 2 (still using PIT)
```
POST /_search
{
  "size": 3,
  "pit": {
    "id": "Xp9hQ1ABC12345xyz...",
    "keep_alive": "1m"
  },
  "search_after": ["2024-01-03", "Doc3"],
  "sort": [{ "created_at": "asc" }, { "_id": "asc" }]
}
```
Close the PIT when done:
```
// DELETE /_pit
{
  "id" : "46To..."
}
```
