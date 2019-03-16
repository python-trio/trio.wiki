This is an attempt to systematically categorize old issues and close those which are no longer relevant. Issues below #300 have been processed so far. Please check with oremanj before adding more.

* Cancellation improvements
  * https://github.com/python-trio/trio/issues/58 - eliminate quadratic behavior
  * https://github.com/python-trio/trio/issues/59 - maybe fix fail_after letting other exceptions preempt TooSlowError
  * https://github.com/python-trio/trio/issues/151 - should you be able to get KeyboardInterrupt at a shielded checkpoint?
  * https://github.com/python-trio/trio/issues/147 - graceful shutdown support
  * https://github.com/python-trio/trio/issues/44 - make it easier to tell where a Cancelled exception came from
  * https://github.com/python-trio/trio/issues/285 - optionally save the Cancelled traceback
* MultiError
  * https://github.com/python-trio/trio/issues/204 - async catch() handlers?
  * https://github.com/python-trio/trio/issues/205 - better traceback formatting for IPython
* Thread usability improvements
  * https://github.com/python-trio/trio/issues/178 - make run_sync_in_worker_thread propagate contextvars?
* Low-level event loop improvements
  * https://github.com/python-trio/trio/issues/40 - IOCP/kqueue monitor improvements
  * Windows
    * https://github.com/python-trio/trio/issues/52 - use IOCP instead of select
    * https://github.com/python-trio/trio/issues/26 - think about IOCP usability
* Missing pieces
  * that should probably go in trio
    * https://github.com/python-trio/trio/issues/174 - async stdin/out/err
    * https://github.com/python-trio/trio/issues/45 - sendfile
    * https://github.com/python-trio/trio/issues/219 - native async file I/O, where applicable
    * https://github.com/python-trio/trio/issues/242 - strategy for "nowait" and "select" operations
    * https://github.com/python-trio/trio/issues/279 - high-level interface for serving UNIX domain server sockets
  * that should probably go in external libraries (but let's hold onto the issue until an external library exists that has any plans to do it)
    * https://github.com/python-trio/trio/issues/5 - delegating work to external processes
    * https://github.com/python-trio/trio/issues/15 - more advanced debugging and introspection features
    * https://github.com/python-trio/trio/issues/173 - sleeping until a given wall clock time
    * https://github.com/python-trio/trio/issues/116 - zeromq support
    * https://github.com/python-trio/trio/issues/252 - helper library for services/daemons
* Helpers for testing/debugging
  * https://github.com/python-trio/trio/issues/15 - basic add'l debugging and introspection features
  * https://github.com/python-trio/trio/issues/77 - systematically injecting cancellations
  * https://github.com/python-trio/trio/issues/62 - should we validate that you don't do blocking I/O without a timeout?
  * https://github.com/python-trio/trio/issues/170 - more usable mock networking
  * https://github.com/python-trio/trio/issues/169 - catch ResourceWarnings and coroutine-never-awaited warnings in tests
  * https://github.com/python-trio/trio/issues/168 - add a wall-clock timeout on tests
  * https://github.com/python-trio/trio/issues/152 - enforce that all async functions yield?
  * https://github.com/python-trio/trio/issues/79 - can we make forgetting an await be an error?
  * https://github.com/python-trio/trio/issues/239 - tools for finding scheduler-dependent heisenbugs
* Things that trip lots of people up
  * https://github.com/python-trio/trio/issues/264 - cancel scopes and nurseries inside generators
* Open questions
  * relating to performance/scalability
    * https://github.com/python-trio/trio/issues/6 - should we have a "thread cache"?
    * https://github.com/python-trio/trio/issues/14 - do we need batched accept / accept_nowait?
    * https://github.com/python-trio/trio/issues/32 - weighted fair queuing or similar?
    * https://github.com/python-trio/trio/issues/54 - discussion of fairness in synchronization primitives
    * https://github.com/python-trio/trio/issues/76 - TCP_NOTSENT_LOWAT advocacy and tweaking
    * https://github.com/python-trio/trio/issues/230 - figure out a sensible default number of threads
  * relating to API breaks we're not sure whether or not we need to make
    * https://github.com/python-trio/trio/issues/53 - ParkingLot
* Possible SSL improvements
  * https://github.com/python-trio/trio/issues/198 - cancellation robustness
  * https://github.com/python-trio/trio/issues/196 - optimize framing/packetization
  * https://github.com/python-trio/trio/issues/195 - support activating TLS mid-stream in cases where the other protocol may have overread the handshake?
  * https://github.com/python-trio/trio/issues/286 - support sessions better
  * https://github.com/python-trio/trio/issues/223 - support TLS 1.3 early data
* Small odds and ends
  * https://github.com/python-trio/trio/issues/11 - validate that Trio+SSL handles IDNs correctly on 3.7+
  * https://github.com/python-trio/trio/issues/47 - should we handle instrument errors in a way that lets the instrument clean up?
  * https://github.com/python-trio/trio/issues/60 - maybe rename run_sync_in_worker_thread `cancellable` arg to be more descriptive?
  * https://github.com/python-trio/trio/issues/70 - make checkpoint() faster
  * https://github.com/python-trio/trio/issues/65 - audit what happens if you write async for/with when you should have written for/with or vice versa
  * https://github.com/python-trio/trio/issues/134 - better handling for interrupt signals - maybe support SIGTERM raising an exception, maybe make SIGINT hard-kill if it's received too many times with no response
  * https://github.com/python-trio/trio/issues/109 - use `signal.set_wakeup_fd` on POSIX too
  * https://github.com/python-trio/trio/issues/217 - decide what should happen when combining trio.Path and pathlib.Path objects
  * https://github.com/python-trio/trio/issues/280 - `getsockname()` and `getpeername()` equivalents for `Stream` and `Listener`
  * https://github.com/python-trio/trio/issues/281 - early socket options for the high-level socket interface?
  * https://github.com/python-trio/trio/issues/283 - should we try to bind v4 and v6 on the same port number if you say `open_tcp_listeners(0)`?
  * https://github.com/python-trio/trio/issues/275 - support setting source interface in `open_tcp_stream`
  * https://github.com/python-trio/trio/issues/260#issuecomment-321422675 - should we support a "forceful" socket close that sends RST?
  * https://github.com/python-trio/trio/issues/265 - handle async generator cleanup
  * https://github.com/python-trio/trio/issues/266 - support for "shared tasks"
* Documentation improvements
  * https://github.com/python-trio/trio/issues/78 - set default_role so you can write just \`foo\` rather than :meth:\`foo\`
  * https://github.com/python-trio/trio/issues/88 - document functools.partial better
  * https://github.com/python-trio/trio/issues/240 - grab bag of doc fixes
* Trio developer happiness and community stuff
  * https://github.com/python-trio/trio/issues/75 - drop 3.5 support? - a comment suggests late 2019 after next Debian release
  * https://github.com/python-trio/trio/issues/880 - drop 3.5.0 and 3.5.1 support?
  * https://github.com/python-trio/trio/issues/167 - do we need other interaction channels besides gitter/discourse?
  * https://github.com/python-trio/trio/issues/201 - set up a welcoming bot
  * https://github.com/python-trio/trio/issues/213 - create a vulnerability reporting procedure
  * https://github.com/python-trio/trio/issues/220 - automated release tooling
  * https://github.com/python-trio/trio/issues/274 - clean up our test layout