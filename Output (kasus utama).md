## Analisis Hasil Graf — Studi Kasus Rute (`gulp.py`)

### 1. Vertex (Simpul)
* Himpunan vertex: $V = \{\text{Rumah}, \text{indomaret}, \text{Kampus}, \text{Kafe}\}$
* Jumlah vertex: $|V| = 4$[span_3](start_span)[span_3](end_span)[span_4](start_span)[span_4](end_span)

### 2. Edge (Sisi) dan Bobot
* Himpunan edge: $E = \{(\text{Rumah}, \text{indomaret}), (\text{Rumah}, \text{Kampus}), (\text{indomaret}, \text{Kafe}), (\text{Kampus}, \text{Kafe})\}$
* Jumlah edge: $|E| = 4$
* Bobot tiap edge:
  * `Rumah - indomaret = 4`
  * `Rumah - Kampus = 2`
  * `indomaret - Kafe = 3`
  * `Kampus - Kafe = 1`[span_5](start_span)[span_5](end_span)[span_6](start_span)[span_6](end_span)

### 3. Degree (Derajat Simpul)
| Vertex | Edge yang Terhubung | Degree |
| :--- | :--- | :--- |
| Rumah | Rumah–indomaret, Rumah–Kampus | 2 |
| indomaret | Rumah–indomaret, indomaret–Kafe | 2 |
| Kampus | Rumah–Kampus, Kampus–Kafe | 2 |
| Kafe | indomaret–Kafe, Kampus–Kafe | 2[span_7](start_span)[span_7](end_span)[span_8](start_span)[span_8](end_span)[span_9](start_span)[span_9](end_span)

* **Verifikasi *Handshaking Lemma*:** $\sum \deg(v) = 2 + 2 + 2 + 2 = 8 = 2|E| = 2 \times 4$ (valid)[span_10](start_span)[span_10](end_span)[span_11](start_span)[span_11](end_span)[span_12](start_span)[span_12](end_span).
* **Simpul dengan degree tertinggi:** Semua simpul memiliki degree yang sama (**2**), sehingga membentuk siklus 4 simpul yang seimbang[span_13](start_span)[span_13](end_span)[span_14](start_span)[span_14](end_span)[span_15](start_span)[span_15](end_span).

### 4. Adjacency Matrix
#### a. Adjacency Matrix Tak Berbobot (Keterhubungan)
| | Rumah | indomaret | Kampus | Kafe |
| :--- | :---: | :---: | :---: | :---: |
| **Rumah** | 0 | 1 | 1 | 0 |
| **indomaret** | 1 | 0 | 0 | 1 |
| **Kampus** | 1 | 0 | 0 | 1 |
| **Kafe** | 0 | 1 | 1 | 0[span_16](start_span)[span_16](end_span)[span_17](start_span)[span_17](end_span)

#### b. Adjacency Matrix Berbobot (Bobot Edge)
| | Rumah | indomaret | Kampus | Kafe |
| :--- | :---: | :---: | :---: | :---: |
| **Rumah** | 0 | 4 | 2 | 0 |
| **indomaret** | 4 | 0 | 0 | 3 |
| **Kampus** | 2 | 0 | 0 | 1 |
| **Kafe** | 0 | 3 | 1 | 0[span_18](start_span)[span_18](end_span)[span_19](start_span)[span_19](end_span)

### 5. Ringkasan Shortest Path (Rumah ke Kafe)
* **Jalur terpendek:** `Rumah -> Kampus -> Kafe` (ditandai garis merah tebal pada visualisasi akhir)[span_20](start_span)[span_20](end_span)[span_21](start_span)[span_21](end_span)[span_22](start_span)[span_22](end_span)
* **Total bobot:** $2 + 1 = 3$ (lebih hemat dibanding jalur alternatif `Rumah -> indomaret -> Kafe` dengan total $4 + 3 = 7$)[span_23](start_span)[span_23](end_span)[span_24](start_span)[span_24](end_span)[span_25](start_span)[span_25](end_span)
