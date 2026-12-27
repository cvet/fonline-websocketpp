# FOnline fork of WebSocket++

This is a fork of WebSocket++ (websocketpp) maintained for the FOnline engine and Last Frontier. It is
not the official WebSocket++ project and is not endorsed by it or by its authors. The original is at
https://github.com/zaphoyd/websocketpp.

`COPYING` is unchanged (BSD 3-clause, Copyright (c) 2014, Peter Thorson, plus the notices of the
bundled base64, md5 and sha1 code). The names of the WebSocket++ project and its authors are not used to
promote this fork. Altered files are plainly marked as such by this document and the git history.

## Base

- Upstream: `zaphoyd/websocketpp`, tag `0.8.2` (`56123c8`, 2020-04-19), the latest release.
- Reference only: upstream `develop` (`bce2586`, 2026-05-04).

## Why this is a fork

Upstream has had no release since 2020 and is largely dormant. The Asio >= 1.33 ports that would give
it a standalone-Asio build without deprecated APIs (pull requests #1164 and #1190) have had no
maintainer reply in months. The engine needs exactly that, with C++20 and `ASIO_NO_DEPRECATED`, so it
carries the port itself. Findings from it are offered to those pull requests instead of opening a new
one.

## What differs from upstream 0.8.2

All changes are in `websocketpp/`. `changelog.md` and `roadmap.md` are the upstream files; the changes of
this fork are listed here.

1. **Asio port.** `io_context`, `executor_work_guard`, `bind_executor`, `asio::post`, `results_type`,
   `expiry()`, `restart()` and `get_io_context()` replace the removed Asio APIs. Deprecated aliases
   (`get_io_service()`, `reset()`, `io_service_ptr`) are not kept.
2. **Warning fixes** for current compilers: `static_cast` in `frame.hpp`, `common/md5.hpp` and
   `sha1/sha1.hpp` (also in upstream `develop`, PR #955), C++20 constructor spellings (also in upstream
   `develop`, #991), and `if constexpr` in `processors/hybi13.hpp`, `frame.hpp` and
   `transport/asio/connection.hpp`. Upstream still supports C++11/14, so the last group is ours only.
3. **hybi13 frame check.** The payload-size test for 32-bit targets is split into a compile-time size
   check and a runtime check; behaviour is the same as upstream.
4. **Output pacing.** `set_output_drained_handler()` on a connection reports that a transport write
   finished with no further message queued. Upstream offers only a byte count to poll.
5. **Accept retry.** After a failed accept the server waits 500 ms before the next attempt; upstream
   restarts at once and spins while the process is out of descriptors. A failed restart is logged with
   its own error instead of the previous one.

Code edits carry a `(FOnline Patch)` comment with the reason; the Asio renames have one per file.

The FOnline engine consumes this fork as a trimmed vendored copy (`ThirdParty/websocketpp/` of the
engine repository, without docs, examples, tests and tutorials).

## Known issues (to be fixed in this fork)

- The Asio port renamed the public error `invalid_host_service` to `invalid_host_context`, its message,
  and the `service` parameter of `listen(host, service)`, although "service" there means a port or
  service name rather than `io_service`. Code written for upstream 0.8.2 has to use the new name.
- `transport/asio/endpoint.hpp` uses `SOMAXCONN` where `socket_base::max_listen_connections` is the
  replacement for the removed `max_connections`.
- `transport/asio/base.hpp` still defines `asio_handler_allocate`/`deallocate`; current Asio no longer
  calls them, so handler memory reuse is inactive.

## Branches, tags and upstream tracking

- `master` is the fork. `upstream-master` and `upstream-develop` mirror the upstream branches and are
  never modified.
- Tags use `0.8.2-fo.<n>`; the upstream base is in the tag message.
- Other maintained Asio ports (for example the cpprest-lts fork) are consulted before changing the port.
