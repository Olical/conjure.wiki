# Files to Convert to nfnl                                                           
                                                                                       
Last update: *08/31/2024*                                                            
                                                                                       
This project is to convert the Conjure source and test files from using
[Aniseed](https://github.com/Olical/aniseed) (legacy) to
[nfnl](https://github.com/Olical/nfnl). New tests will use
[busted](https://lunarmodules.github.io/busted/).

See the [nfnl Conversion Guide](https://github.com/Olical/conjure/wiki/nfnl-Conversion-Guide).
                
| Item        |                                   |
| :----       | :----                             |
| Repo        | https://github.com/Olical/conjure |
| Branch      | nfnl-migration                    |
| Source      | Number of files: 66<br>Number converted: 41; *PR #601: 6|
| Legacy test | Number of files: 20<br>Number converted: 12; *PR #601: 2|
| Busted test | Number of files: 17; *PR #601: 2|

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
- [ ] client/common-lisp/swank.fnl *PR #601*
- [ ] client/fennel/aniseed.fnl
- [x] client/fennel/stdio.fnl
- [x] client/guile/nrepl.fnl
- [ ] client/guile/socket.fnl
- [x] client/hy/stdio.fnl
- [ ] client/janet/netrepl.fnl
- [x] client/janet/stdio.fnl
- [x] client/julia/stdio.fnl
- [ ] client/lua/neovim.fnl
- [x] client/python/stdio.fnl
- [x] client/racket/stdio.fnl
- [ ] client/rust/evcxr.fnl
- [x] client/scheme/stdio.fnl
- [x] client/snd-s7/stdio.fnl
- [x] client/sql/stdio.fnl
- [x] client.fnl
- [x] config.fnl
- [ ] dynamic.fnl *PR #601*
- [ ] editor.fnl *PR #601*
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
- [x] remote/stdio.fnl
- [ ] remote/stdio2.fnl *PR #601*
- [ ] remote/swank.fnl *PR #601*
- [x] remote/transport/base64.fnl
- [x] remote/transport/bencode/impl.fnl *NOTE: Doesn't use Aniseed.*
- [x] remote/transport/bencode/init.fnl
- [ ] remote/transport/elisp.fnl
- [ ] remote/transport/netrepl.fnl
- [ ] remote/transport/swank.fnl *PR #601*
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
- [ ] dynamic-test.fnl *PR #601*
- [x] extract-test.fnl
- [x] fs-test.fnl
- [x] linked-list-test.fnl
- [x] process-test.fnl
- [x] promise-test.fnl
- [x] remote/stdio-test.fnl
- [ ] remote/stdio2-test.fnl *PR #601*
- [x] remote/transport/base64-test.fnl
- [x] remote/transport/bencode-test.fnl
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
- config_spec.fnl
- dynamic_spec.fnl *PR #601*
- extract_spec.fnl
- fs_spec.fnl
- linked-list_spec.fnl
- process_spec.fnl
- promise_spec.fnl
- remote/stdio_spec.fnl
- remote/stdio2_spec.fnl *PR #601*
- remote/transport/base64_spec.fnl
- remote/transport/bencode_spec.fnl
- school_spec.fnl
- stack_spec.fnl
- text_spec.fnl
- util.fnl *Replaces legacy-aniseed-tests/fnl/conjure/test/buffer.fnl*
- util_spec.fnl
- uuid_spec.fnl