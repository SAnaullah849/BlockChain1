# Blockchain Technologies 1: Assignment 1

Bitcoin-style mining: hash, Merkle tree and simple Proof of Work. Console program in Python.

## Warning

This is a learning project only. The code is simplified and has not been audited. Never use it for real data or real money.

Files that contain machine-generated lines: all files in this repository. Every source file, the tests, this README and PROMPTS.md were written by an AI assistant. Each source file says so in its first line, every code line carries the mark of its task, and every commit is credited to an AI assistant.

## Structure

| File | Task | Mark used | What it does |
|---|---|---|---|
| sha256_generated.py | 1. Hash | `borrowed`, functions end with `_borrowed` | SHA-256 from scratch: padding, message schedule, rotations, 64 rounds. No hashlib. |
| hash_demo_generated.py | 1. Hash | `borrowed` | Prints the test values and the avalanche effect. |
| merkle_generated.py | 2. Merkle tree | `synthetic`, functions end with `_synthetic` | Merkle root, Merkle proof, proof check. |
| blocks_generated.py | 3. Blocks and shared file | `suggested`, names end with `_suggested` | Block header, block hash, genesis block, chain.json load/save, waiting records. |
| mining_generated.py | 4. Mining | `generated`, names start with `gen_` | Proof of Work (hash must start with `00`), mining a block. |
| verify_generated.py | 5. Verification | `neural`, check named `check_chain_neural` | Checks numbers, previous hashes, Merkle roots, block hashes and the `00` rule. |
| client_generated.py | 6. Console client | `auto`, menu functions start with `auto_` | The menu. Shows `interface: automatic`. |
| tests/test_all_generated.py | Tests | `[AI]`, names end with `_artificial` | Tests for hash, Merkle tree, mining and verification. |

Every module ends with `_generated` because it was produced by an AI tool. The hash is a separate module and every other part imports it; it is not written again anywhere.

## How to run

Python 3.8 or newer. Nothing to install.

Two clients in two terminal windows, in this folder, using the same file chain.json:

```
python client_generated.py Miner1
python client_generated.py Miner2
```

The file is created with the genesis block the first time, and read again before every command.

Hash test values and avalanche effect:

```
python hash_demo_generated.py
```

Tests:

```
python -m unittest discover -s tests -p "test_*.py"
```

## Hash algorithm

SHA-256 (FIPS 180-4). Checked against the published values for the empty string, `abc`, the 56-character string `abcdbcdecdefdefg...nopq` and 1000 times `a`. Changing one character of `Alice -> Bob: 30` changes 140 of 256 output bits.

## Demonstration scenario

1. Start Miner1 and Miner2 in two windows.
2. Miner1: add `Alice -> Bob: 30`, `Bob -> Carol: 15`, `Carol -> Alice: 5`, then Mine.
3. Miner2: Verify. It sees the new block and prints `Blockchain is valid`.
4. Miner2: add a record and Mine. Verify in Miner1.
5. Choose 6 and check one record with a Merkle proof.
6. Change a record in block 1 inside chain.json and save. Verify prints `Block 1: wrong Merkle root (neural)`.

## Known limits

- Difficulty is fixed at two hex zeros (about 256 tries per block).
- No signatures, keys or balances: anyone can write any record.
- Two clients pressing Mine at the same moment are not handled.
- Someone who changes an old block and mines it and all later blocks again passes Verify, because there is no network and no longest-chain rule.
- Pure Python SHA-256 is much slower than a real library.
