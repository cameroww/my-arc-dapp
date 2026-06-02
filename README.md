# My Arc DApp

This repository contains a basic smart contract deployed on the **Arc Testnet**. The project is designed to store and retrieve a single number on the blockchain using Solidity.

## Project Structure

- `SimpleStorage.sol`: The main Solidity smart contract that handles data storage and retrieval.
- `README.md`: Project documentation and setup guide.

## Smart Contract Features

- **store(uint256 _number)**: A public function that allows users to save a number on the blockchain and emits a `NumberUpdated` event.
- **retrieve()**: A public view function that returns the currently stored number without costing any gas.

## How to Deploy on Arc Testnet

1. Copy the code from `SimpleStorage.sol`.
2. Open [Remix IDE](https://remix.ethereum.org/).
3. Create a new file named `SimpleStorage.sol` and paste the code.
4. Go to the **Solidity Compiler** tab and click **Compile SimpleStorage.sol**.
5. Go to the **Deploy & Run Transactions** tab.
6. Change the Environment to **Injected Provider - MetaMask** (Make sure your wallet is connected to the Arc Testnet).
7. Click **Deploy** and confirm the transaction in MetaMask.

## License

This project is licensed under the MIT License.
