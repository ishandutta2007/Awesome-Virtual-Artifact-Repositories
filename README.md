<p align="center">
  <img src="assets/banner.svg" alt="Awesome Virtual Artifact Repositories — Universal Package Registry, OCI Container Storage &amp; Proxy Cache Ecosystem" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 📦 Awesome Virtual Artifact Repositories

## 🌐 Top Virtual Artifact Repositories, Package Registries &amp; Proxy Caches

**Curated List of Enterprise SaaS Platforms &amp; Self-Hosted Open-Source GitHub Projects**  
*Focused on Virtual Package Registries, Universal Binary Management, Dependency Proxying, OCI/Docker Storage &amp; Software Supply-Chain Security*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Virtual Artifact Repositories**. These tools aggregate local, remote (proxy), and hosted binary repositories behind a single unified endpoint—enabling pull-through caching, deterministic dependency resolution, OCI container storage, SBOM/provenance tracking, and supply-chain isolation across npm, Maven, PyPI, NuGet, Cargo, Go, Helm, and Docker ecosystems.

**Category Leaders**: JFrog Artifactory, Sonatype Nexus, Cloudsmith, Inedo ProGet, Azure Artifacts, AWS CodeArtifact, Google Artifact Registry, Harbor, GitLab Package Registry, and Verdaccio.

> 💡 **Open-source emphasis**: This list highlights active self-hosted universal package managers, OCI container registries, pull-through caching proxies, and language-specific artifact servers—ideal for DevOps engineers, platform teams, and developers building sovereign software supply chains.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview &amp; Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview &amp; Market Dynamics

