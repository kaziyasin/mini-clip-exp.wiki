# ⚡ THE ONE-YEAR PLAN (Optimized for Maximum Signal)

---

# 🟦 **Quarter 1 (Months 1–3)**

## 🎯 *Goal: Become research-grade in ML fundamentals + start multimodal work*

### **1. MASTER FOUNDATIONAL ML (FAST, HIGH IMPACT)**

* Deep Learning Book (Goodfellow) — selected chapters:

  * Optimization
  * Convolutional networks
  * Representation learning

* Study Transformer internals:

  * Attention
  * LayerNorm
  * MLPs
  * Positional encodings

### **2. LEARN MODERN FRAMEWORKS**

* PyTorch high-level + low-level
* JAX basics (jit, pmap, flax)

### **3. TRAIN FOUNDATIONAL MODELS FROM SCRATCH**

Truly high-signal:

* Implement + train **ViT** from scratch
* Implement + train **a mini-CLIP** on own dataset (e.g., 20–50k image–text pairs)

### **OUTPUT of Q1 (3 MUST-HAVE ARTIFACTS)**

* GitHub repo: **mini-CLIP** implementation
* GitHub repo: **ViT from scratch**
* Blog post: “How I Built CLIP on My Own Dataset”

---

# 🟦 **Quarter 2 (Months 4–6)**

## 🎯 *Goal: Become multimodal + distributed training capable*

### **1. DISTRIBUTED TRAINING (THE BIGGEST SIGNAL)**

Learn and implement:

* PyTorch DistributedDataParallel (DDP)
* FSDP (Fully Sharded Data Parallel)
* DeepSpeed ZeRO-2 or ZeRO-3

### **2. BUILD OWN MULTIMODAL DATASET**

Don’t wait for perfect scale — start small:

* Scrape or collect **50k–100k image–text pairs**
* Clean + dedupe
* Document the pipeline

This hits multiple job requirements:

* Data curation
* Benchmark creation
* Understanding scaling

### **3. TRAIN A REAL MULTIMODAL MODEL**

Use own dataset to train:

* A small ViT encoder
* A small text encoder (e.g., BERT or a tiny Transformer)
* Contrastive loss

### **OUTPUT of Q2 (3 MUST-HAVE ARTIFACTS)**

* GitHub repo: multimodal dataset & preprocessing pipeline
* GitHub repo: distributed training implementation
* Preprint-style write-up:
  “Training a Small Multimodal Model on a Custom Dataset Using FSDP”

---

# 🟦 **Quarter 3 (Months 7–9)**

## 🎯 *Goal: Produce research-grade output + measurable results*

### **1. BUILD A BENCHMARK**

Create a **task-based evaluation suite** for:

* Retrieval (image→text, text→image)
* Zero-shot classification
* Similarity scoring
* Simple visual question answering (optional)

### **2. RUN SCALING EXPERIMENTS**

Show that I understand how models improve with:

* Dataset size
* Model size
* Training time
* Learning rate schedules

### **3. WRITE A PAPER / REPORT**

Prepare a polished, highly readable report (even if not officially submitted):

* Abstract
* Method
* Experiments
* Scaling analysis
* Failure modes
* Future work

### **OUTPUT of Q3**

* Benchmark repo
* Scaling curves & results
* PDF paper or arXiv preprint (highly recommended)

---

# 🟦 **Quarter 4 (Months 10–12)**

## 🎯 *Goal: Demonstrate open-source impact + refine for job applications*

### **1. CONTRIBUTE TO A LARGE OSS PROJECT**

Choose one:

* HuggingFace Transformers
* JAX/Flax
* PyTorch
* OpenCLIP
* LAION

Contribute small but meaningful PRs:

* Docs
* Bug fixes
* Examples
* Simple improvements

This is a *huge hiring signal*.

### **2. FINAL BIG PROJECT**

Build one standout, portfolio-ready system:

Examples:

* **Bangla–English CLIP** (super unique, very hireable)
* **Audio–Image–Text model**
* **Mini reproduction of SIGLIP or Florence-2**
* **A new benchmark for multimodal evaluation**

### **3. PREPARE FOR APPLICATIONS**

* Write research-oriented CV
* Clean GitHub
* Publish blog posts explaining my work (probably Medium? Or Substack?)

### **OUTPUT of Q4**

* OS contributions
* Final standout project
* Fully polished professional portfolio

---

# 🚀 THE 4 MOST IMPORTANT SIGNALS (NON-NEGOTIABLE)

1. **Train a multimodal model from scratch (this project).**
2. **Implement distributed training (DDP or FSDP).**
3. **Create a dataset or benchmark for multimodal tasks.**
4. **Publish a detailed research-style report with strong experiments.**

