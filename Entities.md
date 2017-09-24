## Abstract

Entities are one of the most important concepts to grasp about pathom. If you think of nodes on a graph, a node has its information and the connections with other nodes. Using this as a parallel, the `entity` in pathom is the representation of the current node value; this is where you are taking the information to navigate on the graph. The entity is usually a Clojure map, but that's not a hard constraint, you can use whatever you want to represent the current entity, just take something from where you can derive the information from (although maps/map-like things a more straightforward support).

Pathom uses a commonplace to represent the entity in the environment. By default, it sits at `::p/entity`. Having it in a common place (instead of say, having a customer entity at a `:customer` key) gives the opportunity to write generic readers to handle everyday situations (like the `map-reader` we will see later).

## Using entity

To get the entity use the `p/entity` function:

```clojure
(ns com.wsscode.pathom-docs.using-entity
  (:require [com.wsscode.pathom.core :as p]))

(defn read-attr [env]
  (let [e (p/entity env)
        k (get-in env [:ast :dispatch-key])]
    (if (contains? e k)
      (get e k)
      ::p/continue)))

(def parser
  (p/parser {::p/plugins [(p/env-plugin {::p/reader [read-attr]})]}))

(comment
  ; we send the entity using ::p/entity key on environment
  (parser {::p/entity #:character{:name "Rick" :age 60}} [:character/name :character/age :character/foobar])
  ; => #:character{:name "Rick", :age 60, :foobar :com.wsscode.pathom.core/not-found}
  )
```

When you are on a node, you probably want to retrieve data from the node. Associating `:dispatch-key -> map key` gets apparent soon. You have full access to env and entity, so be creative and fetch whatever you need.

Reading from maps matching the `:dispatch-key` to the map key is very common, so we have a helper for that, let's take a look.

## Map reader

Let's re-write our previous example, now using the `map-reader`:

```clojure
(ns com.wsscode.pathom-docs.using-entity-map-reader
  (:require [com.wsscode.pathom.core :as p]))

(def parser
  (p/parser {::p/plugins [(p/env-plugin {::p/reader [p/map-reader]})]}))

(comment
  ; we send the entity using ::p/entity key on environment
  (parser {::p/entity #:character{:name "Rick" :age 60}}
          [:character/name :character/age :character/foobar])
  ; => #:character{:name "Rick", :age 60, :foobar :com.wsscode.pathom.core/not-found}
  )
```

But our previous reader is naive about handling sequences and sub-queries, the `map-reader` isn't, as we can see in the following example:

```clojure
(ns com.wsscode.pathom-docs.using-entity-map-reader
  (:require [com.wsscode.pathom.core :as p]))

(def parser
  (p/parser {::p/plugins [(p/env-plugin {::p/reader [p/map-reader]})]}))

(comment
  ; we send the entity using ::p/entity key on environment
  (parser {::p/entity #:character{:name "Rick" :age 60
                                :family [#:character{:name "Morty" :age 14}
                                         #:character{:name "Summer" :age 17}]
                                :first-episode #:episode{:name "Pilot" :season 1 :number 1}}}
          [:character/name :character/age
           {:character/family [:character/age]}
           {:character/first-episode [:episode/name :episode/number]}])
  ; =>
  ; #:character{:name "Rick",
  ;             :age 60,
  ;             :family [#:character{:age 14} #:character{:age 17}],
  ;             :first-episode #:episode{:name "Pilot", :number 1}}
  )
```

I encourage you to check the `map-reader` implementation, it's not much longer than our previous one, and will give you a better understanding of how it runs.

## Understanding pathom joins

Now that we saw some ways to work with the current entity, it's time to see how to navigate between them. You can look at the function `p/join` as a way to set the current entity.

[GRAPH HERE]

## Requiring attributes

### Changing the entity key