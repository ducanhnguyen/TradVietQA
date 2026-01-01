# Dongyi Folder Structure

The **Dongyi** directory contains datasets, experimental results, and aggregated outputs for studies on querying, analysis, and evaluation of AI models in the domain of medicinal plants and herbal prescriptions. Below is a detailed description of each directory and file.

---

## 1. ablation_study/

Contains results of ablation experiments (removing individual components to assess their impact):

### llama_full/

- `results_1hop.json`: Detailed results for 1-hop queries using the full Llama + GraphRAG model  
- `results_2hop.json`: Detailed results for 2-hop queries using the full Llama + GraphRAG model  
- `summary1hop.json`: Aggregated results for 1-hop queries  
- `summary2hop.json`: Aggregated results for 2-hop queries  

### llama-1hop-nofamily/, llama-1hop-noherb/, llama-1hop-noremedy/

- `results.json`: Detailed results for 1-hop queries when removing the family, herb, or remedy relations  
- `summary.json`: Aggregated results  

### llama-2hop-nofamily/, llama-2hop-noherb/, llama-2hop-noremedy/

- `results.json`: Detailed results for 2-hop queries with the corresponding component removed  
- `summary.json`, `summary_2hop.json`: Aggregated results  

---

## 2. data_KG/

Contains the raw data on medicinal plants and herbal prescriptions:

- `bai_thuoc.csv`: List of herbal prescriptions, ingredients, uses, etc.  
- `cay_thuoc.csv`: List of medicinal plants, characteristics, botanical families, etc.  

---

## 3. dataset/

Contains the question datasets used for experiments:

- `1hopv2.json`: 1-hop question set (direct queries)  
- `2hop.json`: 2-hop question set (multi-step relational queries)  

---

## 4. RQ1/

Experimental results for **Research Question 1 (RQ1)**:

- `ket_qua_hybrid_rag_final_vnembed_1hop.json`: Hybrid RAG with Vietnamese embedding model (1-hop)  
- `ket_qua_hybrid_rag_final_vnembed_2hop.json`: Hybrid RAG with Vietnamese embedding model (2-hop)  
- `ket_qua_hybrid_rag_finalv5_mull_1hop.json`: Hybrid RAG v5 with multilingual-MiniLM-L12-v2 (1-hop)  
- `ket_qua_hybrid_rag_finalv5_mull_2hop.json`: Hybrid RAG v5 with multilingual-MiniLM-L12-v2 (2-hop)  
- `ket_qua_thuc_nghiem_1hop_deepseek.json`: DeepSeek + GraphRAG (1-hop)  
- `ket_qua_thuc_nghiem_1hop_llama.json`: Llama + GraphRAG (1-hop)  
- `ket_qua_thuc_nghiem_2hop_deepseek_v3.json`: DeepSeek + GraphRAG (2-hop)  
- `ket_qua_thuc_nghiem_2hop_llama_v3.json`: Llama + GraphRAG (2-hop)  

---

## 5. RQ2/

Experimental results for **Research Question 2 (RQ2)**:

### Result_1hop/

#### exp_deepseek/
- `deepseek_zero_shot_v2.json`: DeepSeek zero-shot results (1-hop)

#### exp_llama/
- `llama_zero_shot_v2.json`: Llama zero-shot results (1-hop)

#### experiment3_deepseek_generation/
- `results.json`: Detailed results  
- `summary.json`: Aggregated results  

#### experiment3_llama_generation/
- `results.json`: Detailed results  
- `summary.json`: Aggregated results  

#### judge_deepseek/
- `judge_results_1hop_deepseek.json`: Evaluation results using DeepSeek  
- `summary.json`: Aggregated evaluation  

#### judge_llama/
- `judge_results_1hop_llama.json`: Evaluation results using Llama  
- `summary.json`: Aggregated evaluation  

---

### Result_2hop/

#### exp_deepseek/
- `detailed_log.json`: Detailed experiment logs  
- `results_2hop_scored.json`: Scored results  
- `results_2hop.json`: Raw results  
- `summary.json`: Aggregated results  

#### exp_llama/
- Same structure as `exp_deepseek/` but for Llama  

#### experiment3_2hop_mixed_deepseek/
- `results_scored.json`: Scored results  
- `results.json`: Raw results  
- `summary.json`: Aggregated results  

#### experiment3_2hop_mixed_llama/
- Corresponding results for Llama + GraphRAG  

#### judge_deepseek_2hop/
- `judge_results2_merged.json`: Merged evaluation results  
- `judge_results2_part1.json`: Partial evaluation (part 1)  
- `judge_results2_part2.json`: Partial evaluation (part 2)  
- `judge_results2.json`: Raw evaluation results  
- `summary.json`: Aggregated evaluation  

#### judge_llama_llama_2hop/
- `judge_results2.json`: Evaluation results using Llama  
- `summary.json`: Aggregated evaluation  

---

## Notes

- `results.json`: Detailed per-query results  
- `summary.json`: Aggregated evaluation metrics (accuracy, F1, etc.)  
- `judge_results*.json`: Manual evaluation results  
- `detailed_log.json`: Detailed experimental logs  

---

This document provides a concise reference for understanding the purpose of each file and directory in the **Dongyi** dataset.
