# Smart Document Search Engine

A C++ command-line demo of keyword retrieval with a five-entry LRU cache and three request limiters. Each nonempty line in documents.txt is a separate document.

## Run with GCC

```sh
g++ -std=c++17 -Wall -Wextra main.cpp -o search
./search
```

Enter `token bucket` twice to see a cache miss followed by a hit. Try four rapid queries to reach the three-request limit. Enter `next` to advance through token bucket, leaky bucket and fixed window. Enter `exit` in normal search mode to quit.

Each allowed query first checks the exact query string in the cache. On a miss the search splits ASCII text into lowercase words and looks up the posting list for each distinct term. The document matching the most distinct terms wins. Ties depend on iteration order. This is lexical search with no embedding or generation step.

The index and cache live in memory. The demo simulates one user. The included documents.txt contains sample data for the demo.
