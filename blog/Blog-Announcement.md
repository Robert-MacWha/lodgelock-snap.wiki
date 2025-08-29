# Keep Your Keys Off Your Desktop: Introducing Lodgelock

You use a hot wallet, right? Keep a few tokens on your desktop, in metamask or phantom. It’s convenient: a few clicks and you’re signing transactions. Pulling out a hardware wallet every time feels like too much effort. I know the feeling - I have a hardware wallet, but it mostly sits unused.

The problem is: convenience comes at a cost. In 2024, SEAL911 handled over 1,400 security incidents with private key theft ranking as the #2 most common attack. Almost every case involved desktop wallets, where private keys sit in browser memory. Good for users and, unfortunately, good for attackers.

So I built something I'd actually use: Lodgelock, a MetaMask Snap that keeps your private keys on your phone while letting you use MetaMask as normal. It's been my primary keystore for about a month now helping me build, trade, and interact with crypto more securely.

## The Desktop Hot Wallet Problem

Browser wallets store private keys in desktop memory for quick access. Convenient! Inconveniently, modern infostealers like LummaC2 can easily extract keys from these wallets without breaking encryption. If your wallet is unlocked, your keys are exposed.

Mobile devices are harder targets. Apps run in sandboxes, access to sensitive data requires user approval, and biometric authentication is common. Mobile malware does exist (Crocodilus, Sparkkitty), but it’s far less common than desktop attacks.

## How Lodgelock Works

### Demo Video

https://github.com/user-attachments/assets/0bc44820-ecd2-4c23-88c3-a36e176138f6

### Architecture Overview

```mermaid
sequenceDiagram
    participant D as Snap
    participant M as Companion App
    participant U as User
    
    D->>D: Construct transaction
    D->>M: Send signing request
    M->>U: Buzz! Show transaction details
    U->>M: Review and approve with biometric
    M->>M: Sign transaction
    M->>D: Return signed transaction
```

Lodgelock splits wallet functionality across two devices:

1. **MetaMask Snap** (desktop): Proxies signature requests from metamask to the companion app
2. **Companion App** (mobile): Securely stores private keys & signs requests

When you need to sign a transaction:
- MetaMask automatically sends the request to your phone
- Your phone asks for biometric approval  
- The request is signed locally - your keys never leave the device
- The signed transaction goes back to MetaMask and completes

It’s about 30 seconds slower than a normal hot wallet, but keeps your keys off your computer entirely.

### Not a Hardware Wallet Replacement

Let me be clear: if you're already using a Hardware wallet consistently, keep doing that. They're the gold standard.

Lodgelock is for people like me who *should* use hardware wallets, but default to hot wallets because convenience wins. It's a practical middle ground - 80% of hardware wallet security with 20% of the effort.

Only 2.5% of crypto users actually use hardware wallets, often because of cost or friction. But almost everyone has a phone.

## Design Principles

I didn't set out to make Lodgelock, just to find a solution. But after looking at the other apps, I realized none of them met my needs. I don't want a fancy MPC program, or something that relies on a third party if I ever want to recover my account. I wanted something simple, portable, and entirely under my control:
- **Standard Seed Phrases**: No proprietary recovery schemes or MPC complexity. Lodgelock generates a standard 12-word seed phrase that works with any wallet. Want to switch? Just export your seed phrase.
- **Biometric Requirements**: Every operation touching private keys requires biometric approval. No session-based authentication that persists after unlock. If you're not there, I'm not signing.
- **Encrypted Communication**: The Snap and mobile app establish a shared secret during QR code pairing. All messages are encrypted to prevent man-in-the-middle attacks or snooping by yours truly.
- **Multiple Device Support**: One mobile app can pair with multiple desktop clients. Different computers, different wallet instances, all talking to the same keystore.
- **Customization**: You know your security needs better than I do. If you don't feel comfortable using my firebase instance, switch it. If you want to make a client or server implementation, go ahead. Wallets have an unfortunate lack of user choice, I'm trying to play my part.

## Comparison with Alternatives

| Approach | Signing Time | Key Security | Backup Method | Cost |
|----------|--------------|--------------|---------------|------|
| **Browser Extensions** | ~30 seconds | Low (keys in memory) | Seed phrase | Free |
| **Lodgelock** | ~1 minute | Medium (keys on mobile) | Seed phrase | Free (smartphone) |
| **WalletConnect** | 1-2 minutes | Medium (keys on mobile, app-dependent) | App-specific | Free |
| **Hardware Wallets** | 2-5 minutes | High (secure element) | Seed phrase | $70-$500 |

## Development Roadmap

Lodgelock is open source and actively developed, but not yet production-ready. Here's the path forward:

- Now: MVP feature completion and community feedback
- September 2025: Apply for MetaMask Grants DAO funding to cover security audit costs
- Post-audit: Production release with v1.0.0 
- Future: CLI tools, integration with more wallets

The grant application reflects my commitment to proper security practices. I won't call Lodgelock production-ready until it's been professionally audited or I get the go-ahead from Vitalik.

## Beyond MetaMask

While Lodgelock currently works as a MetaMask Snap, the architecture is wallet-agnostic. The goal is to create a standardized signing layer that works across multiple wallet ecosystems, giving users consistent security benefits regardless of platform. Imagine being able to try new wallet UIs without trusting them with your private keys, or being able to quickly send a quick transaction from a friend's computer. Ultimately, I want to help decouple the secure elements in crypto from the frontend.

## Try Lodgelock

Lodgelock is currently in development and requires local setup to test (a MetaMask limitation for Snaps). I strongly recommend avoiding significant funds until the audit is complete. The codebase is fully open source, so you can review the implementation, suggest improvements, or contribute to development.

**Get Started:**
- [Watch Demo Video](https://lodgelock.org) - 2-minute walkthrough of the signing process  
- [GitHub Repository](https://github.com/Robert-MacWha/lodgelock-snap) - Full source code and local setup instructions
- [Join the Waitlist](https://lodgelock.org#email-signup) for production updates

I built Lodgelock because I was tired of choosing between security and usability. If you're in the same boat: caring about security but finding hardware wallets too cumbersome for daily use, maybe you'll also find it useful.

The future of wallet security doesn't have to mean carrying extra hardware or accepting desktop key exposure. Sometimes the best solution is the one you'll actually use.