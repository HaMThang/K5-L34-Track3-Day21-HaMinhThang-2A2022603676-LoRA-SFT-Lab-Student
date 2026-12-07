# LAB 21 · Báo cáo (1 trang)

Nhóm: HxSip · Máy: Colab T4 (15 GB VRAM) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen3-0.6B
Repo: K5-L34-Track3-Day21-HMT-LoRA-SFT-Lab-Student · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: lưu tại `/content/lab21/adapters/n21-lora` và `/content/lab21/out/n21-*.gguf` trên Colab (upload lên Drive/HF trước khi nộp) · Công cụ AI đã dùng: Antigravity (hỗ trợ debug OOM và tổng hợp báo cáo)

## 1 · Mask audit
Ở chế độ mặc định `decision`, chỉ phần lượt assistant ra quyết định cuối cùng (`<tool_call>...</tool_call><|im_end|>`) được tính loss (`37 / 1194` tokens = `3.1%` ở mẫu `A-0002`, và `3.08%` trên toàn tập train). Toàn bộ system prompt, câu hỏi user, các lượt trước đó và kết quả trả về từ tool (`tool results supervised?: False`) đều bị mask (`-100`) để tránh lãng phí capacity và tránh việc model học thuộc/ảo giác output của môi trường. Ngược lại, `--mode everything` tính loss trên cả `1194 / 1194` tokens (`100.0%`), bao gồm cả kết quả tool.

## 2 · Train
Config: r=16, α=32, target_modules=all-linear, lr=0.0002, epochs=1.0 · rows: 1040 · thời gian: 12.4 phút.
Training loss giảm nhanh từ `0.645` (step 5) xuống `0.0041` (step 130), với `train_loss` trung bình `0.05722` (`10,092,544` trainable params, chiếm `1.67%`). Tuy nhiên loss giảm chỉ phản ánh model khớp tốt với `3.1%` token được giám sát trên tập train (dễ bị overfit), không đảm bảo model gọi tool đúng end-to-end trên tập dev nên không dùng loss để kết luận chất lượng.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13283 |
| adapted | zero | 0.98 | 3406 |
| regression: contract còn lại | base → adapted | 0.17 → 0.23 | |

Kết luận: LoRA SFT vượt trội rõ rệt so với prompt mạnh nhất của base model trên contract `tool`: `pass^k` tăng từ `0.27` (`0.2667`) lên `0.98` (`0.9833`), đồng thời giảm ~3.9× số token tiêu tốn cho mỗi lần giải đúng (`13283` → `3406` tokens/solved) do không cần nhồi ví dụ few-shot (`1055` vs `1920` prompt tok/call). Trên contract `sql` (không train, kiểm tra regression với cùng prompt `few`), `pass^k` không bị suy giảm mà tăng nhẹ từ `0.17` lên `0.23` (delta `+0.0666`, format tăng từ `0.68` lên `0.89`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| n21-f16.gguf | 1198.2 | 0.97 |
| n21-Q8_0.gguf | 639.4 | 0.97 |
| n21-Q4_K_M.gguf | 396.7 | 0.97 |

Quá trình merge và export sang GGUF đã nhúng đầy đủ chat template vào file (`4168` ký tự, `template_in_gguf: true`) và hầu như không làm mất chất lượng: cả 3 bản `f16`, `Q8_0`, và `Q4_K_M` đều đạt `pass^k = 0.97` (`pass^1 = 0.99`, `format = 1.00`) trên cùng 30 dev tasks (`90` episodes), trong khi `Q4_K_M` giảm dung lượng xuống còn `396.7 MB` (~3× nhỏ hơn `f16`).

## 5 · Điều chúng tôi chưa chắc
- Đánh giá mới chạy với một seed train (`seed=21`) và một lượt eval (`k=3`, `temperature=0.7`), chưa kiểm chứng độ ổn định qua nhiều seed khác nhau.
- Bước 4 (`4_export.py`) chỉ chạy trên `--limit 30` dev tasks (90 episodes) thay vì toàn bộ 60 dev tasks (180 episodes), nên chênh lệch nhỏ giữa HF (`1.00`) và GGUF (`0.97`) có thể do sampling ngẫu nhiên.
- Trên Colab T4, bước train chạy `fp16` còn bước eval HF chạy `fp32`, khác với phần cứng Ampere+ (`bf16`) hoặc `llama-server`.
