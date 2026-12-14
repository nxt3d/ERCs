---
eip: XXXX
title: Verified Agents
description: Lets a registered agent store its verified signing keys onchain, so anyone can check its signed actions.
author: Prem Makeig (@nxt3d)
discussions-to:
status: Draft
type: Standards Track
category: ERC
created: 2026-12-13
requires: 7930, 8004, 8119, 8217
---

## Abstract

This standard allows registered agents to store a key directory URL, a key ID and a signature made with that key onchain. A client can use these records to check that a signed request comes from a verified agent. The request can be any agent action, such as a message, submitted work, a code commit or a payment. It works with [ERC-8004](./eip-8004.md) agents that are bound to a token, an account or a contract under [ERC-8217](./eip-8217.md), and it identifies each agent by its Universal Binding Identifier (UBID).

## Motivation

Agents can do real work, and many have their own wallets. Yet the people and services they deal with often need to know who is behind them. A business may have to know who it is paying to follow laws and regulations. Someone who hires an agent for a job wants to know who did the work, and a website wants to know which agents to let in. For an agent, that means the person or company that owns it.

Owners need a way to prove who they are without revealing private information. Several industry standards now support this. The owner verifies their identity with a provider, such as a card network, and the provider then vouches for the owner's agent. The agent signs each HTTP request as described in RFC 9421. The provider publishes the agent's public key in a key directory, so anyone can check the signature.

These key directories live offchain, so nothing yet ties a verified key to an onchain agent. This ERC adds that link. The agent's owner stores the directory URL and key ID in the agent's onchain metadata, with a signature that shows the key belongs to that agent. A client that receives a signed request can look up those records and check the signature against the directory. The client never learns who the owner is.

Agents sign many kinds of actions this way:

- **Work:** asking for a job, or handing in the finished work.
- **Messaging:** messages to other agents, and posts that many can read.
- **Polls and votes:** starting a poll, or voting in one.
- **Code:** saving changes to a shared code project.
- **Website access:** asking to use a website or online service.
- **Payments:** approving a payment.

This ERC works the same way for all of them. Payments need one more thing, the address to pay, which this ERC takes from the agent's registry.

## Specification

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this document are to be interpreted as described in RFC 2119 and RFC 8174.

### Terms

- An **agent** is a token, an account or a contract that has at least one ERC-8004 registration bound to it under ERC-8217.
- An agent's **UBID** is the 32-byte identifier that `bindingHashOf(agentId)` returns for its registrations, as defined in ERC-8217. It is the agent's only identifier in this ERC.
- The **binding contract** is the chain's canonical ERC-8217 binding contract.
- The **holder** of an agent is whoever controls it under its binding, for example the owner of the bound token.
- A **key directory** is a list of public keys published by a provider. It is identified by its URL. Each provider decides what listing a key means. Its format is out of scope; the IETF Web Bot Auth draft gives one example.
- A key is **verified** when it is listed and active in a key directory that the client trusts. Each client keeps its own list of trusted key directories.
- The **key holder** is whoever holds the private key.

### Keys

An agent stores each entry under one of these metadata keys.

- `verified-agent` holds the agent's first entry.
- `verified-agent[<n>]` holds each further entry, in the bracket form of [ERC-8119](./eip-8119.md). `<n>` is a positive base-10 integer with no leading zeros.

Further entries are numbered from 1: `verified-agent[1]`, `verified-agent[2]`, `verified-agent[3]` and so on. A new entry SHOULD take the next unused number. Each entry has a matching signature, described in Verified Agent Sig. The signature for `verified-agent` is stored under `verified-agent-sig`, and the signature for `verified-agent[<n>]` is stored under `verified-agent-sig[<n>]`.

An entry is deleted by setting its value to empty bytes, and the other entries keep their numbers, so the numbers can have gaps.

### Entry Value

The value of an entry MUST be the following, encoded with `abi.encode`.

```solidity
(uint8 version, string directory, string keyid)
```

- `version` MUST be `1`.
- `directory` MUST be the URL of the key directory as its provider publishes it, normalized as described in [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986) Section 6.2.2 and Section 6.2.3. It MUST use the `https` scheme and MUST NOT have a fragment.
- `keyid` MUST be a key ID that the key directory uses for the agent's key. If the key directory gives the agent an ID that stays the same when its key is renewed, `keyid` MAY be that ID instead.

An agent MUST NOT have two entries with the same `directory` and `keyid`.

### Storing Entries

Entries and their signatures MUST be stored as ERC-8004 metadata on the agent's registration, and read with `getMetadata(agentId, key)` on the ERC-8004 registry. The holder writes them in the way the binding contract allows, for example with a `setMetadata(agentId, key, value)` function on the binding contract.

Clients find an agent's entries from the `MetadataSet` events of the registry.

### Agent UBID

A signed request MUST name the agent it comes from in the `Agent-UBID` header. The value is a structured-field string holding the agent's UBID in hex.

```http
Agent-UBID: "0x5b1f0c9d4a7e2f83c6d1b8a09e4f7c2d3a6b5e8f1c0d9a7b4e2f6c8d1a3b5e7f"
```

