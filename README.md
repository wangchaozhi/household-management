<div align="center">

<img src="assets/icon.svg" width="96" height="96" alt="household-management Logo" />

# Household Management

**A fast cross-platform desktop household registration manager built with Rust and egui — full CRUD, search, and form validation.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/household-management?color=007aff&label=Release)](https://github.com/wangchaozhi/household-management/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/household-management?style=flat&color=f59e0b)](https://github.com/wangchaozhi/household-management/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/household-management/releases/latest)

</div>

---

A modern cross-platform household registration management desktop application built with Rust and egui, featuring complete CRUD operations, real-time search, and a clean, responsive user interface.

## Screenshots

Images from the [Zhihu project introduction](https://zhuanlan.zhihu.com/p/2096939827879060657).

**Household List & Details (Sample Data)**

![Household List & Details](docs/images/zhihu/2096939827879060657-01.jpg)

**Add Household & Form Validation**

![Add Household & Form Validation](docs/images/zhihu/2096939827879060657-02.jpg)

## Features

- **Household Management**: Complete create, read, update, and delete workflows for household records.
- **Family Member Management**: Manage detailed records and relationships for multiple family members per household.
- **Search & Filtering**: Instant real-time search across household records.
- **Data Validation**: Comprehensive form validation (ID number format, required fields, date validity) with clear error feedback.
- **Modern UI**: Responsive immediate-mode desktop UI powered by `egui`.
- **Custom Font Support**: Built-in Chinese font rendering support.

## Tech Stack

- **Rust**: Systems programming language
- **egui**: Modern immediate-mode GUI framework
- **serde**: Serialization and deserialization
- **chrono**: Date and time handling
- **uuid**: Unique identifier generation

## Installation

### Prebuilt Releases (Recommended)

Download the package for your platform from the [Releases page](https://github.com/wangchaozhi/household-management/releases):

- **Windows**: `household_management-windows-x86_64.exe.zip`
- **macOS**: `household_management-macos-universal.dmg` (Intel & Apple Silicon)
- **Linux**: `household_management-linux-x86_64.AppImage` (Portable)

### Build from Source

#### Prerequisites

- Rust 1.70+
- Cargo

#### Additional Linux Dependencies

```bash
sudo apt-get install libgtk-3-dev libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev libssl-dev
```

#### Build Steps

1. Clone the repository:

```bash
git clone https://github.com/wangchaozhi/household-management.git
cd household-management
```

2. Build and run:

```bash
cargo run --release
```

## Project Structure

```text
src/
├── main.rs          # Application entry point
├── lib.rs           # Library module exports
├── app.rs           # Application core
├── config.rs        # Configuration management
├── data/            # Data layer
│   ├── mod.rs
│   ├── models.rs    # Data models
│   ├── manager.rs   # Data manager
│   └── validation.rs # Data validation
├── ui/              # UI layer
│   ├── mod.rs
│   ├── components.rs # UI components
│   ├── panels.rs    # Panel components
│   ├── dialogs.rs   # Dialogs
│   └── styles.rs    # Themes & styles
└── utils/           # Utilities
    ├── mod.rs
    ├── date.rs      # Date helpers
    ├── format.rs    # Formatting helpers
    └── export.rs    # Export helpers
```

## Core Capabilities

### Household Management
- Add new households
- Edit existing households
- Delete households
- View household details

### Family Member Management
- Add family members
- Edit member details
- Remove members
- Manage family relationships

### Data Validation
- ID number format validation
- Required field checks
- Date validity checks
- User-friendly error prompts

## Development

```bash
# Build
cargo build

# Run tests
cargo test

# Release build
cargo build --release
```

## Automated Builds & Releases

This project uses GitHub Actions for CI/CD:

- **CI**: Runs tests and build checks on every push and pull request.
- **Release**: Automatically builds and publishes packages for all platforms when a version tag is pushed:

```bash
git tag v1.0.0
git push origin v1.0.0
```

GitHub Actions automatically builds:
- **Linux**: `x86_64` (AppImage)
- **Windows**: `x86_64` (executable + installer)
- **macOS**: Universal binary (Intel + Apple Silicon DMG)

## License

MIT License

## Contributing & Contact

Issues and Pull Requests are welcome! Please reach out via GitHub Issues if you have any questions.
