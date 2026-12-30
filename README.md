## Overview

EPC Combiner Tool is a desktop application developed in Python for combining EPC (Electronic Product Code) information. It aims to track the production process efficiently.

## Features

- Combine multiple EPC data sources
- Track production stages
- Generate reports
- RFID integration

## Technologies stack

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Qt](https://img.shields.io/badge/Qt-%23217346.svg?style=for-the-badge&logo=Qt&logoColor=white)
![MicrosoftSQLServer](https://img.shields.io/badge/Microsoft%20SQL%20Server-CC2927?style=for-the-badge&logo=microsoft%20sql%20server&logoColor=white)
![Inno](https://img.shields.io/badge/inno%20setup-005799?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/github%20actions-%232671E5.svg?style=for-the-badge&logo=githubactions&logoColor=white)

## Folder structure

```
epc-combiner-tool/
├── .github
│   └── workflows
│       └── release.yaml
├── assets/
├── constants/
├── contexts/
├── database/
├── decorators/
├── events/
├── helpers/
├── i18n/
├── repositories/
├── scripts/
├── services/
├── themes/
├── update/
├── widgets/
├── main.py
├── installer.iss
├── update.bat
├── requirements.txt
├── CHANGELOG.md
├── README.md
├── version.json
├── version_info.txt
├── .gitignore
└── ...
```

## Installation

### 1. Clone the repository:

```bash
git clone https://github.com/quanghiep03198/epc-combiner-tool.git
```

### 2. Navigate to the project directory:

```bash
cd epc-combiner-tool
```

### 3. Create virtual environment:

```bash
python -m venv venv
```

### 4. Activate environment

```bash
venv/Scripts/activate
```

### 5. Install all dependencies packages

```bash
venv/Scripts/python -m pip install -r requirements.txt
```

## Usage

### 1. Run the application:

```bash
py main.py
```

### 2. Build application:

**2.1** Show build helpers

```bash
py scripts/build.py -h
```

**2.2** Build application with new updater for specific version

```bash
py scripts/build.py --version <version> --type <developement | release | beta>
```

**Example:**

`py scripts/build.py --version v1.0.0 --type release`

### 3. Create application installer:

```bash
iscc "./installer.iss"
```

### 4. Create application updater:

```bash
iscc "./updater.iss"
```

### 5. Create git tag for the release

```bash
git tag -a <version> -m "Release <version>"
git push origin <version>
```

## Contribution

We welcome contributions to this project. If you'd like to contribute, please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and commit them with clear messages.
4. Push your changes to your forked repository.
5. Open a pull request against the `develop` branch of the main repository.

## Branching Strategy

- **main**: Production-ready code.
- **develop**: Development branch for the next release.
- **staging**: Pre-production branch for testing before merging into main.
- **feat/\***: Developing feature branch
- **fix/\***: Needed fix branch

Create a feature branch for any new features or bug fixes.

## License

This project is proprietary and confidential.
Copyright (c) 2026 GreenLand International. All Rights Reserved.
