# Community Composting Network Smart Contract

A decentralized community composting network built on the Stacks blockchain that coordinates organic waste processing and distributes reward tokens to participants.

## Overview

The Community Composting Network enables communities to track and incentivize organic waste composting through a token-based reward system. The contract manages composting sites, waste submissions, processing verification, and automatic token distribution.

## Features

### Core Functionality
- **Composting Site Management**: Register and manage composting facilities
- **Waste Submission Tracking**: Submit organic waste with weight and type verification
- **Automatic Token Rewards**: Earn compost tokens based on waste contribution
- **Processing Verification**: Site operators verify and process waste submissions
- **User Statistics**: Track individual contribution history and reputation

### Token Economics
- **Compost Tokens**: Fungible tokens rewarded for waste contributions
- **Dynamic Rates**: Configurable token-per-kilogram reward rates
- **Burn Mechanism**: Users can burn tokens for special benefits

## Contract Architecture

### Data Structures

#### Composting Sites
```clarity
{
  operator: principal,
  location: string,
  capacity-kg: uint,
  current-load-kg: uint,
  is-active: bool,
  certification-level: uint,
  created-at: uint
}
```

#### Waste Submissions
```clarity
{
  submitter: principal,
  site-id: uint,
  weight-kg: uint,
  waste-type: string,
  submission-time: uint,
  processing-status: string,
  tokens-earned: uint,
  verified: bool
}
```

#### User Statistics
```clarity
{
  total-submissions: uint,
  total-weight-kg: uint,
  total-tokens-earned: uint,
  reputation-score: uint
}
```

## Key Functions

### Administrative Functions
- `add-site-operator`: Authorize new composting site operators
- `remove-site-operator`: Remove operator authorization
- `set-token-rate`: Update token reward rates

### Site Management
- `register-composting-site`: Register new composting facility
- `update-site-status`: Activate/deactivate sites
- `update-site-capacity`: Modify site processing capacity

### Waste Processing
- `submit-waste`: Submit organic waste for processing
- `verify-waste-submission`: Verify and approve submissions
- `update-processing-status`: Track processing progress
- `complete-processing`: Mark waste as fully processed

### Token Operations
- `transfer-tokens`: Transfer compost tokens between users
- `burn-tokens`: Burn tokens for special benefits
- `get-token-balance`: Check user token balance

## Usage Examples

### Registering a Composting Site
```clarity
(register-composting-site "Downtown Community Garden" u1000 u3)
```

### Submitting Waste
```clarity
(submit-waste u1 u25 "kitchen-scraps")
```

### Verifying Submission
```clarity
(verify-waste-submission u1)
```

## Error Codes

- `u100`: Owner-only function called by non-owner
- `u101`: Resource not found
- `u102`: Insufficient balance or capacity
- `u103`: Invalid amount provided
- `u104`: Resource already exists
- `u105`: Not authorized for this operation
- `u106`: Invalid status for operation

## Security Features

- **Role-Based Access**: Separate permissions for owners and operators
- **Capacity Limits**: Sites cannot exceed processing capacity
- **Double-Verification**: Prevents duplicate token minting
- **Status Validation**: Ensures proper workflow progression

## Deployment Requirements

### Prerequisites
- Stacks blockchain network access
- Clarity CLI for contract deployment
- Sufficient STX for transaction fees

### Configuration
1. Deploy contract to Stacks network
2. Set initial token reward rate
3. Register authorized site operators
4. Register initial composting sites

## Testing

The contract includes comprehensive error handling and validation checks. Test scenarios should cover:

- Site registration and management
- Waste submission workflows
- Token minting and transfers
- Access control enforcement
- Capacity limit enforcement

## Integration

### Frontend Integration
The contract provides read-only functions for building user interfaces:
- `get-site-info`: Display composting site details
- `get-user-stats`: Show user contribution history
- `get-token-balance`: Display token holdings

### API Endpoints
Key functions for external system integration:
- Waste submission tracking
- Token balance queries
- Site capacity monitoring
- Processing status updates

## Governance

The contract owner has administrative privileges including:
- Managing site operators
- Adjusting token reward rates
- System maintenance and upgrades

## Environmental Impact

This system promotes sustainable waste management by:
- Incentivizing organic waste diversion from landfills
- Supporting community composting initiatives
- Tracking environmental impact through verifiable metrics
- Creating economic incentives for environmental stewardship

## Future Enhancements

Potential upgrades include:
- NFT certificates for major contributors
- Cross-chain token compatibility
- AI-powered waste classification
- Carbon credit integration
- Mobile app connectivity

## License

This smart contract is provided as-is for community use. Ensure proper testing and security audits before production deployment.

## Support

For technical support or feature requests, please refer to the project documentation or community forums.