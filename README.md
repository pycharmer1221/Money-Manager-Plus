# Money Manager Plus

**Your money. Your data. A better experience.**

![Status](https://img.shields.io/badge/status-planning-orange)
![Flutter](https://img.shields.io/badge/planned%20stack-Flutter%20%26%20Dart-02569B)
![Privacy](https://img.shields.io/badge/privacy-local--first-green)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Money Manager Plus is an open-source, privacy-first companion project for [Realbyte Money Manager](https://www.realbyteapps.com/). It aims to provide a modern cross-platform interface, simplify bank statement imports and improve the overall personal finance management experience without replacing the existing Money Manager application.

> **Project status:** Early planning and design. The features and platform support described below are goals, not currently available functionality. Installable releases are not yet available.

## Why Money Manager Plus?

Realbyte Money Manager is a useful personal finance application, but manually entering transactions from multiple bank accounts and credit cards can be time-consuming. Its existing PC Manager interface also presents an opportunity for a more modern and convenient desktop experience.

Money Manager Plus aims to make these workflows easier while keeping users in control of their financial data.

The goal is to build an application that anyone can install and use without technical knowledge, complicated setup, or a dedicated server.

## Project goals

- Provide a modern, intuitive and responsive interface for Money Manager.
- Simplify importing transactions from multiple banks and credit card providers.
- Detect existing transactions and reduce duplicate entries.
- Allow users to review, edit and categorize transactions before importing them.
- Offer useful financial dashboards, reports and spending insights.
- Support desktop and mobile platforms wherever the underlying Realbyte integration permits.
- Keep financial data local and avoid mandatory cloud services or accounts.
- Make it easy for contributors to add support for new banks and statement formats.

## Planned features

| Feature | Description |
| --- | --- |
| Modern interface | A redesigned, responsive interface for accessing existing Money Manager data. |
| Transaction management | Browse, search, filter, add and edit transactions through supported Realbyte endpoints. |
| Bank statement parser | Extract transactions from supported PDF, CSV and Excel statements locally. |
| Multi-bank support | Extensible parsers for different banks and credit card statement formats. |
| Duplicate detection | Compare statement transactions with existing records before importing. |
| Transaction reconciliation | Identify missing entries, possible matches and discrepancies for review. |
| Bulk imports | Review and approve multiple transactions before saving them to Money Manager. |
| Smart categorization | Suggest categories using local rules and user-defined merchant mappings. |
| Financial insights | Provide useful charts, summaries and spending breakdowns. |
| Simple setup | Distribute installable applications without requiring users to install development tools or run a backend. |

All features are proposed and subject to technical validation and community feedback.

## How it will work

Money Manager Plus is intended to communicate with Realbyte Money Manager through its existing PC Manager local HTTP interface. Realbyte will remain the source of truth for financial records.

```mermaid
flowchart TD
    A[Bank statements: PDF, CSV, Excel] --> B[Local statement parser]
    B --> C[Normalize and categorize]
    C --> D[Reconcile and detect duplicates]
    D --> E[User review and approval]
    E --> F[Money Manager Plus]
    F <--> G[Realbyte PC Manager interface]
    G <--> H[(Realbyte Money Manager data)]
```

The project will use the existing local interface where supported, rather than modifying the Realbyte database directly. The interface is unofficial and may change between Money Manager versions. Compatibility, authentication and safe write operations will be validated during development.

## Target platforms

| Platform | Target distribution | Status |
| --- | --- | --- |
| macOS | Installable desktop application | Planned |
| Windows | Installable desktop application | Planned |
| Linux | Installable desktop application | Planned |
| Android | Mobile application | Planned; integration validation required |
| iOS | Mobile application | Planned; integration validation required |

Desktop platforms are the proposed initial priority. Mobile support depends in part on how Realbyte exposes PC Manager and whether the host application can maintain its local connection. Same-device integration and iOS compatibility are not yet verified.

## Privacy first

Financial information is sensitive. Privacy is a fundamental design requirement for this project, not an optional feature.

The project aims to follow these principles:

- **Local processing:** Bank statements and transaction data are processed on the user's device.
- **No mandatory cloud services:** Core features should not require external servers or online accounts.
- **No advertising or tracking:** No advertising SDKs or usage tracking by default; the initial design does not include telemetry.
- **Minimal data retention:** Avoid storing unnecessary copies of financial records or statement files.
- **Secure local storage:** Protect sensitive persisted data and settings with appropriate encryption and platform credential storage where supported.
- **User-controlled imports:** Never silently upload transactions; provide review and approval before writes.
- **No external AI processing:** The use of AI to develop the project does not imply sending users' statements or financial data to AI services.
- **Transparent development:** Keep the implementation available for public review under the MIT License.

### Security limitations

The underlying Realbyte PC Manager interface may use unencrypted HTTP over the local network. Money Manager Plus cannot independently guarantee encrypted transport for that interface. Users should connect only on trusted networks, avoid exposing the PC Manager port to the internet and disable the interface when it is not in use.

Back up existing Money Manager data before testing imports. Write operations, duplicate handling and failure recovery will need careful testing before production use.

## Proposed technology stack

| Component | Proposed technology |
| --- | --- |
| Application framework | Flutter |
| Programming language | Dart |
| State management | Riverpod |
| HTTP integration | Dio |
| PDF extraction | PDFium-based Dart libraries |
| CSV and Excel parsing | Dart-compatible parsing libraries |
| Local persistence, if required | SQLite + Drift |
| Sensitive local storage | Platform secure storage and appropriate encryption |
| Charts and visualization | Flutter charting libraries |
| Build and release automation | GitHub Actions |

The stack is preliminary. Final library selection and architecture will be documented after cross-platform compatibility, licensing, security and parsing capabilities are evaluated. No separate backend server is planned for the initial application.

## Open to suggestions and contributions

The project is at an early stage, and suggestions are welcome from everyone — developers, Money Manager users, designers, privacy enthusiasts and anyone interested in personal finance tools.

Feedback is particularly welcome on:

- Features and improvements to the existing Money Manager experience.
- User interface and accessibility ideas.
- Bank and credit card statement formats that should be supported.
- Reliable transaction matching and categorization strategies.
- Cross-platform compatibility, installation and distribution.
- Privacy, security, architecture and testing improvements.
- Bug reports and documentation improvements as development progresses.

Please use GitHub Issues to share ideas or report problems. GitHub Discussions may be enabled for broader conversations. Contributions and pull requests will be welcome once the repository structure and contribution guidelines are established.

**Never post real bank statements, account numbers, balances, passwords or other sensitive financial information in public issues, discussions, pull requests or test fixtures.** Use synthetic or thoroughly sanitized examples when reporting parser issues.

## Installation and getting started

Installable applications and setup instructions will be added once the first working release is available.

The intended experience is to install Money Manager Plus, open the application, connect to a supported Realbyte PC Manager instance and start managing or importing transactions locally.

## Documentation and roadmap

Detailed project documentation and a phased development roadmap will be added after requirements and architecture discussions. This README will be updated as those decisions are finalized.

Planned documentation topics include project requirements, system architecture, Realbyte API integration, bank statement parsing, privacy and security, UI/UX, testing, distribution and contributor guidelines.

## License

Money Manager Plus is licensed under the [MIT License](LICENSE).

You are free to use, modify, distribute and build upon this project for personal or commercial purposes, subject to the terms of the license.

If you find this project useful or use parts of it in your own work, attribution and recognition are greatly appreciated. A link back to this project is welcome but not required by the license.

No financial compensation is expected. Your feedback, contributions and support are appreciated.

## Disclaimer

Money Manager Plus is an independent, unofficial companion project. It is not affiliated with, endorsed by or sponsored by Realbyte Inc.

Realbyte Money Manager and its associated branding belong to their respective owners. The project does not intend to replace or redistribute the proprietary Money Manager application. Users will need their own compatible installation of Realbyte Money Manager to use the planned integration features.

---

*Note: Money Manager Plus is developed with the help of AI agents for coding.*
