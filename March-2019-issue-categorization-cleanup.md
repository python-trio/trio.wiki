This is an attempt to systematically categorize old issues and close those which are no longer relevant. Issues below #200 have been processed so far. Please check with oremanj before adding more.

* Cancellation improvements
  * https://github.com/python-trio/trio/issues/58 - eliminate quadratic behavior
  * https://github.com/python-trio/trio/issues/59 - maybe fix fail_after letting other exceptions preempt TooSlowError
  * https://github.com/python-trio/trio/issues/151 - should you be able to get KeyboardInterrupt at a shielded checkpoint?
  * https://github.com/python-trio/trio/issues/147 - graceful shutdown support
  * https://github.com/python-trio/trio/issues/44 - make it easier to tell where a Cancelled exception came from
* Thread usability improvements
  * https://github.com/python-trio/trio/issues/178 - make run_sync_in_worker_thread propagate contextvars?
  * 
* Low-level event loop improvements
  * https://github.com/python-trio/trio/issues/40 - IOCP/kqueue monitor improvements
  * Windows
    * https://github.com/python-trio/trio/issues/52 - use IOCP instead of select
    * https://github.com/python-trio/trio/issues/26 - think about IOCP usability
* Missing pieces
  * that should probably go in trio
    * https://github.com/python-trio/trio/issues/174 - async stdin/out/err
    * https://github.com/python-trio/trio/issues/45 - sendfile
  * that should probably go in external libraries
    * https://github.com/python-trio/trio/issues/5 - delegating work to external processes
    * https://github.com/python-trio/trio/issues/15 - more advanced debugging and introspection features
    * https://github.com/python-trio/trio/issues/173 - sleeping until a given wall clock time\
    * https://github.com/python-trio/trio/issues/116 - zeromq support
* Helpers for testing/debugging
  * https://github.com/python-trio/trio/issues/15 - basic add'l debugging and introspection features
  * https://github.com/python-trio/trio/issues/77 - systematically injecting cancellations
  * https://github.com/python-trio/trio/issues/62 - should we validate that you don't do blocking I/O without a timeout?
  * https://github.com/python-trio/trio/issues/170 - more usable mock networking
  * https://github.com/python-trio/trio/issues/169 - catch ResourceWarnings and coroutine-never-awaited warnings in tests
  * https://github.com/python-trio/trio/issues/168 - add a wall-clock timeout on tests
  * https://github.com/python-trio/trio/issues/152 - enforce that all async functions yield?
  * https://github.com/python-trio/trio/issues/79 - can we make forgetting an await be an error?
* Open questions
  * relating to performance/scalability
    * https://github.com/python-trio/trio/issues/6 - should we have a "thread cache"?
    * https://github.com/python-trio/trio/issues/14 - do we need batched accept / accept_nowait?
    * https://github.com/python-trio/trio/issues/32 - weighted fair queuing or similar?
    * https://github.com/python-trio/trio/issues/54 - discussion of fairness in synchronization primitives
    * https://github.com/python-trio/trio/issues/76 - TCP_NOTSENT_LOWAT advocacy and tweaking
  * relating to API breaks we're not sure whether or not we need to make
    * https://github.com/python-trio/trio/issues/53 - ParkingLot
* Possible SSL improvements
  * https://github.com/python-trio/trio/issues/198 - cancellation robustness
  * https://github.com/python-trio/trio/issues/196 - optimize framing/packetization
  * https://github.com/python-trio/trio/issues/195 - support activating TLS mid-stream in cases where the other protocol may have overread the handshake?
* Small odds and ends
  * https://github.com/python-trio/trio/issues/11 - validate that Trio+SSL handles IDNs correctly on 3.7+
  * https://github.com/python-trio/trio/issues/47 - should we handle instrument errors in a way that lets the instrument clean up?
  * https://github.com/python-trio/trio/issues/60 - maybe rename run_sync_in_worker_thread `cancellable` arg to be more descriptive?
  * https://github.com/python-trio/trio/issues/70 - make checkpoint() faster
  * https://github.com/python-trio/trio/issues/65 - audit what happens if you write async for/with when you should have written for/with or vice versa
  * https://github.com/python-trio/trio/issues/134 - better handling for interrupt signals - maybe support SIGTERM raising an exception, maybe make SIGINT hard-kill if it's received too many times with no response
  * https://github.com/python-trio/trio/issues/109 - use `signal.set_wakeup_fd` on POSIX too
* Documentation improvements
  * https://github.com/python-trio/trio/ihttps://github.com/python-trio/trio/issues/116ssues/78 - set default_role so you can write just \`foo\` rather than :meth:\`foo\`\
  * https://github.com/python-trio/trio/issues/88 - document functools.partial better
* Trio developer happiness and community stuff
  * https://github.com/python-trio/trio/issues/75 - drop 3.5 support? - a comment suggests late 2019 after next Debian release
  * https://github.com/python-trio/trio/issues/880 - drop 3.5.0 and 3.5.1 support?
  * https://github.com/python-trio/trio/issues/167 - do we need other interaction channels besides gitter/discourse?