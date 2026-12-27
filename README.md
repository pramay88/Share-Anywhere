# Share-Anywhere

<p align="center">   <strong>Seamless file sharing across devices.</strong>   <br />   A hybrid file-sharing platform combining peer-to-peer communication and cloud infrastructure.   <br /><br />   <a href="[https://share-anywhere.vercel.app/](https://share-anywhere.vercel.app/)">Live Demo</a> ·   <a href="API_DOCUMENTATION.md">API Documentation</a> ·   <a href="[https://github.com/pramay88/Share-Anywhere/issues](https://github.com/pramay88/Share-Anywhere/issues)">Report an Issue</a> </p>

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Testing](#testing)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## About

**Share-Anywhere** is a browser-based file-sharing platform designed to simplify transferring files between devices.

It combines WebRTC-based peer-to-peer communication with cloud-backed file storage and delivery, providing a unified cross-device sharing experience.

## Features

- Cross-device file sharing through a web browser.
- Peer-to-peer communication using WebRTC and PeerJS.
- Cloud-backed file storage and delivery using Cloudinary.
- Shareable and custom share codes.
- Configurable share expiration and single-use shares.
- Backend-generated signed upload parameters.
- API authentication and rate limiting.
- Automatic cleanup of expired shares.

## Tech Stack

| Category      | Technologies                              |
| ------------- | ----------------------------------------- |
| Frontend      | React, TypeScript, Vite                   |
| Styling       | Tailwind CSS, Radix UI                    |
| Backend       | Node.js, Express                          |
| Database      | Firebase Firestore                        |
| Cloud Storage | Cloudinary                                |
| Communication | WebRTC, PeerJS                            |
| Validation    | Zod                                       |
| Testing       | Vitest, React Testing Library, Playwright |
| Deployment    | Vercel                                    |

## Architecture

Share-Anywhere uses a hybrid architecture combining browser-based peer-to-peer communication and cloud-backed file-sharing workflows.

```mermaid
flowchart TB
    U[User / Browser]

    subgraph Client
        UI[React Application]
        P2P[PeerJS / WebRTC]
    end

    subgraph Backend
        API[Express API]
        SM[Share Management]
    end

    subgraph Services
        DB[(Firebase Firestore)]
        CDN[Cloudinary]
    end

    U --> UI
    UI <--> P2P
    UI <--> API
    API --> SM
    SM <--> DB
    UI --> CDN
```

For API endpoints and request/response specifications, see [API_DOCUMENTATION.md](./API_DOCUMENTATION.md).

## Getting Started

### Prerequisites

- Node.js
- npm
- Firebase project
- Cloudinary account

### Installation

```bash
git clone https://github.com/pramay88/Share-Anywhere.git

cd Share-Anywhere

npm install
```

### Environment Configuration

Create a `.env` file using `.env.example` and configure the required Firebase, Cloudinary and application environment variables.

Never commit credentials or private API keys.

### Development

```bash
npm run dev
```

### Production Build

```bash
npm run build
```

## Testing

The project uses Vitest, React Testing Library and Playwright.

```bash
npm run test
npm run test:e2e
```

Refer to `package.json` for the complete list of available scripts.

## Contributing

Contributions, bug reports and feature requests are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement and test your changes.
4. Submit a Pull Request with a clear description.

For contribution guidelines, see [CONTRIBUTING.md](./CONTRIBUTING.md).

## Author

**Pramay Wankhade**

- GitHub: [@pramay88](https://github.com/pramay88)
- Portfolio: [pramaywankhade.vercel.app](https://pramaywankhade.vercel.app/)

## License

Distributed under the MIT License. See [LICENSE](./LICENSE) for details.

---

<p align="center">
&#x20; If you find Share-Anywhere useful, consider giving it a ⭐.
</p>
