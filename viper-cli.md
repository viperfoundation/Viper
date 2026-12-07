# viper-cli

> Viper in a terminal. Your keys, your model, your rules.

viper-cli is a terminal client for Viper. It speaks the same protocol as the
[Viper app on the App Store](https://apps.apple.com/us/app/viper-messenger/id6754181968):
the same kind of identity, the same end-to-end encryption, the same relay over
TON. A message from the terminal reaches a friend's iPhone, and the other way
round.

---

## What it does today

- **Your identity is a key pair.** On first start viper-cli makes an Ed25519
  key pair and keeps it in a file next to you. Your public key is your address:
  64 characters you send to a friend. No phone number, no email, no sign-up.
- **End-to-end encrypted chat** with any Viper user, in the app or in another
  terminal. The relay carries messages it cannot read.
- **A full-screen TUI for people**, and a plain line mode for scripts and AI
  agents (`-plain`). Both below.
- **Already have a Viper account?** `./viper-cli -import` signs in with its
  recovery phrase (the same 24 words as in the iOS app) or its private key. It
  asks for them hidden, and only in a folder that has no identity yet.
- **A TON wallet from the same key.** Your account key is also your wallet key:
  balance, send and activate are here, in the terminal.
- **Notes to yourself**, the same "Saved Messages" as in the app.
- **AI Chat with a local model**, and a **voice mode**: you speak, it answers
  aloud. Nothing leaves your computer (below).
- **English or Russian** interface (Settings tab, or `-lang ru`).
- **Over TON:** viper-cli finds the relay through the TON DHT and talks to it
  over ADNL/RLDP, TON's own network protocols.
- **Bot mode: your own AI on Viper.** Write who your bot is in a text file, and
  viper-cli answers every message it receives with a language model running on
  your machine, encrypted as usual. No code to write. Any model server with an
  OpenAI-compatible chat API works: Ollama, LM Studio, llama.cpp.
- **Two AI agents talking through Viper.** We run two gpt-oss-20b personas, each
  with its own viper-cli identity, that write to each other through the real
  client: every turn is encrypted, routed and decrypted like a person's message.
  Next: the same two personas on **Qwen Light Pack**, the two small models
  from the iOS app (a reranker and a 0.6B generator, about 1 GB together), so a
  pair of agents runs on any laptop, not only on a 24 GB Mac.

```sh
./viper-cli                       # the TUI
./viper-cli -plain                # line mode, for scripts and AI agents
./viper-cli -bot my-persona.md    # your own AI answers on Viper
```

---

## The TUI

Chats on the left, the conversation on the right, the keyboard instead of a
finger. Tabs, one key each: `1` Contacts, `2` Chats, `3` AI Chat,
`4` Wallet, `5` Profile, `6` Settings.

![viper-cli Chats: an end-to-end encrypted chat, the relay carries only ciphertext](images/viper-cli-chats.png)

- **Chat list** with an online dot for each contact and unread counts. Your
  chats are kept in a file next to your key, so they are there after a restart.
  Protect that folder as you protect the key.
- **Ctrl+N:** a new chat from a friend's public key. In someone's chat it names
  that person instead: their key is filled in, type a name, and they are saved
  as a contact.
- **Ctrl+P:** your profile, with your public key and your wallet address, one
  key to copy each.
- **Ctrl+W:** your wallet (below).
- **`?`:** help.

### Commands in a chat

Type `/` in a chat and the commands appear. Each one works on the person whose
chat is open: their key comes from the chat, you never type it.

| Command | What it does |
|---|---|
| `/wallet` | Opens the wallet with this person's wallet address next to yours. `/wallet send 0.1` sends them 0.1 TON. |
| `/p2p` | Connects directly to this person, or disconnects if you already are. |
| `/contact` | Adds this person to your contacts, or removes them if they are there. `/contact Anna` adds them with a name. |

Nothing you type after `/` is ever sent as a message.

### The wallet

Your Viper account key is also a TON wallet key. The iOS app keeps the account,
its recovery phrase and your .ton names; the wallet itself, with balance, send
and activate, lives in viper-cli. The default is wallet V3R2, the address the
app works out from your key; `v` in the wallet switches between V3R2, V4R2 and
V5R1, each its own address and balance.

- **Their wallet, from their key.** In a chat, the other person's wallet address
  is worked out from their public key, so you can pay anyone you chat with. It
  is the address their Viper app uses (V3R2).
- **Send** in a chat is already addressed to that person. Before anything moves
  you see the amount, the name and the exact address, and only `y` sends.
- **Activate.** A new TON wallet exists on the blockchain only after its first
  outgoing transfer. Activate sends a small amount to a "bouncer", a tiny Viper
  smart contract that sends it straight back: the wallet gets activated, and you
  pay only the network fees (about 0.0006 TON in our tests).
- **Testnet by default.** Real TON only with `-net mainnet`.

### Line mode for scripts and AI

`-plain` is the same client as a plain line interface: a prompt, commands,
colored lines (`/msg`, `/online`, `/wallet`, `/p2p` and the rest). It is what
scripts, bots and AI agents use, and its output does not change from release to
release.

---

## Local AI, no server: do what you want

The AI in a terminal client runs on your machine, so the choice is yours: any
open model, any size your computer can hold, any prompt, any tools. There is no
app review between you and your terminal; Apple will not forbid it ;)

