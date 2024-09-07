# Files to Convert to nfnl                                                           
                                                                                       
Last update: *09/07/2024*                                                            

**This work was merged into the `nfnl-migration` branch and renamed to the `main` branch. See [Discussion #605](https://github.com/Olical/conjure/discussions/605).**

This project is to convert the Conjure source and test files from using
[Aniseed](https://github.com/Olical/aniseed) (legacy) to
[nfnl](https://github.com/Olical/nfnl). New tests will use
[busted](https://lunarmodules.github.io/busted/).

See the [nfnl Conversion Guide](https://github.com/Olical/conjure/wiki/nfnl-Conversion-Guide).
                
| Item        |                                   |
| :----       | :----                             |
| Repo        | https://github.com/Olical/conjure |
| Branch      | nfnl-migration                    |
| Source      | Number of files: 66<br>Number converted: 66|
| Legacy test | Number of files: 20<br>Number converted: 20|
| Busted test | Number of files: 24|

Files are under the `fnl/conjure/` directory.

- [x] bridge.fnl
- [x] buffer.fnl
- [x] client/clojure/nrepl/action.fnl
- [x] client/clojure/nrepl/auto-repl.fnl
- [x] client/clojure/nrepl/debugger.fnl
- [x] client/clojure/nrepl/init.fnl
- [x] client/clojure/nrepl/parse.fnl
- [x] client/clojure/nrepl/server.fnl
- [x] client/clojure/nrepl/state.fnl
- [x] client/clojure/nrepl/ui.fnl
- [x] client/common-lisp/swank.fnl
- [x] client/fennel/aniseed.fnl
- [x] client/fennel/stdio.fnl
- [x] client/guile/nrepl.fnl
- [x] client/guile/socket.fnl
- [x] client/hy/stdio.fnl
- [x] client/janet/netrepl.fnl
- [x] client/janet/stdio.fnl
- [x] client/julia/stdio.fnl
- [x] client/lua/neovim.fnl
- [x] client/python/stdio.fnl
- [x] client/racket/stdio.fnl
- [x] client/rust/evcxr.fnl
- [x] client/scheme/stdio.fnl
- [x] client/snd-s7/stdio.fnl
- [x] client/sql/stdio.fnl
- [x] client.fnl
- [x] config.fnl
- [x] dynamic.fnl
- [x] editor.fnl
- [x] eval.fnl
- [x] event.fnl
- [x] extract/searchpair.fnl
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
- [x] remote/netrepl.fnl
- [x] remote/nrepl.fnl
- [x] remote/socket.fnl
- [x] remote/stdio-rt.fnl
- [x] remote/stdio.fnl
- [x] remote/stdio2.fnl
- [x] remote/swank.fnl
- [x] remote/transport/base64.fnl
- [x] remote/transport/bencode/impl.fnl *NOTE: Doesn't use Aniseed.*
- [x] remote/transport/bencode/init.fnl
- [x] remote/transport/elisp.fnl
- [x] remote/transport/netrepl.fnl
- [x] remote/transport/swank.fnl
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

- [x] client/clojure/nrepl/action-test.fnl
- [x] client/clojure/nrepl/auto-repl-test.fnl
- [x] client/clojure/nrepl/init-test.fnl
- [x] client/fennel/aniseed-test.fnl
- [x] dynamic-test.fnl
- [x] extract-test.fnl
- [x] fs-test.fnl
- [x] linked-list-test.fnl
- [x] process-test.fnl
- [x] promise-test.fnl
- [x] remote/stdio-test.fnl
- [x] remote/stdio2-test.fnl
- [x] remote/transport/base64-test.fnl
- [x] remote/transport/bencode-test.fnl
- [x] remote/transport/elisp-test.fnl
- [x] remote/transport/netrepl-test.fnl
- [x] school-test.fnl
- [x] stack-test.fnl
- [x] test/buffer.fnl *See conjure-spec/util.fnl*
- [x] text-test.fnl

## New Busted/Luassert Test Files

Files are under the `fnl/conjure-spec/` directory.

- bridge_spec.fnl
- client/clojure/nrepl/action_spec.fnl
- client/clojure/nrepl/auto-repl_spec.fnl
- client/clojure/nrepl/init_spec.fnl
- client_spec.fnl
- config_spec.fnl
- dynamic_spec.fnl
- extract_spec.fnl
- fs_spec.fnl
- linked-list_spec.fnl
- process_spec.fnl
- promise_spec.fnl
- remote/stdio_spec.fnl
- remote/stdio2_spec.fnl
- remote/transport/base64_spec.fnl
- remote/transport/bencode_spec.fnl
- remote/transport/elisp_spec.fnl
- remote/transport/netrepl_spec.fnl
- school_spec.fnl
- stack_spec.fnl
- text_spec.fnl
- util.fnl *Replaces legacy-aniseed-tests/fnl/conjure/test/buffer.fnl*
- util_spec.fnl
- uuid_spec.fnl