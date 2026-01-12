# Educational Content Marketplace Smart Contract

## Overview

A decentralized platform built on the Stacks blockchain that enables educators to monetize digital learning materials through blockchain-based transactions. The platform features automated royalty distribution, time-based access management, and transparent commission handling.

## Features

- Publish and manage educational content on-chain
- Automated payment distribution between educators and platform
- Time-limited access control for purchased materials
- Access extension mechanism for learners
- Configurable platform commission rates
- Comprehensive indexing for educators and learners

## Contract Architecture

### Core Components

**Educational Materials Storage**
- Stores metadata for all published content including title, description, price, and availability status
- Each material is assigned a unique identifier upon creation

**Educator Portfolio Index**
- Maps each educator to their list of published materials
- Supports up to 100 materials per educator

**Learner Purchase Records**
- Tracks all material purchases with timestamp and expiration data
- Implements time-based access control mechanism

**Learner Library Index**
- Maintains a list of all materials acquired by each learner

## Constants

- **Maximum Items Per Educator**: 100 materials
- **Access Duration**: 90,000 blocks (approximately 6 months)
- **Default Platform Fee**: 2.5% (250 basis points)
- **Maximum Commission**: 25% (2,500 basis points)

## Public Functions

### For Educators

**publish-material**
```clarity
(publish-material (title (string-ascii 100)) 
                 (description (string-utf8 500)) 
                 (price uint) 
                 (category (string-ascii 50)))
```
Publishes new educational content to the marketplace. Returns a unique material identifier.

**modify-material**
```clarity
(modify-material (material-id uint)
                (title (string-ascii 100))
                (description (string-utf8 500))
                (price uint)
                (category (string-ascii 50)))
```
Updates metadata for existing materials. Only the original creator can modify their content.

**remove-material**
```clarity
(remove-material (material-id uint))
```
Deactivates material from marketplace. Available to both creator and platform administrator.

### For Learners

**purchase-material**
```clarity
(purchase-material (material-id uint))
```
Purchases access to educational content. Automatically distributes payment between educator and platform, then grants time-limited access.

**extend-material-access**
```clarity
(extend-material-access (material-id uint))
```
Extends access period for previously purchased materials by the standard duration.

### For Platform Administrator

**update-platform-fee**
```clarity
(update-platform-fee (new-percentage uint))
```
Modifies the platform commission rate. Percentage is specified in basis points (100 = 1%).

**transfer-platform-revenue**
```clarity
(transfer-platform-revenue (amount uint))
```
Withdraws accumulated platform fees to administrator address.

## Read-Only Functions

**get-material-details**
```clarity
(get-material-details (material-id uint))
```
Retrieves complete information about a specific material.

**get-educator-materials**
```clarity
(get-educator-materials (educator principal))
```
Returns list of all materials published by an educator.

**get-learner-materials**
```clarity
(get-learner-materials (learner principal))
```
Returns list of all materials acquired by a learner.

**has-active-access**
```clarity
(has-active-access (learner principal) (material-id uint))
```
Checks if a learner currently has valid access to a material.

**is-material-available**
```clarity
(is-material-available (material-id uint))
```
Determines if a material is currently available for purchase.

**get-purchase-information**
```clarity
(get-purchase-information (learner principal) (material-id uint))
```
Retrieves purchase details including timestamps and expiration.

**has-purchased-material**
```clarity
(has-purchased-material (learner principal) (material-id uint))
```
Checks if a learner has ever purchased a specific material.

## Error Codes

- **ERR-UNAUTHORIZED-ACCESS (100)**: Caller lacks required permissions
- **ERR-RESOURCE-NOT-FOUND (101)**: Material or record does not exist
- **ERR-DUPLICATE-ENTRY (102)**: Attempting to create duplicate entry
- **ERR-PERMISSION-DENIED (103)**: Insufficient permissions for operation
- **ERR-INSUFFICIENT-FUNDS (104)**: Insufficient STX balance for transaction
- **ERR-INVALID-PRICE (105)**: Price validation failed
- **ERR-CONTENT-UNAVAILABLE (106)**: Material is inactive or unavailable
- **ERR-INVALID-INPUT (107)**: Input parameter validation failed

## Payment Distribution

When a learner purchases material:
1. Platform commission is calculated based on current fee percentage
2. Remaining amount is transferred to educator
3. Both transfers must succeed for purchase to complete
4. Access is granted for the standard duration period

## Access Management

- Access is granted in blocks (Stacks blockchain height)
- Default duration is 90,000 blocks
- Access can be extended for additional periods
- Expiration is checked against current block height
- Extensions maintain the original purchase date

## Security Considerations

- Only material creators can modify their content
- Platform administrator privileges are limited to fee adjustment and revenue withdrawal
- All payments are atomic (both transfers must succeed)
- Input validation on all public functions
- Access control implemented through principal verification

## Deployment

The contract deployer automatically becomes the platform administrator. This role cannot be transferred after deployment.

## Limitations

- Educators can publish maximum 100 materials
- Learners can acquire maximum 100 materials
- Title limited to 100 ASCII characters
- Description limited to 500 UTF-8 characters
- Category limited to 50 ASCII characters
- Platform commission capped at 25%

## Usage Example

Publishing content:
```clarity
(contract-call? .marketplace publish-material 
  "Introduction to Blockchain" 
  u"Complete guide covering blockchain fundamentals" 
  u1000000 
  "Technology")
```

Purchasing material:
```clarity
(contract-call? .marketplace purchase-material u1)
```

Checking access:
```clarity
(contract-call? .marketplace has-active-access tx-sender u1)
```