# chameleon_hash

To run the ecc component, use Rust version:
```
rustup override set nightly-2023-07-01
```
For the lattice-based component, use Python version
```
Python 3.8.5
```

## ECC-based
To run the test, call
```
cargo run <test_case_name>
```
For example, to call ```ecc_secp256k1_sha256```,
```
cd ecc
cargo run --release ecc_secp256k1_sha256
```
For the name of test cases, please refer to the following subsections.

### Supported ECC test cases
Test Cases | Curve | Hash
--- | --- | --- 
ecc_secp256k1_sha256 | secp256k1 | SHA256

## Lattice-based
To run the test, call
```
cd lattice
python3 main.py
```

## Library used
We adopt the libraries:
- [curv](https://github.com/ZenGo-X/curv) from Zengo-X for ECC component
- [sha2](https://github.com/RustCrypto/hashes) for SHA-2 hashes
- [SymPy](https://www.sympy.org/en/index.html) for lattice-based component
