# Periodic-Table Encryption Algorithm

A symmetric block cipher that combines a **Hill cipher** (3×3 matrix encryption) with a key stream built from **chemical element symbols**. Each 3×3 key matrix is filled with numbers that map to element symbols from the periodic table, so the key material reads as a sequence of chemical elements.

This project was built as part of an M.Tech minor project in Computer Science Engineering at Vardhaman College of Engineering. It is an educational cipher for studying the Hill cipher and key scheduling. **It is not secure for protecting real data** (see [Limitations](#limitations)).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ashraf1156/periodic-table-encryption-algorithm/blob/main/Mtech_Minor_Project_v3.ipynb)

## Highlights

- **Hill cipher over a 3×3 key matrix**, working on 3-character blocks.
- **Element-based key stream.** A rotated permutation of periodic-table symbols supplies 9 symbols per block, which become the key matrix.
- **Dynamic key schedule.** The key stream position and shift depend on the previous ciphertext block, so each block uses a different key matrix.
- **Invertibility check.** Keys whose determinant has no modular inverse modulo 97 are skipped and the next set of symbols is tried.
- **Built-in metrics.** Encryption and decryption report run time, throughput (characters per second), key attempts per block and unique key matrices used.
- **Visualisation.** Key matrices are drawn as 2D heatmaps and as a layered 3D view (in verbose mode).

## How it works

### 1. Symbol-to-number mapping

The element symbols are read from a periodic-table CSV, sorted, and each symbol is given a number modulo 97 (97 is prime, which suits the Hill cipher's modular arithmetic).

### 2. Key stream from a chosen element

- The user enters a **key element** (for example `He`).
- A fixed random permutation of the symbols is generated (seed `42`, so it is reproducible).
- The permutation is rotated so that the key element is at the start.

### 3. Key matrix per block

For each 3-character block:

1. Take the next 9 symbols from the rotated permutation, starting at `perm_index + shift`.
2. Map them to numbers and arrange them as a 3×3 key matrix `K`.
3. If `K` has no inverse modulo 97, increase `shift` and try the next 9 symbols.

### 4. Encryption and decryption

- Each character is converted to a number with `ord(c) - 31`.
- Ciphertext block: `C = K · P (mod 97)`. Decryption uses `P = K⁻¹ · C (mod 97)`.
- Numbers are converted back with `+ 31`.
- After each block, `shift` becomes the sum of the block's ASCII values modulo 11, and `perm_index` moves forward by 9.

Messages are padded with `x` to a multiple of 3. Decryption removes trailing `x` characters.

## Requirements

- Python 3.9 or newer
- `pandas`, `numpy`, `matplotlib`

```powershell
pip install pandas numpy matplotlib
```

## Data file

The notebook loads a periodic-table CSV called **`Periodic Table of Elements.csv`** from the working folder. The file has no header row, and the element symbols are in the **third column** (index 2).

Place the CSV in the same folder as the notebook before running it. Google Colab users must upload the CSV to the Colab session, or to the same folder as the notebook.

## Usage

Open `Mtech_Minor_Project_v3.ipynb` in Jupyter or Colab and run the cell. The program asks for an action:

```text
What do you want to do? (1: Encrypt, 2: Decrypt, 0: Exit):
```

- **1** asks for a message and a key element symbol, then prints the ciphertext and encryption metrics.
- **2** asks for the ciphertext and the same key element symbol, then prints the plaintext and decryption metrics.
- **0** exits.

## Example

Encrypting `Hello Vardhaman` with key element `He`:

```text
Ciphertext: JSpPbyMD/Lr9>H

--- Encryption Metrics ---
Encryption Time (seconds)           0.526382
Original Message Length (chars)     15
Throughput (chars/sec)              28.50
Total Blocks Encrypted              5
Unique Key Matrices Used            5
```

Decrypting `JSpPbyMD/Lr9>H` with key element `He`:

```text
Plaintext: Hello Vardhaman

--- Decryption Metrics ---
Decryption Time (seconds)           0.525339
Throughput (chars/sec)              28.55
Total Blocks Decrypted              5
```

The first key matrix for `Hel` uses the symbols `He, V, Lr, Es, Fr, Bh, W, Rn, Pb`:

```text
[[42 15 54]
 [31 37 11]
 [16 90 77]]
```

## Limitations

- **Not secure for real data.** The Hill cipher is a linear cipher, so it is vulnerable to known-plaintext attacks. Its key space here is also small.
- **Small key space.** The key stream is driven by the key element and a fixed permutation (seed `42`). Anyone who knows the algorithm and the periodic-table data can recreate the key stream.
- **Symbols share numbers.** The mapping uses the symbol's position modulo 97. If the CSV has more than 97 unique symbols, some symbols share a number.
- **Padding.** Trailing `x` characters are removed on decryption, so a message that really ends in `x` loses that character.

## Project context

This algorithm was developed for the M.Tech minor project. The related research work is in the thesis repository: [Mtech-MajorProject](https://github.com/Ashraf1156/Mtech-MajorProject).

## Author

**Mohammed Ashraf Hussain**
M.Tech, Computer Science Engineering, Vardhaman College of Engineering

- GitHub: [@Ashraf1156](https://github.com/Ashraf1156)
- LinkedIn: [mdashrafhussain](https://www.linkedin.com/in/mdashrafhussain)
