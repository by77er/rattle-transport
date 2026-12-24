# rattle-transport

Two traits for [Rattle](https://github.com/anthropics/rattle): `Transport`, a stream of bytes both ways, such as a TCP socket or a
TLS session. Protocols are written for any `Transport`, and whatever carries bytes implements it, so neither needs to know the
other. `Clock` does the same for time. [rattle-h2](https://github.com/by77er/rattle-h2) and [rattle-tls](https://github.com/by77er/rattle-tls) use it.

**This is a research project.** It is unofficial, and not affiliated with or endorsed by Anthropic. It is built on Rattle, a
research preview with known holes, and isn't meant for production.

**Documentation:** [`rattle_transport`](https://by77er.github.io/rattle-doc/rattle_transport/0.1.0/rattle_transport/), made by [rattle-doc](https://github.com/by77er/rattle-doc): each item's contract and whether it is proved.

## The trait

```rust
pub trait Transport {
    fn poll_read(&mut self, context: &mut Context<'_>, buffer: &mut [u8]) -> Poll<io::Result<usize>>;
    fn poll_write(&mut self, context: &mut Context<'_>, bytes: &[u8]) -> Poll<io::Result<usize>>;
    fn poll_flush(&mut self, context: &mut Context<'_>) -> Poll<io::Result<()>>;
    fn poll_close(&mut self, context: &mut Context<'_>) -> Poll<io::Result<()>>;
}
```

What each implementation promises:

- `poll_read` gives at most as many bytes as the buffer holds, and none only at the end. Each implementation has to prove that
  part of its contract.
- `poll_write` takes at most the bytes that it was given, also proved. They go out now or at the next `poll_flush`.
- `poll_close` flushes, and tells the other end that no more bytes come. Reading can go on.
- A method that gives `Pending` has kept the waker, and calls it when it's worth asking again.
- After an error, every later call in that direction gives one too. Reading is one direction; writing, flushing and closing are
  the other. After a failed write, reading may go on, so a protocol can still learn why the other end left.

## The clock

```rust
pub type Alarm = Pin<Box<dyn Future<Output = ()> + Drop + Send>>;

pub trait Clock {
    fn millis(&self) -> u64;
    fn alarm(&self, millis: u64) -> Option<Alarm>;
}
```

A protocol that has to give up on a quiet peer, or let a limit recover with time, asks a `Clock`, so that it needn't know the
runtime either. `millis` never goes back. `alarm` gives a future that ends after that many milliseconds, or none from a clock
that can't wait. With rattle-async, an alarm is `Box::pin(handle.sleep(Duration::from_millis(millis)))`.

## An implementation

A TCP socket of [rattle-async](https://github.com/by77er/rattle-async), whose own `poll_read` and `poll_write` already say the same:

```rust
use rattle_async::net::TcpStream;
use rattle_transport::Transport;
use std::io;
use std::task::{Context, Poll};

#[derive(Drop)]
struct Socket(TcpStream);

impl Transport for Socket {
    #[partial]
    #[unconfined]
    fn poll_read(&mut self, context: &mut Context<'_>, buffer: &mut [u8]) -> Poll<io::Result<usize>> {
        self.0.poll_read(context, buffer)
    }

    #[partial]
    #[unconfined]
    fn poll_write(&mut self, context: &mut Context<'_>, bytes: &[u8]) -> Poll<io::Result<usize>> {
        self.0.poll_write(context, bytes)
    }

    /// A socket keeps nothing back.
    fn poll_flush(&mut self, _context: &mut Context<'_>) -> Poll<io::Result<()>> {
        Poll::Ready(Ok(()))
    }

    /// Dropping the socket closes it.
    fn poll_close(&mut self, _context: &mut Context<'_>) -> Poll<io::Result<()>> {
        Poll::Ready(Ok(()))
    }
}
```

## Build

You need Linux on x86-64 with AVX2, Bazel, and a built checkout of Rattle at commit
[`3237c1496`](https://github.com/anthropics/rattle/commit/3237c1496bb7566637d2bacf51c67d8c984d4e56), built as its README says, at
`../ext/rattle/rattle` beside this repository, or named with `--override_module=rattle=/path/to/rattle/rattle`.

```sh
bazel build //...    # checks the trait and its contracts
```

## Versioning

Releases follow [semantic versioning](https://semver.org): the version is in `MODULE.bazel`, and each release has a tag
`vX.Y.Z` and a GitHub release. While the version is 0.x, a minor release (0.1 → 0.2) may break what uses it, and a patch
release (0.1.0 → 0.1.1) only fixes. The public API is the public items of
`@rattle_transport//transport:rattle_transport` (`Transport`, `Clock` and `Alarm`), the contracts on those items, and
the labels of those targets. A contract that asks more of its caller, or promises less, is a breaking change. Examples,
tests and tools may change in any release.

The `rat.toml` files are for [rat](https://github.com/querygraph/rat), a package manager for Rattle. A release changes the
version there too.

## Licence

Apache-2.0, as Rattle.
