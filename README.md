# CredentialPass (VerifyPocket)

**Your Digital Credential Passport**

Securely store, manage, and share your academic and professional achievements on the blockchain with CredentialPass.

## Overview

CredentialPass leverages blockchain technology to ensure that your credentials are tamper-proof, verifiable, and entirely under your control. It features a full-stack architecture with a React frontend and an Express backend, integrating with MongoDB for data persistence and Web3 technologies for blockchain interaction.

## Features

- **Admin Dashboard**: Manage credentials, view system logs, and manage institutions.
- **Student Dashboard**: View personal profile and credentials.
- **Verifier**: Publicly verify credentials using a unique hash.
- **Web3 Integration**: Uses Wagmi and Viem for blockchain interactions.

## Technologies Used

This project is built with a modern full-stack web3 architecture:

- **Frontend**: React, Vite, TypeScript
- **UI/Styling**: Tailwind CSS, shadcn-ui, Framer Motion, Lucide React
- **Web3**: Wagmi, Viem
- **Backend**: Express.js (Node.js)
- **Database**: MongoDB (Mongoose)

## Project Structure

- `src/server.ts`: Express backend server handling API requests.
- `src/pages/`: Frontend pages (Landing, Dashboards, Verifier).
- `src/components/`: Reusable UI components (shadcn-ui).
- `src/config/`: Configuration files (Wagmi, Admin).

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- MongoDB (running locally or a connection string)
- npm or yarn

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Archiiii23/VerifyPocket.git
   cd VerifyPocket/VerifyPocket
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Environment Variables:**
   Create a `.env` file in the project root directory and add the following variables:
   ```env
   PORT=3001
   MONGODB_URI=your_mongodb_connection_string
   ADMIN_WALLET_ADDRESS=your_admin_wallet_address
   ```

4. **Start the database:**
   If you have MongoDB installed locally, you can use the provided script:
   ```bash
   npm run db:start
   ```

5. **Run the development server:**
   ```bash
   npm run dev
   ```
   This will start both the Vite client and the Express server concurrently.

## Scripts

- `npm run dev`: Starts the frontend and backend in development mode.
- `npm run dev:client`: Starts only the frontend (Vite).
- `npm run dev:server`: Starts only the backend server.
- `npm run build`: Builds the client for production.
- `npm run db:start`: Creates a local DB directory and starts `mongod`.

## Contributing

Feel free to open issues or submit pull requests for any bugs or feature enhancements.
