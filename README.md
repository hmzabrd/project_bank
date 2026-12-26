# Bank Management System (C)

A Windows console-based banking management project written in C. It demonstrates client and account management, financial operations, transaction records, and file-based persistence.

[![Windows build](https://github.com/hmzabrd/project_bank/actions/workflows/ci.yml/badge.svg)](https://github.com/hmzabrd/project_bank/actions/workflows/ci.yml)

## Features

- Client registration and management
- Bank account creation and account lookup
- PIN-protected account operations
- Deposits, withdrawals, and transfers
- Transaction history
- File-based persistence
- Input validation and administrative operations

## Requirements

- Windows
- GCC with MinGW-w64 (MSYS2 UCRT64 recommended)

The source uses Windows-specific headers and console functions, so it is not currently a portable Linux/macOS application.

## Build

From the repository root in an MSYS2 UCRT64 terminal:

```bash
gcc -std=c11 -Wall -Wextra -o bank.exe PROJETC.c
./bank.exe
```

The GitHub Actions workflow performs a Windows compilation check. It does not currently run automated functional tests.

## Data files

The application stores its data in a local `database/` directory. Do not commit real personal, account, or PIN data. Use synthetic test data only.

## Repository structure

```text
.
├── PROJETC.c
├── README.md
├── .gitignore
└── .github/
    └── workflows/
        └── ci.yml
```

## Security note

This is an educational project, not production banking software. It uses local file storage and should not be used to store real financial information or credentials.

## Authors

- Hamza Bordo
- Taha Mahboub
- Ayoub Bizarri

Academic project — Faculté des Sciences Ben M'Sik, 2024–2025.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
