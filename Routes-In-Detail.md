Compojure 에서의 라우트는 다음과 같은 모습이다.:

```clojure
(GET "/user/:id" [id]
  (str "<h1>Hello user " id "</h1>"))
```

라우트는 [[Ring handler](https://github.com/ring-clojure/ring/wiki/Concepts#handlers)] 함수를 반환한다. 라우트의 문법에도 불구하고, 거기에는 마법 같은 것이 없다. 라우트는 단지 HTTP 요청을 처리하는 함수를 정의하는 간결한 방법을 제공한다.

### Matching the HTTP method

그 문법을 풀어보자. 첫 번째 심볼은 다음과 같다.:

`GET`

이것은 매크로 Compojure 가 제공하는 몇 가지 라우트 매크로 중 하나이다. 이 매크로는 HTTP 요청 방법을 테스트하며, 그 방법이 "GET"가 아니면 함수는 nil 을 반환한다.

당신이 사용할 수 있는 다른 매크로에는 `POST`, `PUT`, `DELETE`, `OPTIONS`, `PATCH` 그리고 `HEAD` 가 있다. 어떤 HTTP method 라도 매치할 수 있게 하려면, `ANY` 매크로를 써라.

### Matching the URI

The first argument to the macro is the URI of the route:

```clojure
"/user/:id"
```

This is a string that uses the routing syntax defined by [Clout](https://github.com/weavejester/clout). It has a lot in common with the routing syntax used in Ruby on Rails and Sinatra.

It matches against the URI of the request. The `:id` part will match any sub-path up to the next "/" or ".", and puts the results in the "id" parameter.

If we wanted to be more specific, we could also define a custom regular expression for this parameter:

```clojure
["/user/:id", :id #"[0-9]+"]
```

Or use inline regular expressions surrounded by braces (introduced in Compojure 1.3.0):

```clojure
"/user/:id{[0-9]+}"
```

Like the HTTP method, if the URI does not match the defined path, the route function will return nil.

### Destructuring the request

After the HTTP method and the URI have been matched the second argument to the macro provides a way of retrieving information from the request map. This can either be a vector of parameters you want, or a full Clojure destructuring form.

```clojure
[id]
```

In other words, the above syntax binds the symbol `id` to the “id” parameter in the request map, which in this case was populated by the [Clout](https://github.com/weavejester/clout) route string (the `:id` in the URI from the previous section). We could also use a standard Clojure destructuring form:

```clojure
{{id :id} :params}
```

This provides more control, but is less succinct than the vector syntax.

Note that you can always capture the request map like so:

```clojure
(GET "/" request (str request))
```

This will return your request map as a string as the response.

See [[Destructuring Syntax part|Destructuring-Syntax]] for detailed description.

### Returning a response

Once the HTTP request has been matched and destructured, the rest of the route is encased in an implicit do block, so that it behaves like normal functions:

```clojure
(str "<h1>Hello user " id "</h1>")
```

The return value is treated intelligently. In this case a string is returned, so it’s turned into a standard response:

```clojure
{:status 200
 :headers {"Content-Type" "text/html; charset=utf-8"}
 :body "<h1>Hello user 1</h1>"}
```

The [compojure.response/Renderable](https://weavejester.github.io/compojure/compojure.response.html) protocol deals with turning a response of an arbitrary type (String, map, File, etc) into a suitable response. It can be overridden to provide custom rendering of your own types.

### Combining routes

Compojure uses the [compojure.core/routes](https://weavejester.github.io/compojure/compojure.core.html#var-routes) function to combine routes. Each route is attempted in order, until a route is found that returns a non-nil response to the request.

```clojure
(def my-routes
  (routes
   (GET "/foo" [] "Hello Foo")
   (GET "/bar" [] "Hello Bar")))
```

Because this is a common pattern, Compojure also provides a `defroutes` macro:

```clojure
(defroutes my-routes
  (GET "/foo" [] "Hello Foo")
  (GET "/bar" [] "Hello Bar"))
```