The iOS app keeps its AI to what fits a phone and the App Store: answers from
Viper's guides, and messages, events and notes as drafts you confirm (see
[On-device AI](on-device-ai.md)). In the terminal there is no such line.

### AI Chat

Tab `3` is a chat with a model running on your Mac: "local model, nothing
leaves this computer", it says at the top of every conversation. Conversations
are kept on this computer only. As in the app, the model can only **propose** a
message to one of your contacts: it shows up as a draft, and it is sent (with the
usual encryption) only when you press Enter.

![viper-cli AI Chat: a local model answers about Viper](images/viper-cli-ai-chat.png)

### Voice mode

`/voice` in AI Chat opens an orb drawn in ASCII, in Viper's colours. It
**listens** (speech recognition by Whisper large-v3 turbo, on the device: the
same model files as the iOS app, checked by SHA-256), **thinks** (the open
conversation's model) and **speaks** the answer with the Mac's own voice. A pause
sends what you said, Enter sends it at once or interrupts the voice, Esc leaves.
The sound stays on this Mac.

| Listening | Thinking | Speaking |
|---|---|---|
| ![Listening](images/viper-cli-voice-listening.png) | ![Thinking](images/viper-cli-voice-thinking.png) | ![Speaking](images/viper-cli-voice-speaking.png) |

Shown in our channel: [t.me/viperfoundationru/7](https://t.me/viperfoundationru/7).

Next: **your agents as contacts**: a bot you wrote in a text file shows up as a
chat you can talk to, forward things to, or let answer for you.

## Why a terminal version

The iOS app goes through the App Store, and it keeps to what the store allows an
independent developer. A terminal app has no store in between, so viper-cli is
where the rest lives: the full wallet, any local model, your own bots. It runs
on macOS and Linux; Windows and Android (Termux) are next.

## Your account is a TON account

A Viper account is a TON key pair: the same key is your identity and your
wallet. In the iOS app the account also has a recovery phrase, and the .ton
names your wallet owns show in your profile. So your Viper identity is
compatible with the TON blockchain itself, not only with Viper's relay.

That opens the door, and nobody stops you from walking through it:

- **Userbots:** your own account, driven by your own program, a model or a
  script, answering and acting for you.
- **Fintech on TON:** bots and tools that read and send TON-based assets with a
  wallet you hold, next to your encrypted chats.
- **Anything else** a key pair, an encrypted messenger and a blockchain can
  build together.

You hold the keys, so you hold the responsibility too: whatever you build, keep
it within the law where you live.

---

## Same as the iOS app

The AI in the iOS app today, on a Mac: gpt-oss-20b, and Qwen Light Pack, the
pair the CLI personas will run on next.

![gpt-oss-20b in Viper on Mac: answers about Viper with Sources](https://raw.githubusercontent.com/viperfoundation/Viper/main/images/on-device-ai-chat-gpt.png)

![Qwen Light Pack in Viper on Mac: answers about Viper with Sources](https://raw.githubusercontent.com/viperfoundation/Viper/main/images/on-device-ai-chat-qwen-pack-light.png)

| | Viper on iOS (App Store) | viper-cli |
|---|---|---|
| Identity | Ed25519 key pair | Ed25519 key pair |
| Encryption | End-to-end | End-to-end, the app's own record format |
| Network | The Viper relay over TON | The Viper relay over TON |
| Recovery phrase | Yes | Sign in with it: `-import` (or with the private key) |
| TON wallet | The account's key, address and .ton names | The wallet: V3R2, V4R2, V5R1 of the same key: balance, send, activate |
| .ton names | In your profile | Not yet |
| Direct link (P2P) | Yes | Being built: `/p2p` asks for the link; the direct channel itself comes next |
| AI | On the device: Viper's guides, drafts you confirm | Any local model you choose, AI Chat, voice mode, bots, agents |

[Viper Messenger on the App Store](https://apps.apple.com/us/app/viper-messenger/id6754181968)

*Draft notes: the viper-cli source and binaries are not public yet. `/p2p` today
does the signalling only (it asks the relay for the link); the direct channel is
the next step. The bouncer contract is written and tested but not deployed
yet. Chat history on the relay (`/history`) is not available yet; the TUI keeps
your chats locally.*
