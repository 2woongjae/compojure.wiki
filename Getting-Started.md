Compojure 를 시작하는 가장 간단한 방법은 표준 Clojure 빌드 툴인 [[Leiningen|http://github.com/technomancy/leiningen]]을 사용하는 것이다. 아직 없다면, Leiningen 을 다운로드하고 설치하라. 다음 설명들이 효과가 있으려면, Leiningen 2.0.0 이상이 필요할 것이다.

그런 다음, "compojure" 템플릿을 사용하여 새 프로젝트를 생성하라.

```bash
lein new compojure hello-world
```

이것은 최소한의 웹 애플리케이션을 가지는 기본적인 프로젝트 골격을 만들 것이다.

이제 프로젝트 디렉터리로 변경하고, Leiningen 을 사용하여 개발 서버를 시작할 수 있다.

```bash
cd hello-world
# lein ring server
lein ring server-headless
```

개발 서버는 포트 3000 에서 시작할 것이다. 소스 파일 중 하나를 변경하면 서버는 자동으로 다시 로드된다.

당신은 또한 웹 애플리케이션의 실행 가능한 jar 파일을 만들 수도 있다.:

    lein ring uberjar

원하는 위치에 만들어진 standalone jar 파일을 복사하고 일반적인 방식으로 실행하라.:

    java -jar path/to/hello-world-0.1.0-standalone.jar
