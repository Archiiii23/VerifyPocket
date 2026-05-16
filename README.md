# CredentialPass (VerifyPocket)

**Your Digital Credential Passport**

Securely store, manage, and share your academic and professional achievements on the blockchain with CredentialPass.

## Overview

CredentialPass leverages blockchain technology to ensure that your credentials are tamper-proof, verifiable, and entirely under your control. 

## Technologies Used

This project is built with a modern full-stack web3 architecture:
- **Frontend**: React, Vite, TypeScript
- **UI/Styling**: Tailwind CSS, shadcn-ui, Framer Motion
- **Web3**: Wagmi, Viem
- **Backend**: Express.js, MongoDB (Mongoose)

## Getting Started

### Prerequisites
- Node.js (v18+ recommended)
- MongoDB (running locally or a connection string)
- npm or yarn

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Archiiii23/VerifyPocket.git
   cd VerifyPocket
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start the database:**
   If you have MongoDB installed locally, you can use the provided script:
   ```bash
   npm run db:start
   ```

4. **Environment Variables:**
   Create a `.env` file in the root directory and add the necessary variables for your MongoDB connection and any Web3 providers.

5. **Run the development server:**
   ```bash
   npm run dev
   ```
   This will start both the Vite client and the Express server concurrently.

## Scripts

- `npm run dev`: Starts the frontend and backend in development mode.
- `npm run build`: Builds the client for production.
- `npm run db:start`: Creates a local DB directory and starts `mongod`.

## Contributing

Feel free to open issues or submit pull requests for any bugs or feature enhancements.
