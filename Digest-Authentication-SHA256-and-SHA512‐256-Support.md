# Digest Authentication: SHA-256 and SHA-512-256 Support

In February 2006, **Digest Authentication support for SHA-256 and SHA-512-256** algorithms was added to the reSIProcate stack, in compliance with [**RFC 7616**](https://datatracker.ietf.org/doc/html/rfc7616) and [**RFC 8760**](https://datatracker.ietf.org/doc/html/rfc8760).

The implementation extends both **DialogUsageManager (DUM)** and the **rePro proxy** to allow modern digest algorithms while maintaining full backward compatibility with MD5.

---

## Overview

### What’s New

- Support for **SHA-256** and **SHA-512/256** Digest Authentication algorithms
- Configurable, ordered digest algorithm advertisement in Digest challenges
- Extended credential provisioning/storage to support multiple digest algorithms per user
- Extensive new unit test coverage for Digest Authentication helpers

### Backward Compatibility

- MD5 remains fully supported
- If no SHA algorithms are configured (or OpenSSL support is not compiled in), behavior is unchanged (MD5-only)
- repro: Existing users **must reset passwords** to gain SHA algorithm support
- dum: UserProfile's that provide A1 password hashes must use the new resip A1 hash format (below) to gain SHA algorithm support

---

## Requirements

### OpenSSL

SHA-based digest algorithms require enabling OpenSSL support in reSIProcate builds.

- Ensure the following CMake build flag is enabled (defaults to enabled):
```
-DWITH_SSL=true
```
- Which enables the following preprocessor define in the code:
```
USE_SSL 
```
If OpenSSL is not enabled, only MD5 Digest Authentication is available.

---

## Supported Algorithms

The following Digest algorithms are supported:

- `MD5`
- `SHA-256`
- `SHA-512-256`

---

## Digest Challenge Algorithm Selection

### Configurable Algorithm Ordering in Challenges

- Digest challenges now advertise an **ordered list of algorithms**.  
- One `WWW-Authenticate` / `Proxy-Authenticate` header is generated **per algorithm**
- Clients are expected to select the **first algorithm they support**.
- An empty list defaults to **MD5 only**

### New DUM ServerAuthManager Constructor Parameter

- new parameter: `const std::vector<DigestType>& challengeDigestTypes` (see below)
```
      ServerAuthManager(DialogUsageManager& dum, 
         TargetCommand::Target& target, 
         bool challengeThirdParties = true, 
         const resip::Data& staticRealm = "", 
         const std::vector<DigestType>& challengeDigestTypes = std::vector<DigestType>());
```

### New repro Configuration Setting

```
# An ordered list of algorithms to use for generating Digest Challenges.
# Repro must be compiled with OpenSSL support for SHA algorithms.
# An empty list will result in MD5-only challenges.
DigestChallengeAlgorithms = SHA-256, SHA-512-256, MD5
```

## Client Authentication Handling

### ClientAuthManager
`ClientAuthManager` has been updated to:
- Examine **all** `WWW-Authenticate` and `Proxy-Authenticate` headers
- Select one challenge **per supported algorithm**
- Prefer the first match, honoring order provided in challenge

### DUM UserProfile Credentials
`UserProfile::setDigestCredential(const Data& realm, const Data& user, const Data& password, bool isPasswordA1Hash=false)` now supports **multiple digest algorithms** using a reSIProcate-specific A1 hash format (see below):
- if clear text password is provided (isPasswordA1Hash = false), then resip code will generate appropriate hashes on the fly
- if a1 hashing is used (isPasswordA1Hash = true), then the new format (see below) should be used
  - _if provided hash is 32 bytes long, then it is assumed to contain an MD5 A1 hash only (for backward compatibility)_

---

## User Credential Provisioning/Storage Changes

### Extended Digest Credential Format

#### New reSIProcate-specific A1 Hash Format

```
[<algorithm>]hex_encoded_A1_hash[<algorithm2>]hex_encoded_A1_hash2...
```

#### Example

```
[MD5]aecd54aa56e0b0947ec8fc6cc9a570d8[SHA-256]ab62cf1f1e69aaee9041560981a8867696a26adedfc994a7c68434b15fc88a6b[SHA-512-256]50c3ca0e91dd2d80dbb0e59a63261903b5fc39f058695d32751a296f20027064
```

### Helper Utility

You can generate this format programmatically using:

```
Helper::createResipA1HashString(const Data& username, const Data& realm, const Data& password);
```

---

## UserStore Changes (repro)

### Automatic Hash Generation

When a user is added **with a clear-text password**:

- `UserStore` now automatically generates MD5, SHA-256, SHA-512/256 A1 hashes
- All supported hashes are stored together using the format describe above

### Existing Users

**Important migration note:**

Existing users only have MD5 hashes stored.

To enable SHA-based authentication for existing users:

- All users must **reset their passwords**
- This allows repro to generate and store the additional SHA hashes

There is no way to derive SHA A1 hashes from existing MD5 A1 hashes.

---

## Summary

This feature modernizes Digest Authentication in reSIProcate by enabling SHA-based algorithms while preserving compatibility with legacy MD5 clients.

**Key takeaways:**

- Enable OpenSSL support in reSIProcate
- DialogUsageManager (DUM) server auth
  - Provide list of Digest algorithms in ServerAuthManager construction
- DialogUsageManager (DUM) client auth
  - Update UserProfile A1 hashes (if used)
  - Clients automatically authenticate using supported algorithms
- repro proxy
  - Configure `DigestChallengeAlgorithms`
  - Reset user passwords to activate SHA support

---

_* SIP Spectrum would like acknowledge and thank Lee Dilkie of Mitel for providing a reference implementation for many of the DigestStream and Helper changes needed._