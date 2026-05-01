# Substring Search Algorithms: Comparative Analysis

This study provides a comparative analysis of three substring search algorithms: **Boyer-Moore**, **Knuth-Morris-Pratt (KMP)**, and **Rabin-Karp**. The evaluation is based on execution time when searching for existing and non-existing patterns in two different technical articles.

## 📋 Methodology

The analysis was performed on:
1. **Article 1:** "Use of algorithms in programming language libraries."
2. **Article 2:** "Methods and data structures for recommendation systems."

**Patterns used:**
- **Real:** `"алгоритм"` (present in text).
- **Fake:** `"блокчейн"` (absent from text).

The measurements were conducted using the `timeit` module on a MacBook Air.

---

## 📊 Benchmark Results (Actual Data)

| Algorithm | Text Source | Pattern Type | Average Time (s) |
| :--- | :--- | :--- | :--- |
| **Boyer-Moore** | Algorithm Usage | Real | **0.000011** |
| **Knuth-Morris-Pratt** | Algorithm Usage | Real | 0.000018 |
| **Rabin-Karp** | Algorithm Usage | Real | 0.000044 |
| | | | |
| **Boyer-Moore** | Algorithm Usage | Fake | **0.000417** |
| **Knuth-Morris-Pratt** | Algorithm Usage | Fake | 0.001058 |
| **Rabin-Karp** | Algorithm Usage | Fake | 0.002287 |
| | | | |
| **Boyer-Moore** | Data Structures | Real | **0.000096** |
| **Knuth-Morris-Pratt** | Data Structures | Real | 0.000232 |
| **Rabin-Karp** | Data Structures | Real | 0.000492 |
| | | | |
| **Boyer-Moore** | Data Structures | Fake | **0.000553** |
| **Knuth-Morris-Pratt** | Data Structures | Fake | 0.001233 |
| **Rabin-Karp** | Data Structures | Fake | 0.002847 |

---

## 🔍 Analysis of Results

### 1. Overall Performance
Across all tests, the **Boyer-Moore** algorithm proved to be the fastest. For example, in Article 2 with a fake pattern, it was twice as fast as KMP and five times faster than Rabin-Karp. This is due to its ability to skip large sections of text by analyzing characters from the end of the pattern.

### 2. Real vs. Fake Patterns
All algorithms performed significantly faster when the pattern was found early in the text ("Real"). When searching for the "Fake" pattern (`блокчейн`), which requires scanning the entire text, the execution time increased. However, Boyer-Moore maintained its lead even in these "worst-case" scenarios.

### 3. Algorithm Efficiency
*   **Boyer-Moore:** Best for natural language texts with large alphabets.
*   **Knuth-Morris-Pratt:** Showed stable results, performing better than Rabin-Karp but consistently slower than Boyer-Moore.
*   **Rabin-Karp:** The slowest in this test due to the computational overhead of hashing for every step of the sliding window.

## 🏆 Final Conclusion

For general-purpose string searching in document processing or database systems, the **Boyer-Moore algorithm** is the most efficient choice among the three studied. Despite differences in text size (Article 2 being larger), the performance hierarchy remained consistent: **Boyer-Moore > Knuth-Morris-Pratt > Rabin-Karp**.