---
title: "GitLab CI"
description: "Create new binary cache on https://app.cachix.org/cache and generate a write auth token."
slug: "continuous-integration-setup/gitlab.html"
---

<span id="gitlab-ci" class="legacy-anchor"></span>

1. Create new binary cache on <https://app.cachix.org/cache> and generate a write auth token.
2. Replace `MY_CACHE` in the following `.gitlab-ci.yml` with your cache name:

   ```yaml
   image: docker.io/nixpkgs/cachix-flakes:latest-x86_64-linux

   build:
     variables:
       CACHIX_CACHE_NAME: MY_CACHE
     before_script:
       - cachix use "$CACHIX_CACHE_NAME"
     script:
       - cachix watch-exec $CACHIX_CACHE_NAME -- nix-build default.nix
   ```

   For an ARM64 runner, use the `latest-aarch64-linux` tag.

3. Follow [variables configuration tutorial](https://docs.gitlab.com/ee/ci/variables/#creating-a-custom-environment-variable)
   to `export CACHIX_AUTH_TOKEN=...`.
