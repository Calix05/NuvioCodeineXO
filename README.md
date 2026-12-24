# NuvioCodeineXO — Linux

An independent Linux packaging and compatibility project for [NuvioCodeineXO](https://github.com/CodeineXO/NuvioCodeineXO), maintained by an individual contributor and open to community contributions.

## Downloads

Get the latest builds from [GitHub Releases](https://github.com/Calix05/NuvioCodeineXO/releases).

- **AppImage** — portable Linux build.
- **Arch package** — for Arch Linux and Arch-based distributions, including CachyOS.

## Installation

### AppImage

1. Download the `.AppImage` file from Releases.
2. Open a terminal in the download folder and make it executable:

   ```bash
   chmod +x NuvioCodeineXO-*.AppImage
   ```

3. Launch it:

   ```bash
   ./NuvioCodeineXO-*.AppImage
   ```

You can also enable **Allow executing file as program** in the file's Properties and then double-click it.

### Arch package

1. Download the `.pkg.tar.zst` file from Releases.
2. Open a terminal in the download folder and install it:

   ```bash
   sudo pacman -U ./NuvioCodeineXO-*.pkg.tar.zst
   ```

## Compatibility

Linux builds are experimental. Both the AppImage and Arch package have been tested on CachyOS, including successful launch and sign-in. Other distributions may need additional testing.

## Build

Builds are automated with GitHub Actions. See the [Actions](https://github.com/Calix05/NuvioCodeineXO/actions) page for build artifacts and status.

## Credits

Based on [CodeineXO/NuvioCodeineXO](https://github.com/CodeineXO/NuvioCodeineXO) and work from [NuvioMedia](https://github.com/NuvioMedia).

Development assistance: **OpenAI ChatGPT (GPT-6)** — architecture guidance, troubleshooting, debugging, code review, and release preparation.

This is an independent project, not an official NuvioMedia release.

## License

See [LICENSE](LICENSE). Preserve upstream copyright notices and required attributions when redistributing.
