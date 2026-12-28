## Analisis Hasil Graf (Modul 3)

Berdasarkan kode dan visualisasi graf yang dihasilkan, graf berbentuk graf tak berarah berbobot dengan 5 simpul (*vertex*) dan 5 sisi (*edge*)[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span)[span_2](start_span)[span_2](end_span).

### 1. Vertex (Simpul)
* Himpunan vertex: $V = \{A, B, C, D, E\}$
* Jumlah vertex: $|V| = 5$[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)

### 2. Edge (Sisi) dan Bobot
* Himpunan edge: $E = \{AB, AC, BD, CD, DE\}$
* Jumlah edge: $|E| = 5$
* Bobot tiap edge:
  * $A - B = 4$
  * $A - C = 2$
  * $B - D = 3$
  * $C - D = 1$
  * $D - E = 5$[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)

### 3. Degree (Derajat Simpul)
| Vertex | Edge yang Terhubung | Degree |
| :--- | :--- | :--- |
| A | AB, AC | 2 |
| B | AB, BD | 2 |
| C | AC, CD | 2 |
| D | BD, CD, DE | 3 |
| E | DE | 1 |[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)

* **Verifikasi *Handshaking Lemma*:** $\sum \deg(v) = 2 + 2 + 2 + 3 + 1 = 10 = 2|E| = 2 \times 5$ (valid)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span).
* **Simpul dengan degree tertinggi:** **D** (degree 3), sehingga menjadi titik penghubung paling krusial menuju **E**[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).

### 4. Adjacency Matrix
#### a. Adjacency Matrix Tak Berbobot (Keterhubungan)
| | A | B | C | D | E |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **A** | 0 | 1 | 1 | 0 | 0 |
| **B** | 1 | 0 | 0 | 1 | 0 |
| **C** | 1 | 0 | 0 | 1 | 0 |
| **D** | 0 | 1 | 1 | 0 | 1 |
| **E** | 0 | 0 | 0 | 1 | 0 |[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)

#### b. Adjacency Matrix Berbobot (Bobot Edge)
| | A | B | C | D | E |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **A** | 0 | 4 | 2 | 0 | 0 |
| **B** | 4 | 0 | 0 | 3 | 0 |
| **C** | 2 | 0 | 0 | 1 | 0 |
| **D** | 0 | 3 | 1 | 0 | 5 |
| **E** | 0 | 0 | 0 | 5 | 0 |[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span)

### 5. Ringkasan Shortest Path (A ke E)
* **Jalur terpendek:** `A -> C -> D -> E` (ditandai garis merah tebal pada visualisasi akhir)
* **Total bobot:** $2 + 1 + 5 = 8$ (lebih hemat dibanding jalur alternatif `A -> B -> D -> E` dengan total $4 + 3 + 5 = 12$)[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span)[span_22](start_span)[span_22](end_span)[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span).
