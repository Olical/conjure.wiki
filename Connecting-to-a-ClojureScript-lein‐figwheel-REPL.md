Although [lein-figwheel](https://github.com/bhauman/lein-figwheel) has been superseded by [figwheel.main](https://figwheel.org/) ([connection guide for figwheel-main](https://gist.github.com/pyrmont/73d10c74d14f26772fd276c38ee3490d)) there's still a lot of the former out there in the wild. Make sure your existing configuration specifies an `:nrepl-port` option in your `project.clj` like so:

```clojure
  :figwheel {:css-dirs ["resources/public/css"]
             :nrepl-port 37055}
```

Next, check your build ID, normally found in your figwheel REPL when running `lein figwheel` like so:

```
my-build-id:cljs.user=> 
```

Or in your `project.clj` under `:cljsbuild -> :builds -> [build number] -> :build`. Once you have your build ID you should connect Conjure to the nREPL port you picked and then "piggieback" into the build.

```viml
:ConjureConnect 37055
:ConjurePiggieback (figwheel-sidecar.repl-api/repl-env "my-build-id")
```

You can enhance this further with things like [autocommands](https://github.com/Olical/conjure/wiki/Quick-start:-ClojureScript-(shadow-cljs)#connect-and-select) and [multiple client states](https://github.com/Olical/conjure/wiki/Multiple-connections-with-ConjureClientState) to allow automatic switching between your JVM Clojure backend REPL and your ClojureScript frontend REPL as you navigate your projects files.