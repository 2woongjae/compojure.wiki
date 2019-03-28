Compojure 를 시작하는 가장 간단한 방법은 표준 Clojure 빌드 툴인 [[Leiningen|http://github.com/technomancy/leiningen]]을 사용하는 것이다. 아직 없다면, Leiningen 을 다운로드하고 설치하라. 다음 설명들이 효과가 있으려면, Leiningen 2.0.0 이상이 필요할 것이다.

Next, create a new project using the "compojure" template:
그런 다음, "compojure" 템플릿을 사용하여 새 프로젝트를 생성하라.

```bash
lein new compojure hello-world
```

이것은 최소한의 웹 애플리케이션을 가지는 기본적인 프로젝트 골격을 만들 것이다.

이제 프로젝트 디렉터리로 변경하고, Leiningen 을 사용하여 개발 서버를 시작할 수 있다.

```bash
cd hello-world
lein ring server-headless
```

The dev server will start up on port 3000. If you make a change to one of the source files, it will automatically reload it for you.

You can also create a runnable jar file of your web application:

    lein ring uberjar

copy the resulting standalone jar to wherever you like, and run it in the usual way:

    java -jar path/to/hello-world-0.1.0-standalone.jar
