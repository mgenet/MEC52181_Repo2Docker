Environment of MEC_52181 (École polytechnique, Martin Genet).

* `environment.yml` is always the current session's environment; the other `environment-*.yml` files are kept for reference.
* The GitHub Actions workflow (`.github/workflows/build_docker.yml`) builds the Docker image with repo2docker, pushes it to `ghcr.io/mgenet/mec52181_repo2docker` (tagged `latest` and with the commit SHA), and checks that the main packages import and that E1 runs.