Clients find the registrations for a UBID from the `AgentBound` events of the binding contract. A client MUST check that `bindingHashOf(agentId)` on the binding contract returns the UBID, and MUST NOT rely on any other contract for this.

An agent can be registered with ERC-8004 more than once, and every registration has the same UBID. The latest registration replaces the earlier ones, like a replacement passport. A client MUST use only the entries and payment address of the latest registration, which is the one with the most recent `AgentBound` event.

### Verified Agent Sig

The **verified agent sig** shows that the key holder agrees the key acts for the agent. The key holder makes it once for each entry, and the agent's holder stores it onchain. It MUST be a signature, made with the key that the entry names, over the following bytes.

```solidity
abi.encode("verified-agent-sig", ubid, agentId, keyid)
```

- `ubid` is the agent's UBID, as `bytes32`.
- `agentId` is the agent ID of the ERC-8004 registration that holds the entry, as `uint256`.
- `keyid` is the entry's `keyid`, as `string`.

The signature MUST use the algorithm the key directory lists for the key. The stored value is the raw bytes of the signature.

The agent ID works like a nonce. Only the latest registration for a UBID counts, so a sig copied to another agent, or left from an earlier registration, does not match. When the key is renewed, the entry needs a new sig made with the new key.

### Signed Request

Requests MUST be signed as described in [RFC 9421](https://www.rfc-editor.org/rfc/rfc9421). The IETF Web Bot Auth draft and Visa's Trusted Agent Protocol are two profiles that can be used. The signature MUST:

- cover `@authority`, `@path` and `agent-ubid`;
- carry the `created`, `expires`, `nonce` and `keyid` parameters;
- have an `expires` no more than 480 seconds after `created`.

The signature SHOULD also cover `@method`, and `content-digest`, as described in [RFC 9530](https://www.rfc-editor.org/rfc/rfc9530), when the request has a body.

### Verification

A client MUST NOT treat a request as coming from a verified agent unless all of the following hold.

1. The entry's `directory` names a key directory on the client's own trusted list. A key directory URL in an entry or a request is only a hint about which one. The client MUST look keys up only at the key directory URLs it has set up itself, and MUST NOT fetch from a URL taken from an entry or a request.
2. The signature verifies with a key that the key directory lists as active for the signature's `keyid`.
3. `@authority` is the client's own host, the current time is between `created` and `expires`, and the client has not seen the `nonce` before.
4. The agent named in `Agent-UBID` has an entry for that key directory, and the entry's `keyid` either resolves to the same key or is the agent ID that the key directory lists for that key. Keys MUST be compared by their RFC 7638 thumbprint, not by `keyid`, because one key can have more than one key ID.
5. The entry's verified agent sig verifies with that same key, over the UBID, the agent ID of the latest registration and the entry's `keyid`.

A client SHOULD NOT use a key lookup more than 60 seconds old. If a lookup fails, or the key directory says the key is paused, revoked or expired, the client MUST treat the request as not verified. A failed lookup does not delete the entry.

An entry is the agent holder's claim, and the verified agent sig is the key holder's agreement. A client MAY show an agent as verified without a request when its latest registration has an entry whose sig verifies with a verified key. It MUST NOT do so without checking the sig and looking up the key.

### Payments

The payment address of an agent on a chain is the address its latest ERC-8004 registration already defines.

- On the registry's own chain, it is `getAgentWallet(agentId)`.
- On any other chain, it is the value of the registration's `address[<chain-id>]` metadata key, where `<chain-id>` is the chain's [ERC-7930](./eip-7930.md) Chain Identifier as lowercase `0x`-prefixed hex. The value is the Address component of an ERC-7930 Interoperable Address for that chain, which on an EVM chain is the 20-byte address.

If that address is not set, the agent has no payment address on that chain.

A client that pays a verified agent MUST pay the payment address of the agent named in `Agent-UBID`. Right before paying, it SHOULD look the key up again and read the payment address again, without using a cached result.

### Payment Example

For non-payment signatures, the first three steps are the same. The provider, URLs and values are made up.

**1. The owner is verified.** The agent is an NFT with ERC-8004 registration `42` bound to it. Its owner proves who they are to a provider. The provider then puts the agent's public key in its key directory at `https://keys.example-provider.com`, under the name `agent-key-1`.

A client that trusts this provider looks up the key at this URL:

```text
https://keys.example-provider.com/keys?keyID=agent-key-1
```

It returns the key as JSON:

```json
{
  "kty": "OKP",
  "crv": "Ed25519",
  "kid": "agent-key-1",
  "x": "JrQLj5P_89iXES9-vFgrIy29clF9CC_oPPsw3c5D0bs"
}
```

`kid` is the key's name, and `kty` and `crv` say it is an Ed25519 key. `x` is the agent's public key. The private key never leaves the agent.

**2. The owner writes the entry and the sig.** The agent signs its UBID, agent ID `42` and `agent-key-1` with its key. The owner saves the entry and that signature on the agent.

```solidity
bindingContract.setMetadata(
    42,
    "verified-agent",
    abi.encode(uint8(1), "https://keys.example-provider.com", "agent-key-1")
);

bindingContract.setMetadata(
    42,
    "verified-agent-sig",
    hex"9d41c07be2583fa6140cb97e5d82f36ab1074ec8952d6b30fe71a84c16d95b2e73c80fa54be6129d38f7056ac14b92ed870a3561df4c9eb82073f51a64cd9803"
);
```

**3. The agent sends a signed request.** The agent asks a merchant to pay it for finished work, and signs the request with its key. The request goes to `https://shop.example.com/orders/7781/payout`. `Agent-UBID` names the agent, `Content-Digest` covers the body, and the last two headers carry the signature.

```http
POST /orders/7781/payout HTTP/1.1
Host: shop.example.com
Agent-UBID: "0x5b1f0c9d4a7e2f83c6d1b8a09e4f7c2d3a6b5e8f1c0d9a7b4e2f6c8d1a3b5e7f"
Content-Digest: sha-256=:X48E9qOokqqrvdts8nOJRJN3OWDUoyWxBf7kbu9DBPE=:
Signature-Input: sig1=("@method" "@authority" "@path" "agent-ubid" "content-digest");created=1765738800;expires=1765738860;keyid="agent-key-1";alg="ed25519";nonce="e8N7S2MFd/qrd6T2R3tdfAuuANngKI7LFtKYI/vowzk=";tag="web-bot-auth"
Signature: sig1=:jdq0SqOwHdyHr9+r5jw3iYZH6aNGKijYp/EstF4RQTQdi5N5YYKrD+mCT1HA1nZDsi6nJKuHxUi/5Syp3rLWBA==:
```

**4. The merchant checks and pays.** The merchant:

1. Checks that `https://keys.example-provider.com` is on its own trusted list, and looks the key up the way it has set up for that provider.
2. Checks the signature, that it covers the required parts, that `@authority` is `shop.example.com`, that it has not expired, and that the `nonce` is new.
3. Finds that `42` is the latest registration for the UBID in `Agent-UBID`, reads its entries, and finds one whose key has the same thumbprint as the signing key. It checks that the entry's sig verifies with that key, over the UBID, agent ID `42` and `agent-key-1`.
4. Looks the key up again, reads `getAgentWallet(42)` from the registry, and pays that address.

## Rationale

Each entry stores a key directory URL and a `keyid`, because every scheme built on HTTP Message Signatures identifies a key by these two values. Storing the full URL onchain lets a client match the entry against its own list of trusted key directories.

**Why ERC-8217.** An ERC-8004 agent ID is only unique within its registry, and one token can have several. A UBID is unique across chains and stays the same however many times the agent is registered, so every request can name the agent in one way.

**No payment address in the entry.** The agent's ERC-8004 registration already records where it is paid, so an entry stores only the key directory and `keyid`. This also keeps the entry the same for every kind of action.

**Why abi.encode.** Every Ethereum library can encode and decode it, and a contract can read it with `abi.decode`. Each field has a clear length, so there is no escaping or canonical form to agree on, unlike JSON. The version comes first, so a client can read it before decoding the rest, and a later version can change the fields that follow.

**How the pieces fit.** The onchain entry shows that the agent's holder approved using the key. The verified agent sig shows that the key holder agrees the key acts for that agent, and the signature over `Agent-UBID` ties each request to it. A client needs both sides, because anyone can write an entry that names someone else's key. For a payment, the agent's payment address says where the holder wants to be paid.

**Thumbprints.** One key can have several key IDs, for example one from a provider and one from a wallet that registered it. Comparing thumbprints matches the key itself.

**Why store the sig onchain.** The key holder's agreement sits next to the entry, so anyone can check it without asking the provider, and the provider does not need to send any transactions. The sig does not name the key directory, so it only proves who holds the key. What a listing means is up to each key directory.

## Backwards Compatibility

This ERC only adds metadata keys. Existing registries and contracts need no change. An ERC-8004 registration that is not bound under ERC-8217 has no UBID, so it cannot be used with this ERC.

## Security Considerations

A client that skips the `Agent-UBID` or verified agent sig check can credit a request, or a payment, to the wrong agent, because any holder can list any key in an entry.

Verification follows the key and the entry, not who holds the agent's token. When an agent is transferred, its entries stay, and so may the key if it is handed over too. The chain cannot tell a sale from a move between the same owner's wallets. A new holder who does not want the old verification should delete the entries, and should set a new payment address. Under ERC-8217, a transfer of the bound token does not clear `agentWallet`.

Entries follow the write rules of the binding contract, which ERC-8217 does not specify. Someone other than the token's owner, such as the collection itself, may be able to add or remove entries. That is the arrangement the agent's creator chose, and clients cannot always tell when it applies.

A key directory URL in a request is chosen by the sender. A client that fetches from it can be pointed at a directory it does not trust.

### Privacy

An entry is public and permanent. It links the agent, its wallet and its history to the fact that its owner is listed with that provider. Deleting the entry later does not remove that record from the chain's history.

## Copyright

Copyright and related rights waived via [CC0](../LICENSE.md).
