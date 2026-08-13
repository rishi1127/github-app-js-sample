# Installation Guide

This guide will help you set up and install the GitHub App JavaScript Sample.

## Prerequisites

- Node.js (version 14 or higher)
- npm (comes with Node.js)
- A GitHub account
- A GitHub App (or create one following the GitHub documentation)

## Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/rishi1127/github-app-js-sample.git
   cd github-app-js-sample
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   - Copy `.env.sample` to `.env`
   - Fill in your GitHub App credentials:
     - `APP_ID`: Your GitHub App ID
     - `PRIVATE_KEY`: Your GitHub App private key
     - `WEBHOOK_SECRET`: Your webhook secret

4. **Start the application**
   ```bash
   npm start
   ```

5. **Verify installation**
   - The application should be running on the configured port
   - Check the logs for any errors

## Troubleshooting

If you encounter any issues during installation, please refer to the [SUPPORT.md](SUPPORT.md) file or open an issue on GitHub.
