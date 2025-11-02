# NFT Royalty Splitter

## Overview

An automated royalty distribution system for NFT creators and collaborators built on the Stacks blockchain using Clarity smart contracts.

## Description

The NFT Royalty Splitter provides a decentralized solution for automatically distributing royalty payments among multiple stakeholders in NFT projects. This system ensures transparent, immutable, and fair distribution of secondary sale royalties to all contributors, including artists, developers, marketers, and other collaborators.

## Features

- **Automated Distribution**: Automatically splits royalty payments based on predefined percentages
- **Multi-Stakeholder Support**: Manages payments for unlimited number of collaborators
- **Transparent Tracking**: On-chain record of all distributions and stakeholder shares
- **Flexible Configuration**: Adjustable royalty percentages for each stakeholder
- **Secure Payments**: Trustless distribution using smart contract logic
- **Audit Trail**: Complete history of all royalty payments and distributions

## Smart Contracts

### royalty-distributor

The core contract that manages royalty percentages and automatically splits payments among stakeholders.

**Key Functionality:**
- Register stakeholders with their respective royalty percentages
- Process incoming royalty payments
- Distribute funds proportionally to all stakeholders
- Track payment history and balances
- Update stakeholder information as needed

## Use Cases

- **NFT Collections**: Split royalties among artists, designers, and project managers
- **Collaborative Art**: Distribute earnings fairly among multiple creators
- **Music NFTs**: Share royalties between musicians, producers, and labels
- **Gaming Assets**: Split revenue from in-game item sales among developers

## Technology Stack

- **Blockchain**: Stacks
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet

## Getting Started

### Prerequisites

- Clarinet installed
- Stacks wallet
- Basic understanding of Clarity smart contracts

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd nft-royalty-splitter

# Check contracts
clarinet check

# Run tests
clarinet test
```

## Contract Usage

### Registering Stakeholders

Add stakeholders with their royalty percentages (must sum to 100%).

### Processing Payments

Send royalty payments to the contract, which automatically distributes to all registered stakeholders.

### Claiming Distributions

Stakeholders can claim their accumulated royalty shares at any time.

## Security Considerations

- All royalty percentages are validated to ensure they sum to 100%
- Only authorized addresses can modify stakeholder configurations
- Funds are held securely in the contract until claimed
- All transactions are recorded on-chain for transparency

## Development

### Testing

```bash
clarinet test
```

### Deployment

```bash
clarinet deploy
```

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

MIT License

## Support

For questions or support, please open an issue in the repository.
