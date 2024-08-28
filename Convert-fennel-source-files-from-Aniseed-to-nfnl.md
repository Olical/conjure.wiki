# Files to Convert to nfnl                                                           
                                                                                       
Last update: *08/27/2024*                                                            
                                                                                       
This project is to convert the Conjure source and test files from using
[Aniseed](https://github.com/Olical/aniseed) (legacy) to
[nfnl](https://github.com/Olical/nfnl). New tests will use
[busted](https://lunarmodules.github.io/busted/).

See the [nfnl Conversion Guide](https://github.com/Olical/conjure/wiki/nfnl-Conversion-Guide).
                
| Item        |                                   |
| :----       | :----                             |
| Repo        | https://github.com/Olical/conjure |
| Branch      | nfnl-migration                    |
| Source      | Number of files: 66<br>Number converted: 28; *PR #600: 7)|
| Legacy test | Number of files: 20<br>Number converted: 9|
| Busted test | Number of files: 12|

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
- [ ] client/guile/nrepl.fnl *PR #600*
- [ ] client/guile/socket.fnl
- [ ] client/hy/stdio.fnl *PR #600*
- [ ] client/janet/netrepl.fnl
- [ ] client/janet/stdio.fnl *PR #600*
- [ ] client/julia/stdio.fnl *PR #600*
- [ ] client/lua/neovim.fnl
- [ ] client/python/stdio.fnl *PR #600*
- [x] client/racket/stdio.fnl
- [ ] client/rust/evcxr.fnl
- [ ] client/scheme/stdio.fnl *PR #600*
- [ ] client/snd-s7/stdio.fnl *PR #600*
- [x] client/sql/stdio.fnl
- [x] client.fnl
- [ ] config.fnl
- [ ] dynamic.fnl
- [ ] editor.fnl
- [x] eval.fnl
- [x] event.fnl
- [ ] extract/searchpair.fnl
- [x] extract.fnl
- [x] fs.fnl
- [x] hook.fnl
- [x] inline.fnl
- [x] linked-list.fnl
- [x] log.fnl
- [x] macros.fnl
- [x] main.fnl
- [x] mapping.fnl
- [x] net.fnl
- [x] process.fnl
- [x] promise.fnl
- [ ] remote/netrepl.fnl
- [ ] remote/nrepl.fnl
- [ ] remote/socket.fnl
- [x] remote/stdio-rt.fnl
- [ ] remote/stdio.fnl
- [ ] remote/stdio2.fnl
- [ ] remote/swank.fnl
- [ ] remote/transport/base64.fnl
- [ ] remote/transport/bencode/impl.fnl
- [ ] remote/transport/bencode/init.fnl
- [ ] remote/transport/elisp.fnl
- [ ] remote/transport/netrepl.fnl
- [ ] remote/transport/swank.fnl
- [x] school.fnl
- [x] sponsors.fnl *NOTE: Doesn't use Aniseed.*
- [x] stack.fnl
- [x] text.fnl
- [x] timer.fnl
- [x] tree-sitter.fnl
- [x] util.fnl
- [x] uuid.fnl

## Legacy Test Files                                         

Files are under the `legacy-aniseed-tests/fnl/conjure/` directory.

These will be converted to busted tests.

- [ ] client/clojure/nrepl/action-test.fnl
- [ ] client/clojure/nrepl/auto-repl-test.fnl
- [ ] client/clojure/nrepl/init-test.fnl
- [ ] client/fennel/aniseed-test.fnl
- [ ] dynamic-test.fnl
- [x] extract-test.fnl
- [x] fs-test.fnl
- [x] linked-list-test.fnl
- [x] process-test.fnl
- [x] promise-test.fnl
- [ ] remote/stdio-test.fnl
- [ ] remote/stdio2-test.fnl
- [ ] remote/transport/base64-test.fnl
- [ ] remote/transport/bencode-test.fnl
- [ ] remote/transport/elisp-test.fnl
- [ ] remote/transport/netrepl-test.fnl
- [x] school-test.fnl
- [x] stack-test.fnl
- [x] test/buffer.fnl *See conjure-spec/util.fnl*
- [x] text-test.fnl

## New Busted/Luassert Test Files

Files are under the `fnl/conjure-spec/` directory.

- bridge_spec.fnl
- client_spec.fnl
- extract_spec.fnl
- fs_spec.fnl
- linked-list_spec.fnl
- process_spec.fnl
- promise_spec.fnl
- school_spec.fnl
- text_spec.fnl
- stack_spec.fnl
- util.fnl *Replaces legacy-aniseed-tests/fnl/conjure/test/buffer.fnl*
- util_spec.fnl
- uuid_spec.fnl