QA text here

# Rendering

# What is Autoparameterization?
When a qlkit component generates a transaction, the transaction needs to somehow know about the precise identity of the component it originated from: After all, there may be many similar components appearing on a web page. The traditional way to handle this in most web development frameworks is to have a component track its own identity and pass this as an argument for any transaction that is generated.

This approach goes against the philosophy of graph query languages: A query term in a branch of a larger graph query tree should not need to "know" about the full tree. Ideally, it should be entirely insulated from the context in which it exists. Qlkit's autoparamaterization is a mechanism for decorating the _output_ of a component to be tagged with the larger context it exist within. And, by design, qlkit components have only one way to output information: Via transactions.

Here are the steps of the autoparameterization process:

## Step 1: Read Parsers Add Environment Information

In a read parser, before executing child parsers, a parser may add information to the environment. For instance, a read parser for a widget list may look as follows:

```clojure
(defmethod read :widgetlist
   [query-term env _]
   (for [id widget-ids]
        (parse-children query-term (assoc env :widget-id id))))
```

This widget list simply iterates over a list of widget ids and invokes the parser against it's child query terms, once for every widget id in its list; as it does so, it attaches each widget id to the environment before parsing the child query terms.

The child query for `:widget` can now pull info out of the environmental variable to help it fetch the right data:

```clojure
(defmethod read :widget
   [query-term {:keys [widget-id] :as env} _]
   (get-widget-stuff widget-id))
```

## Step 2: Components Generate Transactions

For each widget shown in the app, there will be a Widget component, something like this:

```clojure
(defcomponent Widget
  (query [[:name]])
  (render [{:keys [name] :as atts} state]
    [:div "Name:" 
          name
          [:button {:label "Frombulate"
                    :on-click (fn []
                                (transact! [:frombulate!]))]]))
```

Through the magic of autoparamaterization, the environmental variables that we used during parsing are invisibly attached to the runtime components as they are created. This will come into play next, when we generate a transaction.

In the code sample above, we can see a button that can be clicked to frombulate the widget. If the user clicks this button, a qlkit transaction is triggered that reads `[:frombulate!]`.

## Step 3: Transactions are Decorated With Parameters

Qlkit will take the `[:frombulate!]` transaction, which is a _component-local transaction_ and automatically convert it to a _global transaction_, which includes its parents in the UI tree and all environmental variables that were referenced during parsing- In our example, this means the query term is converted to `[:widgetlist {widget-id 42} [:frombulate!]]`

Knowing the widget-id of the widget that is being frombulated is a *critical* piece of information for properly handling this mutation. Qlkit automatically attaches this to our transaction's query.

## Step 4: Parsers Handle the Appropriate Parameters

Here, again, is our original widgetlist parser that created the environmental variable:

```clojure
(defmethod read :widget
   [query-term {:keys [widget-id] :as env} _]
   (get-widget-stuff widget-id))
```

The exact same parser now also becomes responsible for handling the "parameterized" version: _Any parser that attaches an environmental variable also needs to check for that same environmental variable is passed in as a parameter_.

We therefore need to modify this parser as follows:

```clojure
(defmethod read :widgetlist
   [[_ params :as query-term] env _]
   (let [{:keys [widget-id]} params]
     (if widget-id
       [(parse-children query-term (assoc env :widget-id widget-id)]
       (for [id widget-ids]
          (parse-children query-term (assoc env :widget-id id))))))
```

We have now closed the circle: The context that was added to the query as it is parsed has now become available to  the parsers that are processing transactions that originate from components that reside in this context!