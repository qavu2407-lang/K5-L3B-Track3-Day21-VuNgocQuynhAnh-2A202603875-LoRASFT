# LAB 21 · Báo cáo (1 trang)

Nhóm: Vũ Ngọc Quỳnh Anh (cá nhân) · Máy: Colab T4 (bước 1–3), Mac Intel i5 CPU (bước 4) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-VuNgocQuynhAnh-2A202603875-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1nQAW_dFxgO1fazkvcgssrtnB6v1TiKs6?usp=sharing · Công cụ AI đã dùng: Claude Code (hướng dẫn chạy, xử lý lỗi)

## 1 · Mask audit
Ở dòng kiểm tra (task A-0002, quyết định 3/4), chỉ 37/1194 token được tính loss: đúng một `<tool_call>…</tool_call><|im_end|>`. Prompt, các lượt trước và mọi tool result chỉ là context; tool result là dữ liệu do môi trường trả về, train lên nó là dạy model tự bịa observation. Nếu dùng `everything` thì cả 1194 token bị tính loss, `all-assistant` là 106.

## 2 · Train
Config: r=16, α=32, target all-linear, lr 2e-4, 1 epoch, seed 21 · rows: 1040 (1058 trajectory → 782 PASS → 727 sau khử trùng) · thời gian: 11.3 phút (T4, fp16, 130 step).
Tách theo `task_id`, task dev không vào train. Loss giảm từ 0.6453 (step 5) xuống 0.0038 (step 130), nhưng loss chỉ đo việc đoán token của quyết định mẫu, không đo database có đúng sau cả episode hay không.

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.25 | 14207 |
| adapted | zero | 0.92 | 3500 |
| regression: contract SQL | base → adapted (cùng prompt few) | 0.17 → 0.13 | 1816 → 1908 |

Base zero-shot chỉ đạt pass^k 0.07, nên baseline cần thắng là `few`. Kết luận: trên contract tool đã train, adapter thắng prompt mạnh nhất (15/60 → 55/60 task qua cả 3 lượt) và tốn khoảng 1/4 số token cho mỗi lượt giải được. Cái phải đổi: SQL không được train giảm từ 10/60 xuống 8/60 task (mất 5, được thêm 3). Chênh 2 task là nhỏ so với mức dao động đó, nên chưa kết luận được adapter có làm hỏng SQL hay không.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.80 |
| n21-f16.gguf | 1198.2 | 0.90 |
| n21-Q8_0.gguf | 639.4 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 1.00 |

Đo trên 10 dev task đầu (`--limit 10`, k = 3); dòng HF được tính lại trên đúng 10 task đó nên khác con số 0.92 của 60 task. Không thấy export làm mất điểm và chat template có trong GGUF. Chênh 0.80 → 1.00 chỉ là 2 task, nên không kết luận được là quantize làm model tốt hơn. llama.cpp b12977; converter chạy với torch 2.2.2 / transformers 4.56.2 / peft 0.17.1 vì Mac Intel không cài được bản pin trong `requirements.txt`.

## 5 · Điều chúng tôi chưa chắc
- Chỉ 60 dev task mỗi contract, k = 3, một seed train, temperature 0.7; chạy lại có thể lệch vài task.
- Dữ liệu synthetic, train và dev do cùng một bộ sinh tạo ra, nên 0.92 không nói được model sẽ làm tốt trên yêu cầu thật.
- Bước 3 chạy với `--batch 8` (mặc định 16 bị hết bộ nhớ GPU ở prompt few-shot); không chạy many-shot, nên có thể base còn prompt tốt hơn `few`.
- SQL của base đã thấp (0.17), nên regression check này khó phát hiện thiệt hại nhỏ.
- Bước 4 chỉ đo 10 task, chạy trên máy và engine khác bước 3 (llama.cpp CPU so với HF trên T4), nên sampling không giống hệt.

## Bonus · export với `--no-template-kwargs`
Cùng 10 task, k = 3, không gửi `enable_thinking=false` cho llama-server. Kết quả ở `results/bonus_no_kwargs/`.

| file | pass^k (có gửi → không gửi) | format (không gửi) | completion token, 30 lượt |
|---|---|---|---|
| n21-f16.gguf | 0.90 → 0.10 | 0.74 | 2658 → 6429 |
| n21-Q4_K_M.gguf | 1.00 → 0.30 | 0.87 | 2730 → 6418 |

Điểm giảm mạnh dù weights và file GGUF được tạo theo cùng cách. Nhiều khả năng do prompt lệch khỏi lúc train: model được train với khối `<think></think>` rỗng đặt sẵn, không gửi `enable_thinking=false` thì template không đặt khối đó và model tự viết dài. Dấu hiệu: 16/21 lượt hỏng (f16) và 14/18 (Q4_K_M) dừng ngay lượt đầu đúng ở trần 160 token. File kết quả không lưu nội dung câu trả lời nên chúng tôi chưa đọc trực tiếp phần model viết ra.
