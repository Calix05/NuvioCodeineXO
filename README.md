# NuvioCodeineXO — Linux

\<p align="center">   \<strong>A community-driven Linux packaging and compatibility effort for NuvioCodeineXO Desktop.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/status-work%20in%20progress-orange](https://img.shields.io/badge/status-work%20in%20progress-orange)" alt="Work in Progress">   \<img src="[https://img.shields.io/badge/platform-Linux-blue](https://img.shields.io/badge/platform-Linux-blue)" alt="Linux">   \<img src="[https://img.shields.io/badge/build-GitHub%20Actions-black](https://img.shields.io/badge/build-GitHub%20Actions-black)" alt="GitHub Actions"> \</p>

## 🚧 Work in Progress

This project is currently under development.

The goal is to make NuvioCodeineXO Desktop buildable and distributable across Linux distributions, with a focus on reliable playback, native Linux integration, and convenient installation.

**There are currently no verified Linux releases.** Build configurations and packaging are experimental. Please do not consider this project production-ready yet.

## 🎯 Project Goals

- Bring NuvioCodeineXO Desktop to Linux.
- Provide a portable AppImage distribution.
- Provide a native Arch Linux package (`.pkg.tar.zst`).
- Support Arch-based distributions, including Arch Linux, CachyOS, EndeavourOS and Manjaro.
- Explore additional distribution formats such as Flatpak, DEB and RPM.
- Preserve the original application's features wherever Linux support permits.
- Automate builds through GitHub Actions.

## 📦 Planned Distribution Formats

| Format       | Target                              | Status  |
| ------------ | ----------------------------------- | ------- |
| AppImage     | Multiple Linux distributions        | Planned |
| Arch package | Arch-based distributions            | Planned |
| Flatpak      | Linux distributions                 | Future  |
| DEB          | Debian/Ubuntu-based distributions   | Future  |
| RPM          | Fedora/openSUSE-based distributions | Future  |

Compatibility will be tested before any format is considered stable.

## 🛠️ Build Infrastructure

Builds are intended to run through GitHub Actions.

The planned workflow is:

1. Retrieve the source code and required Git submodules.
2. Install Linux build dependencies.
3. Compile the desktop application.
4. Package the application.
5. Verify generated artifacts.
6. Publish downloadable build artifacts.

Builds will initially be triggered manually.

## 📋 Development Roadmap

- [ ] Inspect and validate the existing Linux implementation.
- [ ] Establish a reproducible Linux CI environment.
- [ ] Produce the first Linux AppImage.
- [ ] Test application startup and native MPV playback.
- [ ] Test hardware acceleration and subtitle support.
- [ ] Create a native Arch Linux package.
- [ ] Test on multiple Linux distributions.
- [ ] Set up GitHub Releases.
- [ ] Investigate Flatpak, DEB and RPM distribution.

## 🔗 Original Projects

This repository is based on the work of:

- [CodeineXO/NuvioCodeineXO](https://github.com/codeineXO/NuvioCodeineXO)
- [NuvioMedia](https://github.com/NuvioMedia)

All original contributors and their respective work deserve credit.

This is an independent community effort and is not an official NuvioMedia Linux release.

## 📜 License

This project retains the applicable upstream licensing and third-party notices. See the [LICENSE](LICENSE) file for details.

Please preserve all required copyright notices and attribution when redistributing modified versions.

---

\<p align="center">   \<strong>Linux support is being worked on. More updates coming soon!\</strong> \</p>
