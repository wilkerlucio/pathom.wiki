Hello, before we begin, if you want to understand how the pathom internals come from, check my article on the subject. But if you just want to start writing your Om.next parser, you are in the right place! Let's get this code session started with a hello world parser with pathom:

```clojure
(ns pathom-docs.hello-pathom
  (:require [com.wsscode.pathom.core :as p]))

; this is our first reader
; a Clojure map represents a reader that will dispatch from the om dispatch key to the map key
(def computed
  ; here we define that for the dispatch-key :hello we are going to return "World"
  {:hello (fn [env] "World")})

(def parser
  ; initialize a pathom parser
  (p/parser {}))

; call the parser, we set the reader function
(parser {::p/reader computed} [:hello])
; => {:hello "World"}
```

Next let's do a bit more and see how to use [[entities|Entities]] to load data and define relationships:

```clojure
(ns pathom-docs.hello-entities
  (:require [com.wsscode.pathom.core :as p]))

; define some data of plant families
(def families
  {:sativa #:family{:name    "Sativa"
                    :members [:sd]}
   :hybrid #:family{:name    "Hybrid"
                    :members [:bd :gsc :ok]}
   :indica #:family{:name    "Indica"
                    :members [:bbk :gp]}})

; plants data
(def plants
  {:bd  #:plant{:name "Blue Dream" :family-id :hybrid}
   :sd #:plant{:name "Sour Diesel" :family-id :sativa}
   :gsc #:plant{:name "Girl Scout Cookies" :family-id :hybrid}
   :bbk #:plant{:name "Blueberry Kush" :family-id :indica}
   :ok #:plant{:name "OG Kush" :family-id :hybrid}
   :gp #:plant{:name "Granddaddy Purple" :family-id :indica}})

; helper to illustrate what would be a function to your database or
; service, it's a good practice to send the entire enviroment, in this
; case we are getting the db, but having the entire env is often empowering
(defn plants-by-ids [{::keys [db]} ids]
  (map (get @db :plants) ids))

(def computed
  ; example of a global attribute, a random a random plant from our
  ; "database" that can be fetched at anytime
  {:plants/random
   ; pretend the db is your datomic database, or your postgres connection
   ; anything that would enable you to reach the data
   (fn [{::keys [db] :as env}]
     ; take a hand of the entity we want to be the current node
     (let [plant (rand-nth (-> @db :plants vals vec))]
       ; to parse the sub-query with the entity we use the join function
       (p/join plant env)))

   ; example when you want to do go down the parser with a list of things
   ; very much like the single one, but using join-seq instead
   :plants/popular
   (fn [env]
     ; since we decided to get the env in the plants-by-ids the argument
     ; passing is a brease
     (p/join-seq env (plants-by-ids env [:bd :sd :gsc :ok :gp])))

   ; an example of relashionship, extract the family according to the :plant/family
   ; on the plant entity
   :plant/family
   (fn [{::keys [db] :as env}]
     ; the p/entity-attr! will try to get the :plant/family from current entity
     ; if it's not there it will make a query for it using the same parser. If
     ; it can't be got it will trigger an exception with the issue details, making
     ; easier to identify the problem
     (let [family-id (p/entity-attr! env :plant/family-id)]
       (p/join (some-> @db :families (get family-id)) env)))

   ; example of making a computed property, this will get the number of
   ; plants in the current family
   :family/members-count
   (fn [env]
     ; just give a count on members, and again, will raise exception if
     ; :family/members fails to be reached
     (count (p/entity-attr! env :family/members)))})

(def parser
  ; This time we are using the env-plugin to initialize the environment, this is good
  ; to set the defaults for your parser to be called. Also we are attaching the built-in
  ; reader map-reader on the game, so it will read the keys from the entity map. Check
  ; Entity page for more information.
  (p/parser {::p/plugins [(p/env-plugin {::p/reader [p/map-reader computed]})]}))

; call the parser, create and send our atom database
(parser {::db (atom {:plants   plants
                     :families families})}
        [{:plants/popular [:plant/name {:plant/family [:family/name
                                                       :family/members-count]}]}
         ; feeling lucky today?
         {:plants/random [:plant/name]}])
; =>
; #:plants{:popular [#:plant{:name "Blue Dream", :family #:family{:name "Hybrid", :members-count 3}}
;                    #:plant{:name "Sour Diesel", :family #:family{:name "Sativa", :members-count 1}}
;                    #:plant{:name "Girl Scout Cookies", :family #:family{:name "Hybrid", :members-count 3}}
;                    #:plant{:name "OG Kush", :family #:family{:name "Hybrid", :members-count 3}}
;                    #:plant{:name "Granddaddy Purple", :family #:family{:name "Indica", :members-count 2}}],
;          :random #:plant{:name "OG Kush"}}
```