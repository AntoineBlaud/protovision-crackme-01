# Protovision Protect — challenge #1

A small Windows (x64) reverse-engineering challenge, protected with the
current state of **Protovision Protect**, a static PE virtualizer/protector.

The original program is small: 155 lines of C (5.7 KB), compiled with MSVC.

## Goal

`challenge.exe` wants a 16-character uppercase hex key:

```
challenge.exe AABBCCDDEEFF0011
```

Find a key that makes it print `ACCEPTED` instead of `REJECTED`. The flag is
printed on success, in `PV{...}` form.

## Rules

- Windows x64 on a processor with AVX2. No installation, no network access
  needed or used.
- An antivirus may flag the file: protected executables often are. Run it where
  you would run any unknown binary.
- Anything goes: static analysis, dynamic analysis/debugging, emulation,
  side channels, brute force — whatever gets you there.
- This is a single self-contained `.exe`. It does not read or write any
  file, does not touch the registry, and does not call out to the network.
- Not a cryptographic product and not meant to be: the key check is a
  reversible toy construction, not a security claim. The point of the
  challenge is the *protection layer* around it, not the puzzle's math.

## What's actually being tested

The binary you have went through Protect's current pipeline, applied to the
key functions only: the key check and its cryptographic internals (Feistel
network, S-box, decode, rotation) run as bytecode inside private interpreters
baked into the `.exe`, with anti-tampering and anti-analysis checks. The rest
of the program (CRT, I/O) stays native. Nothing else is documented here:
figuring out what you are up against is part of the challenge.

## Reporting a break

If you find a valid key, or a way around the checks, open an issue here
with what you found and roughly how. No prize, no leaderboard — just a real
test against a real attempt.
