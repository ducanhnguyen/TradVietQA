# Dongyi Folder Structure

The **Dongyi** directory contains datasets, experimental results, and aggregated outputs for studies on querying, analysis, and evaluation of AI models in the domain of medicinal plants and herbal prescriptions. Below is a detailed description of each directory and file.

### The proposed knowledge graph
<img src="KG.png" alt="Knowledge Graph" width="800">

---
## 1. data_KG/

Contains the raw data on medicinal plants and herbal prescriptions (we extracted from authorized documents):

- `bai_thuoc.csv`: List of herbal prescriptions, ingredients, uses, etc.
Example:
<table>
  <tr><th>ma_benh</th><th>ten_benh</th><th>ten_bai_thuoc</th><th>mo_ta_benh</th><th>trieu_chung</th><th>lieu_luong_cach_dung</th><th>nguyen_lieu</th><th>cong_hieu</th><th>chu_y</th><th>ghi_chu</th><th>doi_tuong_phu_hop</th><th>luu_y</th><th>cong_dung_khac</th></tr>
  <tr>
    <td>1</td>
    <td>sốt cao, buồn phiền khát nước</td>
    <td>cháo lá tre, thạch cao</td>
    <td>Sốt cao (nhiệt độ cơ thể trên 39°C).</td>
    <td>Thân nhiệt tăng cao trên 39 độ, miệng khô khốc, khát nước liên tục, tâm trạng bồn chồn, bứt rứt khó chịu, mạch nhanh</td>
    <td>Dùng 200g lá tre tươi, rửa sạch; 100g thạch cao sống cho vào 500ml nước sắc kỹ lấy nước bỏ bã. Cho 100g gạo tẻ, dùng nước thuốc vừa sắc nấu thành cháo. Mỗi ngày ăn 2–3 lần.</td>
    <td>lá tre tươi, thạch cao sống, gạo tẻ, nước</td>
    <td>Hạ hỏa, giải khát, giải phiền. Bổ phổi.</td>
    <td>Khi nào cơn sốt lui thì ngừng uống thuốc.</td>
    <td>—</td>
    <td>—</td>
    <td>—</td>
    <td>—</td>
  </tr>
</table>

- `cay_thuoc.csv`: List of medicinal plants, characteristics, botanical families, etc.
Example:
<table border="1" cellpadding="6" cellspacing="0" style="width:100%; table-layout: fixed;">
  <colgroup>
    <col style="width:8%;">   <!-- Tên chính -->
    <col style="width:6%;">   <!-- Tên khác -->
    <col style="width:10%;">  <!-- Tên khoa học -->
    <col style="width:8%;">   <!-- Họ -->
    <col style="width:22%;">  <!-- Mô tả (DÀI) -->
    <col style="width:14%;">  <!-- Bộ phận dùng -->
    <col style="width:22%;">  <!-- Nơi sống và thu hái (DÀI) -->
    <col style="width:22%;">  <!-- Thành phần hoá học (DÀI) -->
    <col style="width:18%;">  <!-- Tính vị, tác dụng -->
    <col style="width:22%;">  <!-- Công dụng, chỉ định và phối hợp (DÀI) -->
    <col style="width:10%;">  <!-- Bệnh -->
    <col style="width:8%;">   <!-- Liều dùng -->
    <col style="width:8%;">   <!-- Đơn thuốc -->
  </colgroup>

  <thead>
    <tr>
      <th>Tên chính</th>
      <th>Tên khác</th>
      <th>Tên khoa học</th>
      <th>Họ</th>
      <th>Mô tả</th>
      <th>Bộ phận dùng</th>
      <th>Nơi sống và thu hái</th>
      <th>Thành phần hoá học</th>
      <th>Tính vị, tác dụng</th>
      <th>Công dụng, chỉ định và phối hợp</th>
      <th>Bệnh</th>
      <th>Liều dùng</th>
      <th>Đơn thuốc</th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>Actisô</td>
      <td>—</td>
      <td>Cynara scolymus L.</td>
      <td>Cúc – Asteraceae</td>
      <td>
        Cây thân thảo cao 1–1,2 m. Thân có lông mềm,...
      </td>
      <td>Toàn cây (lá, thân, rễ, cụm hoa)</td>
      <td>
        Có nguồn gốc vùng Carthage và Địa Trung Hải; trồng ở ...
      </td>
      <td>
        Protid, lipid, đường, khoáng (Mn, P, Fe), vitamin A, B1, B2, C.
        Lá chứa cynarin; flavonoid (cyanosid, scolymosid).
      </td>
      <td>
        Bổ dưỡng, tăng lực, bổ gan (lợi mật), trợ tim, lợi tiểu,
        giảm cholesterol, bảo vệ gan.
      </td>
      <td>
        Dùng làm rau, trị đau gan, đau dạ dày,
        hỗ trợ người đái tháo đường.
      </td>
      <td>đau gan; đau dạ dày; đái tháo đường</td>
      <td>—</td>
      <td>—</td>
    </tr>
  </tbody>
</table>

---
## 2. dataset/

Contains the dataset TradVietQA used for experiments:

- `1hopv2.json`: 1-hop question set (direct queries)
Example:
```json
{
  "question": "Phần nào của cây Đề được dùng làm thuốc?",
  "answer": "Lá - cortex, Ficus et folium fici religiosae., Quả, Vỏ cây",
  "question_type": "SỬ_DỤNG_BỘ_PHẬN"
}
```

- `2hop.json`: 2-hop question set (multi-step relational queries)
Example:
```json
 {
      "question": "Cây [Ké khuyết] có tên khoa học là gì và dùng để chữa bệnh gì?",
      "answer": "Tên khoa học: Urena sinuata L.. Chữa bệnh: Đòn ngã ứ tích sưng đau, Ung thũng sang độc, Rắn độc cắn, Lưng gối đau mỏi",
      "question_type": "mixed_herb_scientific_disease",
      "entity": "Ké khuyết"
  }
  ```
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

---
## 4. ablation_study/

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

## Notes

- `results.json`: Detailed per-query results  
- `summary.json`: Aggregated evaluation metrics (accuracy, F1, etc.)  
- `judge_results*.json`: Manual evaluation results  
- `detailed_log.json`: Detailed experimental logs  

---

This document provides a concise reference for understanding the purpose of each file and directory in the **Dongyi** dataset.
