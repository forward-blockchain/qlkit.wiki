A "query" item in qlkit is always a vector containing a keyword: 

```
[:person/name]
```

A data-aware component defines a collection of queries, which will look as follows:

```
[[:person/name] [:person/age] [:person/address]]
```

Note that in OmNext, query items are (optionally) naked keyword symbols, so such a query could be written as `[:person/name :person/age :person/address]`, but this is NOT permitted in qlkit, the query items MUST be in a vector. This is necessary because qlkit (unlike OmNext) does not implement a separate ast query syntax for parsing- The base query syntax essentially is already in the form of an ast.

A query item can also have parameters and children- Note how this looks exactly the same as the qlkit HTML syntax:

```
[:persons/search {:name-prefix "smit"} [:person/name] [:person/age]]
```

As with the HMTL syntax, the query syntax also supports sequence expansion, making this equivalent to the previous query item:

```
[:persons/search {:name-prefix "smit"} (list [:person/name] [:person/age])]
```

This feature is used for importing query dependencies of child components, making a syntax like the following possible:

```
[:persons/search {:name-prefix "smit"} (ql/get-query PersonRow)]
```

In qlkit, mutation query items are keywords, just as read query items, but they must end in an exclamation mark, such as `:example/set-number!` (This differs from OmNext, where mutations must be symbols instead of keywords)

## The `qlkit.qlkit/component` Macro

New user-defined components are declared with the `component` macro. It differs from `OmNext/defui` in the following ways:

1. State and query initializations are done by declaring data structures using the `state` and `query-coll` identifiers (OmNext differs by requiring the user to provide _functions_, not _structures_)
1. Component functions are not given a copy of the `this` parameter, as it is usually not needed in qlkit. (In the rare cases where the `this` parameter is needed it can still be accessed via `qlkit.qlkit/*this*`)
1. The `update-state!` and `transact!` functions in qlkit are always assumed to refer to the current component (which is why the `this` parameter is typically not needed.)

## Parsers in qlkit

Qlkit supports `read` and `mutate` parsers, just like OmNext. However, unlike with OmNext, the `read` parsers always return a value (as opposed to OmNext, where they return a `:remote`/`:action`/`:value` map) and the `mutate` parsers are assumed to perform a side effect without a meaningful return value. If a parser has a remote component (i.e. it needs to query the server or needs to interact with a blockchain) this is NOT done through the `read`/`mutate` parsers, but is instead done via an additional parser called the `remote` parser.

When a parser is called in qlkit it does not receive params or a dispatch key, as in OmNext: Instead, it just receives a copy of the query that triggered the parser- Note that this query will always be normalized in the form `[:my/key {:some :params} :child1 :child2]` so it's easy to extract the dispatch-key via `(first query`) or the params via `(second query)` or extract the children via `(drop 2 query)`.

The return value for a `remote` parser should be the remote query, which may or may not be different than the local query. (This differs from OmNext where the `:remote` declaration may simply be set to `true` instead of a full query, which causes OmNext to default to the local query) The usual appropriate design pattern is to make remote queries as simple as possible, so the remote parsers should be written to remove extraneous nodes from the query and strip it down as small as possible (usually by calling additional `remote` parsers that also simplify children in the larger query)

Note that a `remote` parser has the option of returning >1 query items, which is sometimes necessary for eliding branch nodes from the query. This is accomplished by returning a sequence (which will be spliced into the parent query, exactly as expected from our earlier discussion of the query syntax.)

The last synchronous parser type is the `sync` parser, which is called when a result is returned by the asynchronous parsers (such as when a server result has been received or a blockchain query has completed). The job a `sync` parser is to update the local state atom to reflect data received from the server/blockchain. Note that all `read` queries with a `remote` declaration MUST have a `sync` declaration (i.e. if you ask for data from the server you must explain what to do when that data is received) or an exception is thrown, but `mutate` queries with `remote` declarations do not need to have a `sync` parser (but are still permitted to optionally provide one).

IMPORTANT: It is usually a bad design to have a `sync` parser for a remote mutation- Instead, simply bundle the remote mutation with a read to synchronize the local state, such as `(transact! [[example/set-number! 22] [example/number]])`- These will both be sent to the server/asyncparser at the same time and can be handled efficiently. The sole exception for this is if the local app had to declare a tempid for a record, which needs to be linked with the permanent ID after the mutation has completed: In that case, a `sync` parser for a mutation is appropriate.
