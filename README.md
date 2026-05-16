# DC-Showroom

**DC-Showroom** is an IoT control center for monitoring and controlling industrial devices over MQTT. It combines a React/TypeScript frontend with a Rust/Tauri backend for a native Windows desktop experience: real-time dashboards, a visual widget designer, digital twin visualization, historical analytics, and English/German localization.

Developed and deployed in a laboratory environment for engine-room and energy monitoring use cases.

![DC-Showroom](assets/images/DC_Showroom.jpg)

## Features

| Area | Capabilities |
|------|----------------|
| **Devices** | MQTT device and variable management |
| **Dashboards** | Live monitoring with customizable layouts |
| **Designer** | Drag-and-drop widget designer |
| **Digital twin** | Interactive engine-room blueprint with live overlays |
| **History** | SQLite time-series storage and SQL queries |
| **Camera** | Reolink / RTSP integration |
| **Security** | Local authentication with Argon2 hashing |
| **i18n** | English and German |

## Technology stack

- **Frontend:** React 19, TypeScript, Tailwind CSS 4, Vite 7, Zustand, Recharts
- **Desktop:** [Tauri 2](https://tauri.app/) (Rust)
- **Database:** SQLite (bundled, WAL mode)
- **Messaging:** MQTT (`rumqttc` / `mqtt.js`)
- **Package manager:** [pnpm](https://pnpm.io/)

## Prerequisites

| Tool | Version (tested) |
|------|------------------|
| Node.js | 20+ |
| pnpm | 9+ |
| Rust | stable (via [rustup](https://rustup.rs/)) |
| Windows | x64 (primary target) |

For installers (MSI/NSIS), also install [WiX Toolset](https://wixtoolset.org/) and optionally [NSIS](https://nsis.sourceforge.io/).

## Quick start

```bash
# Clone the repository
git clone https://github.com/haseeb-engr/dc-showroom.git
cd dc-showroom

# Install dependencies
pnpm install

# Run in development mode
pnpm tauri dev
```

Default admin password on first run: **`6902`** — change it immediately in **Settings → Security**.

### Build production installer

```bash
pnpm tauri build
```

Installers are written to `src-tauri/target/release/bundle/`. See [docs/deployment/DEPLOYMENT_GUIDE.md](docs/deployment/DEPLOYMENT_GUIDE.md) for full distribution steps.

## Project structure

```
├── src/                 # React frontend
├── src-tauri/           # Rust backend (Tauri commands, MQTT, SQLite, auth)
├── public/              # Static assets
├── docs/
│   ├── book/            # Full project documentation (~34 chapters)
│   ├── guides/          # Feature guides (designer, widgets, digital twin, …)
│   ├── database/        # Schema and query reference
│   └── deployment/      # Build and install guide
├── tools/               # Lab helpers (MQTT test publisher, TwinCAT bridge example)
└── assets/              # Images and optional sound samples
```

## MQTT testing

Use the included test publisher to simulate sensor data without hardware:

```bash
cd tools
pip install -r requirements.txt
set MQTT_BROKER=127.0.0.1
python mqtt_test_publisher.py
```

Configure the broker address and topics in the app under **Settings**.

## Documentation

| Document | Description |
|----------|-------------|
| [docs/book/00_Table_of_Contents.md](docs/book/00_Table_of_Contents.md) | Complete technical book |
| [docs/book/01_Executive_Summary.md](docs/book/01_Executive_Summary.md) | Project overview |
| [docs/deployment/DEPLOYMENT_GUIDE.md](docs/deployment/DEPLOYMENT_GUIDE.md) | Installer and deployment |
| [docs/guides/DESIGNER_GUIDE.md](docs/guides/DESIGNER_GUIDE.md) | Dashboard designer |
| [docs/guides/DIGITAL_TWIN_GUIDE.md](docs/guides/DIGITAL_TWIN_GUIDE.md) | Engine-room digital twin |
| [docs/database/DATABASE_SCHEMA.md](docs/database/DATABASE_SCHEMA.md) | SQLite schema |

See [docs/README.md](docs/README.md) for the full documentation index.

## Data locations (installed app)

| Item | Path |
|------|------|
| Application | `%LOCALAPPDATA%\DC-Showroom\` |
| Database | `%APPDATA%\DC-Showroom\dc_showroom.sqlite` |
| UI sounds (optional) | `%APPDATA%\DC-Showroom\Sounds\` |

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE).

## Acknowledgments

Laboratory deployment and documentation developed for industrial energy transparency and digital-twin visualization research.
