# CI PoC threat model (lab only)

This project exists only to exercise the oss-scanner enrollment build path on a fork. Trust boundary:
untrusted enrollment Dockerfile `RUN` steps during `pull_request_target` CI with network access. No production
service; discard after validation.