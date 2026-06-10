# fire scoop bucket

A [Scoop](https://scoop.sh) bucket for fire's Windows apps.

## Usage

```
scoop bucket add fire https://github.com/fire/scoop-bucket
scoop install fire/<app>
```

Install every app at once with the starter pack:

```
scoop install fire/fire
```

## Apps

- `webtransportd` — a WebTransport/QUIC daemon that exec's a child process per
  session and pipes bytes between the WebTransport stream/datagram channel and the
  child's stdin/stdout.
- `fire` — the starter pack: a metapackage that installs every app in this bucket.
