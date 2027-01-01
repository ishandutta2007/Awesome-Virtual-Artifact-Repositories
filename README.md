# Awesome-Virtual-Artifact-Repositories

# Top Virtual Artifact Repositories Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Virtual Package Registries, Universal Binary Management, Dependency Proxying, OCI/Docker Storage & Artifact Aggregation*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Virtual Artifact Repositories**. These tools aggregate local, remote (proxy), and hosted binary repositories behind a single unified endpoint—enabling caching, dependency resolution, OCI container storage, SBOM/provenance tracking, and supply-chain isolation across npm, Maven, PyPI, NuGet, Cargo, Go, Helm, and Docker ecosystems.

**Examples** include JFrog Virtual Repositories, Sonatype Nexus, Cloudsmith, ProGet, Azure Artifacts, AWS CodeArtifact, Google Artifact Registry, Harbor, GitLab Package Registry, and Verdaccio (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted universal package managers, container registries, pull-through caching proxies, and language-specific artifact servers — ideal for DevOps engineers, platform teams, and developers building sovereign software supply chains.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[JFrog Artifactory (Virtual Repositories)](https://jfrog.com)**  
  Universal binary repository manager supporting virtual repositories that aggregate local and remote caches across 30+ package formats under a single URL.

- **[Sonatype Nexus Repository (Pro / Cloud)](https://sonatype.com)**  
  Enterprise artifact management platform featuring repository groups (virtual repositories), proxy caching, and firewall quarantine policies.

- **[Cloudsmith](https://cloudsmith.com)**  
  Cloud-native, multi-tenant universal artifact management platform supporting upstream proxying, virtual upstream aggregation, and fine-grained entitlement tokens.

- **[Inedo ProGet](https://inedo.com)**  
  Universal package and Docker registry supporting connector aggregation (virtual feeds), license filtering, and vulnerability blocking for enterprise teams.

- **[Azure Artifacts](https://microsoft.com)**  
  Managed feed service inside Azure DevOps supporting upstream sources to seamlessly combine private packages with public registries (npm, NuGet, Maven, PyPI).

- **[AWS CodeArtifact](https://amazon.com)**  
  Fully managed artifact repository service that aggregates internal repositories and external public package connections behind unified domain endpoints.

- **[Google Artifact Registry](https://google.com)**  
  Managed universal storage for container images and language packages featuring virtual repositories and remote repository pull-through caching.

- **[GitHub Packages](https://github.com)**  
  Software package hosting service tightly integrated with GitHub repositories, Actions CI/CD, and GHCR container registries.

- **[GitLab Package Registry (SaaS)](https://gitlab.com)**  
  Integrated universal package and container registry built directly into GitLab CI/CD pipelines with dependency proxy capabilities.

- **[Packagecloud](https://packagecloud.io)**  
  Cloud-hosted repository service optimized for distributing OS packages (APT, YUM/RPM, Alpine) alongside Python, Ruby, and Java artifacts.

- **[Reposilite Cloud / Bytesafe](https://reposilite.com)**  
  Managed and cloud-ready registry solutions focused on lightweight JVM/Maven proxying and dependency firewalling.

- **[Gemfury](https://gemfury.com)**  
  Hosted private package repository supporting blended private and public package resolution across Python, Node.js, Ruby, Java, and Go.

## Open-Source GitHub Projects

- **[Harbor](https://github.com)**  
  CNCF graduated open-source trusted cloud-native registry project storing, signing, and scanning OCI artifacts and Docker images with pull-through proxy caching.

- **[Sonatype Nexus Repository OSS](https://github.com)**  
  Widely adopted open-source universal repository manager supporting Repository Groups (virtual aggregation), proxy caches, and hosted storage for Maven, npm, PyPI, NuGet, and Docker.

- **[Verdaccio](https://github.com)**  
  Lightweight, zero-config open-source private npm proxy registry that seamlessly merges local private packages with upstream public npmjs registries.

- **[Pulp](https://github.com)**  
  Modular open-source platform for mirroring, managing, version-controlling, and publishing software packages across RPM, Deb, Python, Ansible, Container, and Maven formats.

- **[CNCF Distribution (Docker Registry)](https://github.com)**  
  Reference open-source implementation of the OCI Distribution Specification featuring pull-through mirror caching for container images.

- **[Zot](https://github.com)**  
  Production-ready, vendor-neutral open-source OCI-native container image and artifact registry built in Go with inline mirror syncing and security scanning.

- **[Dragonfly](https://github.com)**  
  CNCF open-source P2P-based image and file distribution system acting as an intelligent, high-throughput pull-through cache for container registries and artifacts.

- **[Gitea (Built-in Package Registry)](https://github.com)**  
  Lightweight self-hosted Git service featuring an integrated universal package registry supporting 20+ formats including Container, Maven, npm, PyPI, Cargo, and NuGet.

- **[Forgejo](https://github.com)**  
  Community-governed open-source software forge with built-in multi-format package and OCI container registry hosting.

- **[GitLab Community Edition (Package & Dependency Proxy)](https://gitlab.com)**  
  Self-hosted DevSecOps platform featuring integrated package registries and a Dependency Proxy for caching upstream Docker Hub images.

- **[Reposilite](https://github.com)**  
  Lightweight, fast, and easy-to-use open-source repository manager for Maven artifacts in the JVM ecosystem supporting proxied remote repositories.

- **[devpi](https://github.com)**  
  Open-source PyPI-compatible server and packaging/testing/release tool featuring index inheritance to create virtual overlays atop public PyPI.

- **[pypiserver](https://github.com)**  
  Minimal, fast open-source PyPI server for hosting private Python wheels and source distributions with fallback redirection to upstream PyPI.

- **[Athens](https://github.com)**  
  Open-source Go module proxy server providing private module hosting, upstream VCS caching, and reproducible Go dependency resolution.

- **[GOPROXY (goproxy.io)](https://github.com)**  
  Minimalist, production-grade open-source global proxy implementation for Go modules supporting local caching and upstream chaining.

- **[BaGet](https://github.com)**  
  Lightweight, cross-platform open-source NuGet V3 server supporting read-through caching of upstream NuGet.org packages.

- **[LiGet](https://github.com)**  
  Open-source NuGet server written in .NET Core supporting upstream package proxying and local feed hosting.

- **[ChartMuseum](https://github.com)**  
  Open-source Helm Chart Repository server written in Go supporting S3, GCS, Azure, Alibaba, and local filesystem storage backends.

- **[Artipie](https://github.com)**  
  Open-source binary artifact management tool built on a reactive architecture supporting Maven, npm, Docker, PyPI, Go, RPM, and composite virtual repositories.

- **[Aptly](https://github.com)**  
  Swiss army knife for Debian repository management enabling mirroring of remote repositories, snapshot creation, and merging into unified virtual APT repos.

- **[Spegel](https://github.com)**  
  Stateless cluster-local OCI registry mirror that enables Kubernetes nodes to share cached container image layers peer-to-peer without external storage.

### Additional Strong Open-Source Options

- **[ORAS (OCI Registry As Storage)](https://github.com)** for pushing and pulling generic artifacts, SBOMs, Helm charts, and Wasm modules to any OCI-compliant registry.
- **[Squid / Nginx Caching Reverse Proxy](https://github.com)** for high-speed HTTP pull-through caching of immutable tarball and binary artifact downloads.
- **[Reprepro](https://debian.org)** for managing local Debian/Ubuntu `.deb` package pools and upstream upstream-filtered mirrors.
- **[Createrepo_c](https://github.com)** for fast C-based metadata generation of self-hosted YUM/DNF/RPM repositories.
- **[Nix Binary Cache (Attic / Harmonia)](https://github.com)** for multi-tenant, deduplicated Nix binary artifact caching and signing.

**Frameworks for building custom systems**: Combine **Harbor** (or **Zot**) with **Sonatype Nexus OSS**, **Verdaccio**, and **Athens** alongside **ORAS** to build a complete, multi-ecosystem open-source virtual artifact repository infrastructure.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!
