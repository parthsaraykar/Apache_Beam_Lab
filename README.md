# 🧠 Apache Beam Word Count with Stopword Filter (Modified MLOps Lab)

This project is a **modified version** of the `Try_Apache_Beam_Python.ipynb` lab from the MLOps course.  
It demonstrates a complete **data processing pipeline** in Apache Beam that performs **word count analysis** on a text dataset while filtering out common English stopwords.

---

## 🚀 Overview

Apache Beam provides a unified model for batch and stream processing.  
In this lab, we:
- Created a **custom ParDo transform** (`FilterStopWords`)  
- Applied core Beam transformations (`Map`, `CombinePerKey`, `Top.Of`)  
- Built a pipeline to identify the **top 20 most frequent words** from the dataset  
- Output results to a text file using Beam’s I/O transforms

---

## 🧩 Pipeline Architecture

```text
ReadFromText (sample_text.txt)
        ↓
ParDo(FilterStopWords)
        ↓
Map(word → (word, 1))
        ↓
CombinePerKey(sum)
        ↓
Top.Of(20)
        ↓
WriteToText (results.txt)