The global artifact management and universal package registry market is estimated at **$2.5B–$3.5B+ annually**, driven by cloud-native CI/CD adoption, containerization, and software supply-chain security mandates. The sector is **moderately concentrated** at the enterprise tier—led by hyperscalers (AWS, Microsoft, Google) and established platforms (JFrog, Sonatype, GitLab)—while remaining **fragmented** across specialized language registries and self-hosted open-source alternatives.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Azure Artifacts](https://azure.microsoft.com/en-us/products/devops/artifacts)** | Managed feed service inside Azure DevOps supporting upstream sources to seamlessly combine private packages with public registries (npm, NuGet, Maven, PyPI). | Starts at $2/GB/mo after free tier | 2 GiB storage free per organization | $3.0T+ market cap (Microsoft) |
| **[Google Artifact Registry](https://cloud.google.com/artifact-registry)** | Managed universal storage for container images and language packages featuring virtual repositories and remote repository pull-through caching. | Starts at $0.10/GB/mo storage | 0.5 GB storage/mo free (GCP Always Free) | $2.0T+ market cap (Alphabet) |
| **[AWS CodeArtifact](https://aws.amazon.com/codeartifact/)** | Fully managed artifact repository service that aggregates internal repositories and external public package connections behind unified domain endpoints. | Starts at $0.05/GB/mo storage + $0.09/GB transfer | 2 GB storage & 100k requests/mo free (AWS Free Tier) | $2.0T+ market cap (Amazon / $105B+ AWS rev) |
| **[GitHub Packages](https://github.com/features/packages)** | Software package hosting service tightly integrated with GitHub repositories, Actions CI/CD, and GHCR container registries. | Starts at $4/user/mo (Team) | 500 MB storage & 1 GB/mo data transfer (unlimited for public repos) | $2B+ ARR (GitHub) |
| **[GitLab Package Registry (SaaS)](https://gitlab.com)** | Integrated universal package and container registry built directly into GitLab CI/CD pipelines with dependency proxy capabilities. | Starts at $29/user/mo (Premium) | 5 GiB storage & 10 GiB/mo transfer (Free tier) | $8.5B+ market cap / $750M+ ARR |
| **[JFrog Artifactory (Virtual Repositories)](https://jfrog.com)** | Universal binary repository manager supporting virtual repositories that aggregate local and remote caches across 30+ package formats under a single URL. | Starts at $150/mo (Pro Cloud) | 14-day free trial, full Pro features, no CC required | $4.0B+ market cap / $430M+ ARR |
| **[Sonatype Nexus Repository (Pro / Cloud)](https://sonatype.com)** | Enterprise artifact management platform featuring repository groups (virtual repositories), proxy caching, and firewall quarantine policies. | Starts at $1,950/yr (Pro Cloud) | 30-day evaluation license; Community Edition free (40k components, 100k req/day) | $1.1B+ valuation / $200M+ est. rev |
| **[Cloudsmith](https://cloudsmith.com)** | Cloud-native, multi-tenant universal artifact management platform supporting upstream proxying, virtual upstream aggregation, and fine-grained entitlement tokens. | Starts at $149/mo (Pro) | 500 MB storage, 1 GB/mo bandwidth (50 GB/200 GB for OSS) | $100M+ valuation / $20M+ est. rev |
| **[Inedo ProGet](https://inedo.com)** | Universal package and Docker registry supporting connector aggregation (virtual feeds), license filtering, and vulnerability blocking for enterprise teams. | Starts at $1,995/yr (Basic) | Unlimited users, feeds & packages (single self-hosted instance, no AD/SAML) | $10M+ est. rev |
| **[Packagecloud](https://packagecloud.io)** | Cloud-hosted repository service optimized for distributing OS packages (APT, YUM/RPM, Alpine) alongside Python, Ruby, and Java artifacts. | Starts at $99/mo (Starter) | 2 GB storage, 10 GB/mo bandwidth | $5M+ est. rev |
| **[Gemfury](https://gemfury.com)** | Hosted private package repository supporting blended private and public package resolution across Python, Node.js, Ruby, Java, and Go. | Starts at $9/mo (Solo) | 1 private package, 1 user (unlimited public packages) | $2M+ est. rev |
| **[Reposilite Cloud / Bytesafe](https://reposilite.com)** | Managed and cloud-ready registry solutions focused on lightweight JVM/Maven proxying and dependency firewalling. | Starts at $25/mo (Team) | Free self-hosted OSS; 14-day cloud trial | $1M+ est. rev |



## 🛠️ Open-Source GitHub Projects

- **[Gitea (Built-in Package Registry)](https://github.com/go-gitea/gitea)** [![GitHub_Stars](https://img.shields.io/github/stars/go-gitea/gitea?style=social&color=white)](https://github.com/go-gitea/gitea/stargazers)  
  Lightweight self-hosted Git service featuring an integrated universal package registry supporting 20+ formats including Container, Maven, npm, PyPI, Cargo, and NuGet.

- **[Harbor](https://github.com/goharbor/harbor)** [![GitHub_Stars](https://img.shields.io/github/stars/goharbor/harbor?style=social&color=white)](https://github.com/goharbor/harbor/stargazers)  
  CNCF graduated open-source trusted cloud-native registry project storing, signing, and scanning OCI artifacts and Docker images with pull-through proxy caching.

- **[Verdaccio](https://github.com/verdaccio/verdaccio)** [![GitHub_Stars](https://img.shields.io/github/stars/verdaccio/verdaccio?style=social&color=white)](https://github.com/verdaccio/verdaccio/stargazers)  
  Lightweight, zero-config open-source private npm proxy registry that seamlessly merges local private packages with upstream public npmjs registries.

- **[CNCF Distribution (Docker Registry)](https://github.com/distribution/distribution)** [![GitHub_Stars](https://img.shields.io/github/stars/distribution/distribution?style=social&color=white)](https://github.com/distribution/distribution/stargazers)  
  Reference open-source implementation of the OCI Distribution Specification featuring pull-through mirror caching for container images.

- **[GOPROXY (goproxy.io)](https://github.com/goproxyio/goproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/goproxyio/goproxy?style=social&color=white)](https://github.com/goproxyio/goproxy/stargazers)  
  Minimalist, production-grade open-source global proxy implementation for Go modules supporting local caching and upstream chaining.

- **[Athens](https://github.com/gomods/athens)** [![GitHub_Stars](https://img.shields.io/github/stars/gomods/athens?style=social&color=white)](https://github.com/gomods/athens/stargazers)  
  Open-source Go module proxy server providing private module hosting, upstream VCS caching, and reproducible Go dependency resolution.

- **[Spegel](https://github.com/spegel-org/spegel)** [![GitHub_Stars](https://img.shields.io/github/stars/spegel-org/spegel?style=social&color=white)](https://github.com/spegel-org/spegel/stargazers)  
  Stateless cluster-local OCI registry mirror that enables Kubernetes nodes to share cached container image layers peer-to-peer without external storage.

- **[ChartMuseum](https://github.com/helm/chartmuseum)** [![GitHub_Stars](https://img.shields.io/github/stars/helm/chartmuseum?style=social&color=white)](https://github.com/helm/chartmuseum/stargazers)  
  Open-source Helm Chart Repository server written in Go supporting S3, GCS, Azure, Alibaba, and local filesystem storage backends.

- **[Dragonfly](https://github.com/dragonflyoss/dragonfly)** [![GitHub_Stars](https://img.shields.io/github/stars/dragonflyoss/dragonfly?style=social&color=white)](https://github.com/dragonflyoss/dragonfly/stargazers)  
  CNCF open-source P2P-based image and file distribution system acting as an intelligent, high-throughput pull-through cache for container registries and artifacts.

- **[Zot](https://github.com/project-zot/zot)** [![GitHub_Stars](https://img.shields.io/github/stars/project-zot/zot?style=social&color=white)](https://github.com/project-zot/zot/stargazers)  
  Production-ready, vendor-neutral open-source OCI-native container image and artifact registry built in Go with inline mirror syncing and security scanning.

- **[Aptly](https://github.com/aptly-dev/aptly)** [![GitHub_Stars](https://img.shields.io/github/stars/aptly-dev/aptly?style=social&color=white)](https://github.com/aptly-dev/aptly/stargazers)  
  Swiss army knife for Debian repository management enabling mirroring of remote repositories, snapshot creation, and merging into unified virtual APT repos.

- **[BaGet](https://github.com/loic-sharma/BaGet)** [![GitHub_Stars](https://img.shields.io/github/stars/loic-sharma/BaGet?style=social&color=white)](https://github.com/loic-sharma/BaGet/stargazers)  
  Lightweight, cross-platform open-source NuGet V3 server supporting read-through caching of upstream NuGet.org packages.

- **[Sonatype Nexus Repository OSS](https://github.com/sonatype/nexus-public)** [![GitHub_Stars](https://img.shields.io/github/stars/sonatype/nexus-public?style=social&color=white)](https://github.com/sonatype/nexus-public/stargazers)  
  Widely adopted open-source universal repository manager supporting Repository Groups (virtual aggregation), proxy caches, and hosted storage for Maven, npm, PyPI, NuGet, and Docker.

- **[ORAS (OCI Registry As Storage)](https://github.com/oras-project/oras)** [![GitHub_Stars](https://img.shields.io/github/stars/oras-project/oras?style=social&color=white)](https://github.com/oras-project/oras/stargazers)  
  CNCF project for pushing and pulling generic artifacts, SBOMs, Helm charts, and Wasm modules to any OCI-compliant registry.

- **[Attic (Nix Binary Cache)](https://github.com/zhaofengli/attic)** [![GitHub_Stars](https://img.shields.io/github/stars/zhaofengli/attic?style=social&color=white)](https://github.com/zhaofengli/attic/stargazers)  
  Multi-tenant, deduplicated Nix binary artifact cache server supporting global chunk deduplication and S3/local storage.

- **[pypiserver](https://github.com/pypiserver/pypiserver)** [![GitHub_Stars](https://img.shields.io/github/stars/pypiserver/pypiserver?style=social&color=white)](https://github.com/pypiserver/pypiserver/stargazers)  
  Minimal, fast open-source PyPI server for hosting private Python wheels and source distributions with fallback redirection to upstream PyPI.

- **[Reposilite](https://github.com/dzikoysk/reposilite)** [![GitHub_Stars](https://img.shields.io/github/stars/dzikoysk/reposilite?style=social&color=white)](https://github.com/dzikoysk/reposilite/stargazers)  
  Lightweight, fast, and easy-to-use open-source repository manager for Maven artifacts in the JVM ecosystem supporting proxied remote repositories.

- **[devpi](https://github.com/devpi/devpi)** [![GitHub_Stars](https://img.shields.io/github/stars/devpi/devpi?style=social&color=white)](https://github.com/devpi/devpi/stargazers)  
  Open-source PyPI-compatible server and packaging/testing/release tool featuring index inheritance to create virtual overlays atop public PyPI.

- **[Artipie](https://github.com/artipie/artipie)** [![GitHub_Stars](https://img.shields.io/github/stars/artipie/artipie?style=social&color=white)](https://github.com/artipie/artipie/stargazers)  
  Open-source binary artifact management tool built on a reactive architecture supporting Maven, npm, Docker, PyPI, Go, RPM, and composite virtual repositories.

- **[Harmonia (Nix Binary Cache)](https://github.com/nix-community/harmonia)** [![GitHub_Stars](https://img.shields.io/github/stars/nix-community/harmonia?style=social&color=white)](https://github.com/nix-community/harmonia/stargazers)  
  Fast, Rust-based Nix binary cache server serving signed store paths directly from local Nix stores.

- **[Pulp](https://github.com/pulp/pulpcore)** [![GitHub_Stars](https://img.shields.io/github/stars/pulp/pulpcore?style=social&color=white)](https://github.com/pulp/pulpcore/stargazers)  
  Modular open-source platform for mirroring, managing, version-controlling, and publishing software packages across RPM, Deb, Python, Ansible, Container, and Maven formats.

### 🧩 Additional Strong Open-Source Options

- **[Forgejo](https://forgejo.org)** — Community-governed open-source software forge with built-in multi-format package and OCI container registry hosting.
- **[GitLab Community Edition (Package & Dependency Proxy)](https://gitlab.com)** — Self-hosted DevSecOps platform featuring integrated package registries and a Dependency Proxy for caching upstream Docker Hub images.
- **[Reprepro](https://debian.org)** — Tool for managing local Debian/Ubuntu `.deb` package pools and upstream-filtered mirrors.
- **[Createrepo_c](https://github.com/rpm-software-management/createrepo_c)** [![GitHub_Stars](https://img.shields.io/github/stars/rpm-software-management/createrepo_c?style=social&color=white)](https://github.com/rpm-software-management/createrepo_c/stargazers) — Fast C-based metadata generation for self-hosted YUM/DNF/RPM repositories.

> 🛠️ **Frameworks for building custom systems**: Combine **Harbor** (or **Zot**) with **Sonatype Nexus OSS**, **Verdaccio**, and **Athens** alongside **ORAS** to build a complete, multi-ecosystem open-source virtual artifact repository infrastructure.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Virtual-Artifact-Repositories&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Virtual-Artifact-Repositories&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Virtual Artifact Repositories**! If you found this curated list helpful for your DevOps, platform engineering, or software supply-chain workflows, please consider **starring**, **forking**, and **sharing** the repository with your team.

[![Sponsor](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ea4aaa?style=for-the-badge&logo=github-sponsors)](https://github.com/sponsors/ishandutta2007)
