# Release Notes

## 1.1.2 (2026-12)

### changed

- Updated dependencies
- Updated Docker Image

### fixed

- Handled HTTP 403 responses from GitLab `/pipelines/latest` as missing pipeline information in `GET /workspaces`
- Buffered `GET /workspaces` response (`Mono<List<BranchItem>>`) to prevent partial `200 OK` commits and `UnsupportedOperationException` on mid-stream errors

### removed

- Jackson 2.x from Dependency List

## 1.1.1 (2026-11)

### changed

- Updated dependencies and docker image

## 1.1.0 (2026-11)

### changed

- Updated dependencies
- Added pipeline information per branch to the GET /workspaces response

## 1.0.5 (2026-09)

### changed

- Added Git Args to Dockerfile

## 1.0.4 (2026-09)

### changed

- Upgraded Java 21 -> 25
- Extended Project with OSPO resources

## 1.0.3 (2026-09)

### changed

- Updated dependencies
- Minor correction on handling of git operations

## 1.0.2 (2026-08)

### changed

- Updated dependencies, base image
- Added JMH benchmarks
- Added workspaces/review endpoint

### fixed

- Small optimization by allocation of buffer for the Upload operation
- Corrected missing `enc` field for the GitLab Commit Action `delete`

## 1.0.1 (2026-07)

### changed

- Updated base image
- Updated dependencies

## 1.0.0 (2026-06)

### added

- Initial implementation