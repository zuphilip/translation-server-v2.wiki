## Pretty print with nodejs

Add simply
```
 | xargs -0 node -e "console.log(JSON.stringify(JSON.parse(process.argv[1]), null, 2))"
```

Source https://coderwall.com/p/z3efga/pretty-print-json-from-command-line-with-nodejs

## Examples

```
curl -d '{ "query": "https://www.wikidata.org/wiki/Q33415777" }' -H 'Content-Type: application/json' http://127.0.0.1:1969/search | xargs -0 node -e "console.log(JSON.stringify(JSON.parse(process.argv[1]), null, 2))"
```