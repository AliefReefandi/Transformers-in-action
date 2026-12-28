# Transformers in Action

Repository ini berisi pengerjaan tugas individu mata kuliah **Deep Learning** berdasarkan buku *Transformers in Action* dari Manning Publications.

Pengerjaan mencakup reproduksi kode, praktik sederhana, rangkuman materi, dan penjelasan konsep penting dari setiap chapter menggunakan Python dan Jupyter Notebook.

## Daftar Chapter

| Chapter | Materi | Ringkasan |
|---|---|---|
| 1 | The Need for Transformers | Mengenal Transformer, kelemahan RNN dan LSTM, serta konsep Attention dan Multi-Head Attention. |
| 2 | A Deeper Look into Transformers | Memahami komponen Transformer, encoder, decoder, positional encoding, dan mekanisme attention. |
| 3 | Model Families and Architecture Variants | Mempelajari arsitektur encoder-only, decoder-only, embedding, dan Mixture of Experts (MoE). |
| 4 | Text Generation Strategies and Prompting | Mempelajari teknik pembuatan teks seperti Greedy Search, Beam Search, Sampling, serta berbagai metode prompting. |
| 5 | Preference Alignment and Retrieval-Augmented Generation | Memahami RLHF, DPO, GRPO, evaluasi model, dan konsep Retrieval-Augmented Generation (RAG). |
| 6 | Multimodal Models | Mengenal model yang memproses teks, gambar, audio, dan video serta konsep Multimodal RAG. |
| 7 | Efficient and Specialized Small Language Models | Mempelajari Small Language Models (SLM), klasifikasi sentimen, fine-tuning, dan penerapan model khusus. |
| 8 | Training and Evaluating Large Language Models | Memahami hyperparameter, optimasi training, experiment tracking, PEFT, LoRA, dan quantization. |
| 9 | Optimizing and Scaling Large Language Models | Mempelajari pruning, knowledge distillation, sharding, KV cache, FlashAttention, dan pengembangan context window. |
| 10 | Ethical and Responsible Large Language Models | Membahas bias, interpretabilitas, transparansi, etika AI, serta keamanan dan perlindungan model. |

## Struktur Repository

```text
Transformers-in-action/
├── README.md
├── 01.The_Need_for_Transformers.ipynb
├── 02.A_Deeper_Look_into_Transformers.ipynb
├── 03.Model_Families_and_Architecture_Variants.ipynb
├── 04.Text_Generation_Strategies_and_Prompting.ipynb
├── 05.Preference_Alignment_and_RAG.ipynb
├── 06.Multimodal_Models.ipynb
├── 07.Efficient_and_Specialized_Small_Language_Models.ipynb
├── 08.Training_and_Evaluating_Large_Language_Models.ipynb
├── 09.Optimizing_and_Scaling_Large_Language_Models.ipynb
└── 10.Ethical_and_Responsible_Large_Language_Models.ipynb
```

## Teknologi yang Digunakan

- Python
- PyTorch
- Hugging Face Transformers
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Google Colab

## Tujuan Pengerjaan

1. Memahami konsep dan perkembangan arsitektur Transformer.
2. Mempelajari berbagai jenis model dan penerapannya.
3. Mencoba implementasi kode dan eksperimen sederhana pada setiap chapter.
4. Menjelaskan konsep teoritis menggunakan bahasa yang mudah dipahami.
5. Mendokumentasikan hasil pembelajaran dalam Jupyter Notebook.

## Cara Menjalankan

1. Clone repository ini atau download notebook yang ingin dipelajari.
2. Buka notebook menggunakan Google Colab atau Jupyter Notebook.
3. Jalankan cell secara berurutan dari awal hingga akhir.
4. Pastikan library yang dibutuhkan sudah tersedia dan koneksi internet aktif apabila notebook perlu mengunduh model atau dataset.

Beberapa eksperimen menggunakan simulasi sederhana agar dapat dijalankan dengan sumber daya komputasi yang terbatas. Bagian yang membutuhkan model pretrained, GPU, atau dataset tambahan dapat dijalankan sesuai kebutuhan.

## Referensi

**Koenigstein, Nicole.** *Transformers in Action*. Manning Publications.
