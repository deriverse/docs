# Deriverse Documentation

Official documentation for Deriverse - the next-generation Solana trading protocol for spot, perpetuals, and options.

## Documentation Structure

```
docs/
├── index.mdx                    # Landing page
├── quickstart.mdx               # Getting started guide
├── trading/                     # Trading guides
│   ├── spot.mdx                 # Spot trading
│   ├── perpetuals.mdx           # Perpetual swaps
│   ├── liquidity-pools.mdx      # LP token management
│   └── order-types.mdx          # Order type reference
├── account/                     # Account management
│   ├── wallet-setup.mdx         # Wallet connection
│   ├── deposits-withdrawals.mdx # Funding your account
│   ├── portfolio.mdx            # Portfolio overview
│   └── vault-mode.mdx           # Advanced security
└── reference/                   # Technical reference
    ├── concepts.mdx             # DLS, OPE, PSO explained
    ├── interface.mdx            # UI guide
    └── rpc-settings.mdx         # RPC configuration
```

## Development

Install the [Mintlify CLI](https://www.npmjs.com/package/mint) to preview documentation locally:

```bash
npm i -g mint
```

Run the development server:

```bash
mint dev
```

View your local preview at `http://localhost:3000`.

## Publishing Changes

Changes pushed to the default branch are automatically deployed to production via the Mintlify GitHub integration.

## Documentation Sources

This documentation is based on:
- **Deriverse Investment Memo** - Protocol architecture and concepts
- **QA Test Cases** - User workflow guides derived from test specifications

## Need Help?

### Troubleshooting

- Run `mint update` to ensure you have the latest CLI version
- Verify `docs.json` is valid if pages show 404

### Resources

- [Mintlify Documentation](https://mintlify.com/docs)
- [Deriverse Website](https://deriverse.io)
