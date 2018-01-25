QA text here

# Rendering

# What is Autoparameterization?
When a qlkit component generates a transaction, the transaction needs to somehow know about the precise identity of the component it originated from: After all, there may be many similar components appearing on a web page. The traditional way to handle this in most web development frameworks is to have a component track its own identity and pass this as an argument for any transaction that is generated.

This approach goes against the philosophy of graph query languages: A query term in a branch of a larger graph query tree should not need to "know" about the full tree. Ideally, it should be entirely insulated from the context in which it exists. Qlkit's autoparamaterization is a mechanism for decorating the _output_ of a component to be tagged with the larger context it exist within. And, by design, qlkit components have only one way to output information: Via transactions.

Here are the steps of the autoparameterization process:

## 1. Read Parsers Add Environment Information

In a read parser, before executing child parsers, a parser may add information to the environment. For instance, a read parser for a widget list may look as follows:

```clojure
(defmethod read :widgetlist
   [query-term env _]
   (for [widget-id widget-ids]
        (parse-children query-term (assoc env widget-id))))
```

This widget list simply iterates over a list of widget ids and invokes the parser against it's child queru terms, once for every widget id in its list; as it does so, it attaches each widget id to the environment before parsing the child query terms.


