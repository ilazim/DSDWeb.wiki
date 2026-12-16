# Building and Contributing

## Build and test

- [Build and test](https://github.com/ilazim/DSDWeb/blob/main/README.md#build-and-test)
  covers the Windows and Linux toolchains and test commands. Use Node 24,
  CMake, Ninja, Git and the Emscripten version in `tools/emsdk-version`.
- [Repository and engine workflow](https://github.com/ilazim/DSDWeb/blob/main/AGENTS.md)
  covers the layout, worker API, submodules and dsd-neo patch series.
- [Local bridge](https://github.com/ilazim/DSDWeb/blob/main/bridge/README.md)
  covers the Go bridge and its input modes.

## Hosting

The app is static. See [Deployment and hosting](https://github.com/ilazim/DSDWeb/blob/main/apps/web/DEPLOY.md)
for the required COOP/COEP headers and [account setup](https://github.com/ilazim/DSDWeb/blob/main/supabase/README.md)
if you want to enable accounts on a self-hosted build.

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
