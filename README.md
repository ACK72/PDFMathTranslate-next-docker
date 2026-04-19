# PDFMathTranslate Docker Builds

![Upstream Release](https://img.shields.io/github/v/release/PDFMathTranslate-next/PDFMathTranslate-next?label=upstream%20release&color=blue)
![Upstream Last Commit](https://img.shields.io/github/last-commit/PDFMathTranslate-next/PDFMathTranslate-next?label=upstream%20commit)
[![Automated Docker Build](https://github.com/ACK72/PDFMathTranslate-next-docker/actions/workflows/docker-build.yml/badge.svg)](https://github.com/ACK72/PDFMathTranslate-next-docker/actions/workflows/docker-build.yml)

This repository automatically tracks the upstream [PDFMathTranslate-next](https://github.com/PDFMathTranslate-next/PDFMathTranslate-next) project and builds multi-architecture Docker images (`amd64` and `arm64`) for every new release. 

Images are published to the GitHub Container Registry (`ghcr.io`) via a robust, daily automated CI/CD pipeline, ensuring you always have access to the latest containerized versions.

## Getting Started

You can pull the latest Docker image directly from the GitHub Container Registry. 

```bash
docker pull ghcr.io/ACK72/PDFMathTranslate-next-docker:latest
```

To pull a specific release tag (e.g., `v2.8.2`):

```bash
docker pull ghcr.io/ACK72/PDFMathTranslate-next-docker:v2.8.2
```

## How it Works

1. **Daily Tracking**: A scheduled GitHub Action runs daily to check the upstream repository for new release tags.
2. **Multi-Architecture Matrix Build**: When a new tag is detected, the workflow triggers simultaneous builds for both `linux/amd64` and `linux/arm64` using Docker Buildx.
3. **Failsafe Manifest Merging**: After the builds complete, a dedicated merging job safely combines the successful architectures into a single Docker manifest. If one architecture fails to compile, the workflow gracefully falls back to publishing the successful architecture without interrupting your pipeline.
4. **Automated Publishing**: The final, unified Docker image is seamlessly pushed to GitHub Packages.

## Acknowledgements

* **Upstream Project**: [PDFMathTranslate-next](https://github.com/PDFMathTranslate-next/PDFMathTranslate-next) for their excellent translation tool.