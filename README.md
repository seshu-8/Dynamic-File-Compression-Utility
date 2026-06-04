# Dynamic File Compression Utility 🗜️

> A Python implementation of **Huffman Coding** — the lossless data compression algorithm used in ZIP, JPEG, MP3, and HTTP/2.  
> Built as a complete DSA course project demonstrating Binary Trees, Min-Heaps, Hash Maps, and File I/O.

![Python](https://img.shields.io/badge/Python-3.8+-blue?logo=python)
![DSA](https://img.shields.io/badge/DSA-Huffman%20Coding-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Tests](https://img.shields.io/badge/Tests-Passing-brightgreen)

---

## Problem Statement

Every file you store uses 8 bits (1 byte) per character — regardless of how often that character appears.  
The letter **'e'** and the letter **'z'** use identical storage even though 'e' appears ~100× more often in English.

**Huffman Coding** fixes this:
- Frequent characters → short binary codes (2–4 bits)
- Rare characters → longer binary codes (6–8 bits)
- Net result: **40–60% smaller files** for typical English text

---

## DSA Concepts Demonstrated

| Concept | Where Used |
|---|---|
| **Binary Tree** | Huffman Tree structure |
| **Min-Heap / Priority Queue** | Building the Huffman Tree efficiently |
| **Hash Map / Dictionary** | Frequency table + Code table |
| **Greedy Algorithm** | Always merging two lowest-frequency nodes |
| **DFS Traversal** | Generating binary codes from the tree |
| **Bit Manipulation** | Packing bits into bytes |
| **File I/O** | Reading, writing, serializing compressed files |

---

## Algorithm — How It Works

```
Input File
    │
    ▼
┌─────────────────────┐
│ 1. Frequency Table  │  Count how often each character appears
│    Counter(text)    │  Time: O(n)
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ 2. Min-Heap         │  Insert one node per unique character
│    heapq.heappush() │  Time: O(k log k) where k = unique chars
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ 3. Huffman Tree     │  Repeatedly merge two smallest nodes
│    Greedy merging   │  Time: O(k log k)
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ 4. Code Generation  │  DFS: left='0', right='1'
│    Recursive DFS    │  Time: O(k)
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ 5. Compress         │  Replace chars with codes, pack into bytes
│    Bit packing      │  Time: O(n)
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ 6. Decompress       │  Walk tree with bits, emit chars at leaves
│    Tree traversal   │  Time: O(n)
└─────────────────────┘
```

---

## Features

- ✅ Full Huffman compression and decompression
- ✅ Character frequency analysis with visual bar chart
- ✅ Huffman code table (sorted by code length)
- ✅ Compression ratio report (bits saved, space savings %)
- ✅ Round-trip verified (decompress → matches original exactly)
- ✅ CLI interface (`compress`, `decompress`, `analyze`, `demo`)
- ✅ Modular, commented, beginner-friendly code
- ✅ Unit tests for all core functions

---

## Folder Structure

```
Dynamic-File-Compression-Utility/
│
├── src/
│   └── huffman.py          ← Core engine (HuffmanNode, compress, decompress)
│
├── input_files/            ← Your .txt files go here
│   ├── sample.txt
│   ├── test_repeated.txt
│   └── random_text.txt
│
├── compressed_files/       ← .huff output files (auto-created)
├── decompressed_files/     ← Recovered .txt files (auto-created)
│
├── outputs/                ← Compression reports
├── tests/
│   └── test_huffman.py     ← Unit tests
│
├── docs/
│   └── algorithm_notes.md  ← Your notes / learning log
│
├── main.py                 ← CLI entry point
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Installation & Setup

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/Dynamic-File-Compression-Utility.git
cd Dynamic-File-Compression-Utility

# 2. (Optional) Create virtual environment
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows

# 3. Install (only needed for tests)
pip install -r requirements.txt

# 4. Run demo immediately
python main.py demo
```

**Requirements**: Python 3.8+ only. No external libraries needed for core functionality.

---

## How to Run

### Quick Demo
```bash
python main.py demo
```

### Compress a File
```bash
python main.py compress input_files/sample.txt
# Output: compressed_files/sample.huff
# Report: outputs/sample.txt_report.txt
```

### Decompress a File
```bash
python main.py decompress compressed_files/sample.huff
# Output: decompressed_files/sample_recovered.txt
```

### Analyze Without Compressing
```bash
python main.py analyze input_files/sample.txt
```

### Custom Output Paths
```bash
python main.py compress my_doc.txt --out my_doc.huff
python main.py decompress my_doc.huff --out recovered.txt
```

---

## Sample Output

```
╔══════════════════════════════════════════════════════╗
║      Dynamic File Compression Utility v1.0           ║
║      Huffman Coding | DSA Project | Python           ║
╚══════════════════════════════════════════════════════╝

  CHARACTER FREQUENCY TABLE
  Char           Freq  Bar
  ' '              26  ████
  s                17  ██
  e                16  ██
  a                13  ██

  HUFFMAN CODE TABLE
  Char       Freq  Code          Bits
  ' '          26  110              3
  e            16  000              3
  s            17  010              3
  a            13  1001             4

╔══════════════════════════════════════════════════════╗
║           COMPRESSION REPORT                        ║
║  Original size      :   1,384 bits                  ║
║  Compressed size    :     712 bits                  ║
║  Space saved        :   48.55%                      ║
╚══════════════════════════════════════════════════════╝
```

---

## Running Tests

```bash
python -m pytest tests/ -v
```

---

## Learning Outcomes

After building this project you will understand:

1. **Why Huffman coding is optimal** — Shannon's theorem; no prefix-free code can do better
2. **How greedy algorithms work** — always make the locally optimal choice
3. **Why min-heaps are used** — O(log n) insertion + extraction vs O(n) for sorted arrays
4. **Bit manipulation** — converting between binary strings and byte sequences
5. **Serialization** — how to save and reload a data structure (the Huffman tree)
6. **How ZIP/GZIP work** — Deflate = Huffman + LZ77; this project implements the Huffman half

---

## Interview Preparation

**Q: Explain your project.**  
This project implements Huffman Coding from scratch in Python. I built a min-heap based priority queue to construct the Huffman Binary Tree, then used DFS traversal to assign shorter binary codes to more frequent characters. The result is a CLI tool that can compress text files by 40–60% and perfectly reconstruct the original. It demonstrates greedy algorithms, binary trees, hash maps, and bit manipulation — all core DSA topics.

**Q: What is the time complexity of your compression algorithm?**  
Building the frequency table is O(n). Building the Huffman Tree with a min-heap is O(k log k) where k = unique characters. Encoding the text is O(n). Overall: O(n + k log k) ≈ O(n log n) in the worst case.

**Q: Why is Huffman coding called a greedy algorithm?**  
At every step we greedily merge the two nodes with the lowest frequency. This local decision is provably optimal — Shannon's Source Coding Theorem guarantees Huffman produces the optimal prefix-free code.

---

## Author

**K.V. SESHU BABU** — [GitHub](https://github.com/seshu-8) | [LinkedIn](https://www.linkedin.com/in/seshu-babu-konijeti-74968b2b9?utm_source=share_via&utm_content=profile&utm_medium=member_android)

*DSA Course Project — Built with Python, implemented from scratch without compression libraries.*

---

## License

MIT License — free to use, modify, and share.
