# Building and Contributing

## Build and test

- [Build and test](https://github.com/ilazim/DSDWeb/blob/main/README.md#build-and-test)
  covers the Windows and Linux toolchains and test commands. Use Node 24,
  CMake, Ninja, Git and the Emscripten version in `tools/emsdk-version`.
- [Repository and engine workflow](https://github.com/ilazim/DSDWeb/blob/main/AGENTS.md)
  covers the layout, worker API, submodules and dsd-neo patch series.
- [Local bridge](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md)
  covers the Go bridge, its input modes and offline LAN hosting.

## Hosting

See [deployment and hosting](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md)
for the required COOP/COEP headers and production build settings. For a
self-hosted build, [internet signaling setup](https://github.com/ilazim/DSDWeb/blob/main/supabase/README.md#remote-access-internet-mode)
is separate from [optional account setup](https://github.com/ilazim/DSDWeb/blob/main/supabase/README.md).
A local-only build can use the
[HTTPS bridge to serve assets and pair offline](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md#one-step-lan-invites).

## Reporting issues and contributing

Report bugs and request features in [GitHub Issues](https://github.com/ilazim/DSDWeb/issues).
Include the details listed in [Troubleshooting](Troubleshooting), with no
private data. Run the repository's build and test checks before opening a pull request.

## License

DSDWeb is licensed under the GNU GPL v3.0 or later — see
[LICENSE](https://github.com/ilazim/DSDWeb/blob/main/LICENSE) and
[THIRD_PARTY_NOTICES.md](https://github.com/ilazim/DSDWeb/blob/main/THIRD_PARTY_NOTICES.md).
Receiving and decoding radio traffic is regulated differently in each
country; check your local laws.
