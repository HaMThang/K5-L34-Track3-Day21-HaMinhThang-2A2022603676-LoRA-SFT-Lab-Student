# Data card · Đường tự do (Xếp lịch JSON)

Tài liệu mô tả dữ liệu train, benchmark và kiểm tra regression cho nhánh Đường tự do trên `Qwen/Qwen3-0.6B`.

## Dữ liệu train
- Nguồn: Trajectory Day 19 (`accepted.jsonl`), sinh bởi model `claude-haiku-5-5` (provider `anthropic`, `seed=25`) cho bài toán xếp lịch chọn slot khả dụng sớm nhất.
- License, quyền dùng: Dữ liệu thực hành của khóa học từ Day 19, nhóm được phép sử dụng cho bài lab.
- Số example → số row: 20 → 20 (tách từ 25 mẫu / 5 task gốc, `mask=last`, `skipped=0`) · token p50 / p95: 612 / 612 · share được tính loss: 0.0163 (1.6%, `200 / 12240` tokens; mỗi row `10 / 612` tokens)
- Đã làm sạch gì, bỏ gì, vì sao: File `accepted.jsonl` đã lọc giữ lại 100% các sample đạt `verification.passed == true` (`label: PASS`, lý do `earliest_feasible_slot`), loại bỏ các sample thất bại. Khi đưa vào pipeline Lab 21 đã convert sang schema chuẩn `{"id": attempt_id, "group": task.task_id, "prompt": task.question, "completion": output}` và tách theo `group` thành `data/custom/train.jsonl` (20 rows) và `data/custom/dev.jsonl` (5 items).

## Benchmark
- Đo cái gì, vì sao quan trọng với nhóm: Đo độ chính xác khi chọn slot khả dụng sớm nhất thỏa mãn ràng buộc (ngày, thời lượng, buổi) và xuất đúng định dạng JSON `{"slot_id": "..."}` không kèm văn bản thừa. Đây là bài toán kết hợp suy luận ràng buộc và tuân thủ schema đầu ra chặt chẽ.
- Nguồn và số item: Tách `15%` theo `group = task_id` từ `/content/accepted_custom.jsonl` thành `data/custom/dev.jsonl` (`5` items, `k=3` → `15` episodes) · scorer: `json` · ngưỡng PASS: `1.0`
- Vì sao benchmark là held-out: Tách hoàn toàn theo `group = task_id` để các sample của cùng một task không nằm ở cả hai phía train và dev; overlap exact / near / group = 0 / 0 / 0 (đã kiểm tra qua `1_mask_audit.py` và `3_compare.py`).
- Scorer có thể sai ở đâu (đúng mà bị chấm sai, sai mà vẫn qua): Scorer `json` có thể chấm sai nếu model trả về đúng `slot_id` nhưng bọc trong markdown code fence hoặc thêm lời giải thích; ngoài ra, với cỡ mẫu nhỏ (train 20 rows / 3 steps, dev 5 items), `base-custom-few` đạt `pass^k = 1.00` (4-shot, `3033` prompt tok/call) còn `adapted-custom-zero` đạt `0.20` (`pass^1 = 0.40`).

## Regression
- Đo thứ gì không được train: LogiX SQL (`--regress logix-sql`, 60 dev tasks × 3 trials = 180 episodes, cùng prompt `few`) để kiểm tra hiện tượng quên sau fine-tune; kết quả `pass^k` giảm nhẹ từ `0.17` (`0.1667`) xuống `0.10` (delta `-0.0667`, `format` giảm từ `0.68` xuống `0.62`).
