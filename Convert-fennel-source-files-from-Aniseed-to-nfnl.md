# Files to Convert to nfnl                                                           
                                                                                       
Last update: *08/19/2024*                                                            
                                                                                       
This project is to convert the Conjure source and test files from using
[Aniseed](https://github.com/Olical/aniseed) (legacy) to
[nfnl](https://github.com/Olical/nfnl). New tests will use
[busted](https://lunarmodules.github.io/busted/).

See the [nfnl Conversion Guide](https://github.com/Olical/conjure/wiki/nfnl-Conversion-Guide).
                
| Item        |                                   |
| :----       | :----                             |
| Repo        | https://github.com/Olical/conjure |
| Branch      | nfnl-migration                    |
| Source      | Number of files: 66<br>Number converted: 8;  *PR #597: +4*|
| Legacy test | Number of files: 20<br>Number converted: 3;  *PR #597: +2*|
| Busted test | Number of files: 5;  *PR #597: +2*|

Files are under the `fnl/conjure/` directory.

- [x] bridge.fnl
- [x] buffer.fnl
- [ ] client/clojure/nrepl/action.fnl
- [ ] client/clojure/nrepl/auto-repl.fnl
- [ ] client/clojure/nrepl/debugger.fnl
- [ ] client/clojure/nrepl/init.fnl
- [ ] client/clojure/nrepl/parse.fnl
- [ ] client/clojure/nrepl/server.fnl
- [ ] client/clojure/nrepl/state.fnl
- [ ] client/clojure/nrepl/ui.fnl
- [ ] client/common-lisp/swank.fnl
- [ ] client/fennel/aniseed.fnl
- [ ] client/fennel/stdio.fnl
- [ ] client/guile/nrepl.fnl
- [ ] client/guile/socket.fnl
- [ ] client/hy/stdio.fnl
- [ ] client/janet/netrepl.fnl
- [ ] client/janet/stdio.fnl
- [ ] client/julia/stdio.fnl
- [ ] client/lua/neovim.fnl
- [ ] client/python/stdio.fnl
- [ ] client/racket/stdio.fnl
- [ ] client/rust/evcxr.fnl
- [ ] client/scheme/stdio.fnl
- [ ] client/snd-s7/stdio.fnl
- [ ] client/sql/stdio.fnl
- [x] client.fnl
- [ ] config.fnl
- [ ] dynamic.fnl
- [ ] editor.fnl
- [ ] eval.fnl
- [x] event.fnl
- [ ] extract/searchpair.fnl
- [x] extract.fnl
- [x] fs.fnl
- [ ] hook.fnl
- [ ] inline.fnl
- [ ] linked-list.fnl
- [ ] log.fnl
- [ ] macros.fnl
- [ ] main.fnl
- [ ] mapping.fnl
- [ ] net.fnl
- [ ] process.fnl
- [ ] promise.fnl
- [ ] remote/netrepl.fnl
- [ ] remote/nrepl.fnl
- [ ] remote/socket.fnl
- [ ] remote/stdio-rt.fnl
- [ ] remote/stdio.fnl
- [ ] remote/stdio2.fnl
- [ ] remote/swank.fnl
- [ ] remote/transport/base64.fnl
- [ ] remote/transport/bencode/impl.fnl
- [ ] remote/transport/bencode/init.fnl
- [ ] remote/transport/elisp.fnl
- [ ] remote/transport/netrepl.fnl
- [ ] remote/transport/swank.fnl
- [ ] school.fnl
- [x] sponsors.fnl *NOTE: Doesn't use Aniseed.*
- [ ] stack.fnl *PR #597*
- [ ] text.fnl *PR #597*
- [ ] timer.fnl *PR #597*
- [ ] tree-sitter.fnl *PR #597*
- [x] util.fnl
- [x] uuid.fnl

## Legacy Test Files                                         

Files are under the `legacy-aniseed-tests/fnl/conjure/` directory.

These will have new test created instead of being converted.

- [ ] client/clojure/nrepl/action-test.fnl
- [ ] client/clojure/nrepl/auto-repl-test.fnl
- [ ] client/clojure/nrepl/init-test.fnl
- [ ] client/fennel/aniseed-test.fnl
- [ ] dynamic-test.fnl
- [x] extract-test.fnl
- [x] fs-test.fnl
- [ ] linked-list-test.fnl
- [ ] process-test.fnl
- [ ] promise-test.fnl
- [ ] remote/stdio-test.fnl
- [ ] remote/stdio2-test.fnl
- [ ] remote/transport/base64-test.fnl
- [ ] remote/transport/bencode-test.fnl
- [ ] remote/transport/elisp-test.fnl
- [ ] remote/transport/netrepl-test.fnl
- [ ] school-test.fnl
- [ ] stack-test.fnl *PR #597*
-  ☒ test/buffer.fnl *Note: merged into fnl/conjure-spec/extract_spec.fnl*
- [ ] text-test.fnl *PR #597*

## New Busted/Luassert Test Files

Files are under the `fnl/conjure-spec/` directory.

- bridge_spec.fnl
- extract_spec.fnl
- fs_spec.fnl
- text_spec.fnl *PR #597*
- stack_spec.fnl *PR #597*
- util_spec.fnl
- uuid_spec.fnl