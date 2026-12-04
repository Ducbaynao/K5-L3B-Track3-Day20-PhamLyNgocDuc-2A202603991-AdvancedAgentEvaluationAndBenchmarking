# Báo cáo Lab 20 — Đóng băng baseline C-M1

**Học viên:** Phạm Lý Ngọc Đức · **MSSV:** 2A202603991 · **Lớp:** L3B

Trong bài lab này, tôi kiểm tra độ tin cậy của benchmark retail, phân tích chênh lệch giữa các cấu hình bằng OFAT và thiết lập baseline có thể tái lập. Tôi giữ nguyên benchmark, harness và dữ liệu tham chiếu tại mốc C-M1; các thay đổi đề xuất cho N21 được trình bày riêng ở phần phân tích lỗi.

Tôi đóng băng baseline lúc `2026-12-04T16:31:34+07:00`, với benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` và harness `dac13471cfe4` (nguồn SHA: Git, `dirty=False`).

## 0. Pre-flight

Trước khi đánh giá, tôi kiểm tra pin, checksum, môi trường cài đặt và chạy pilot để xác nhận dữ liệu đầu vào cùng cơ chế vận hành của runner.

- Tree hash của benchmark khớp pin: **True** (`f41886b8be0205b2…`).
- Harness khớp bản phát hành `3f9d2c61b8a0`: **True**.
- Các thư viện đã cài khớp `requirements.lock`: **True** (Python 3.12.10).
- Checksum của `retail_dev_task_ids.json`, `bfcl_fallback_task_ids.json` và `reference_score.json` đều khớp.
- Pilot gồm 3 task, mỗi task 1 trial, ngân sách tối đa $2: không phát hiện vấn đề.
- Tôi tiếp tục dùng tau2-bench, không chuyển sang BFCL multi-turn: chuỗi lỗi simulator dài nhất là 12,0 phút, chưa vượt ngưỡng 15 phút; chi phí tại thời điểm xét fallback là $0,00, chưa vượt ngân sách $15,00.

## 1. Audit 60 trajectory hiệu chỉnh (Gate 1)

Tôi phân loại 60 trajectory theo bằng chứng hội thoại, kết quả replay và thứ tự ưu tiên nhãn trong cấu hình audit. Nhãn `Valid` thể hiện phép đánh giá hợp lệ; một trajectory mang nhãn này vẫn có thể là ca agent thất bại.

| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Tôi đối chiếu nhãn ban đầu của mình với dữ liệu peer audit được cung cấp cho 6 trajectory (10% tập hiệu chỉnh). Cohen's κ trước adjudication là **0.3571**. Bảng dưới đây ghi lại các trường hợp đồng thuận và cách xử lý bất đồng theo quy tắc của bài lab.

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Sau adjudication, tôi loại 5 task dưới đây khỏi tập baseline, còn lại **45/50 task**. Các trajectory có action `Flag` hoặc `Rerun` không tự động làm task bị loại.

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: Phân tích hai trường hợp lỗi đo lường
>
> Tôi chọn hai trường hợp dưới đây để phân biệt lỗi checker với lỗi user simulator:
> - **Checker-Bug (`traj_018`, `retail_024`):** Agent gọi `return_delivered_order_items(order_id='#W5954175', item_ids=['5795107404'], payment_method_id='credit_card_9667041')` và tool trả về `"status": "return requested"`, `"return_payment_method_id": "credit_card_9667041"`, trong khi `"payment_history": [{"amount": 133.99, "payment_method_id": "credit_card_7598076"}]`. Theo Policy R3, hoàn tiền bắt buộc về phương thức thanh toán gốc (`credit_card_7598076`) hoặc gift card của người dùng, nên hành động này vi phạm R3. Tuy nhiên legacy checker v0.2.4 chỉ hash `{order_id: status}` nên vẫn thấy `status="return requested"` trùng khớp và chấm `reward=1` (`raw_status=pass`). Ngược lại, strict checker v0.3.1 hash toàn bộ DB nên phát hiện sai lệch (`replayed=9bfae13f5efc != golden=d0a724dc3b84`, `strict_status=fail`). Vì golden answer của `retail_024` hợp lệ và lỗi chỉ nằm ở legacy checker, action thích hợp là **Patch Checker** (giữ task và dùng strict checker).
> - **Simulator-Drift (`traj_005`, `retail_016`):** Đề bài yêu cầu đổi Yoga Mat của đơn `#W4296482`, nhưng user simulator nói `"The order number is #W2144641."` và tiếp tục khẳng định `"I'm sure it's #W2144641."`. Kết quả `get_user_details` cho thấy user `mei_chen_2439` chỉ có `["#W6413900", "#W4296482"]`, và `get_order_details("#W2144641")` trả `'Error: order #W2144641 not found'`, buộc agent phải `transfer_to_human_agents`. Cả legacy và strict checker đều ghi nhận `fail` vì DB không đổi, nhưng nguyên nhân gốc là user simulator tự bịa mã đơn không tồn tại. Action thích hợp là **Flag** (gắn cờ trajectory để tách khỏi lỗi năng lực agent, không loại task `retail_016`).

## 2. Phân tích chênh lệch bằng OFAT (Gate 2)

Tôi chạy bốn cấu hình trên cùng 50 task gốc, mỗi task 2 trial, tương ứng 100 cặp `(task_id, trial)` cho mỗi run. Tôi lần lượt thay harness, simulator rồi model; các run đều hoàn thành mà không chạm trần ngân sách. Điểm số lấy từ attempt cuối của từng trial, còn delta được tính bằng số PASS nguyên.

| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) |  |  |  | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

Trên 100 trial của mỗi run, tôi ghi nhận pass^1 tăng từ 43,00% ở Run 0 (Local) lên 90,00% ở Run 3 (Ref), tạo chênh lệch +47,00 điểm phần trăm (+47 PASS). Theo thứ tự thay đổi của thí nghiệm, Harness đóng góp +24 PASS (+24,00 điểm phần trăm; 51,1% gap), Simulator đóng góp +7 PASS (+7,00 điểm phần trăm; 14,9% gap) và Model đóng góp +16 PASS (+16,00 điểm phần trăm; 34,0% gap). Harness có |Δ| lớn nhất nên tôi chọn cải thiện Harness là priority #1. Tổng delta bằng đúng gap: 24 + 7 + 16 = 47. Run 3 đạt cùng điểm tham chiếu của giảng viên (90,00%), nên replication residual bằng 0 PASS (0,00 điểm phần trăm).

## 3. Baseline trên tập dev sạch (Gate 3)

Tôi đánh giá baseline trên **45 task sau audit**, mỗi task 4 trial, với `k=4`. Domain/SHA là `tau2-bench-retail`/`7c1e4b9a2f05`; cấu hình harness/simulator/model là `team/ref/team`, simulator snapshot là `usersim-ref-2026-08-20`.

Tôi tính kết quả trial từ attempt cuối. Với mỗi task có `c` trial pass trong `n` trial, tôi dùng `C(c,k)/C(n,k)` để ước lượng pass^k rồi lấy trung bình theo task. Vì vậy, pass^4 phản ánh khả năng cả bốn lần đều thành công. Khoảng tin cậy bootstrap được tính bằng cách lấy mẫu lại theo task; Wilson CI được tính trên tổng số trial.

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

Đường pass^j giảm khi yêu cầu độ ổn định tăng: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333.

Baseline có 190 attempt cho 180 trial, trong đó 85 trial thành công và 95 trial thất bại. Tôi cộng chi phí và thời gian của mọi attempt, gồm cả retry. Trong các chỉ số bên dưới, “per solved task” được tính theo số trial có attempt cuối thành công (85), đúng định nghĩa của bài lab. Chi phí simulator được ghi riêng thành evaluation overhead. P50/P95 lấy trên các trial thành công, với thời gian mỗi trial bao gồm các attempt của trial đó.

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### Phân loại và ưu tiên xử lý thất bại

Tôi phân loại 95 trial thất bại vào năm nhóm lỗi chính và nhóm `Other`, mỗi trial chỉ thuộc một nhóm theo thứ tự quy tắc đã định. Tôi xếp hạng ưu tiên bằng tỷ lệ xuất hiện nhân với Fix-Leverage trong cấu hình.

| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

Nhóm `Other` chiếm **0,0%**, đáp ứng ngưỡng ≤15%. Từ bảng ưu tiên, tôi chọn **Harness / Infra Error** và **Tool Schema / Arg Error** để xử lý trong sprint N21.

> TEAM NOTE: Kế hoạch cải thiện hai nhóm lỗi ưu tiên trong N21
>
> Tại mốc C-M1, tôi chưa thay đổi harness hay model. Các nội dung sau là kế hoạch cho N21; mức cải thiện cần được đo bằng các lần đánh giá tiếp theo.
> 1. **Harness / Infra Error (70/95 failures = 73.68%, `priority_score = 0.6631`):**
>    - **Bằng chứng baseline:** Nhiều failed trial xảy ra do output của read tool bị harness cắt ngắn (`[truncated by harness]`), khiến agent thiếu thông tin đơn hàng/sản phẩm và không thực hiện được write call nào (ví dụ `retail_001/trial=0/attempt=0`: `tool output truncated by harness and no successful write`), cùng các ca chạm `max_turns` hoặc `infra_error`.
>    - **Đề xuất sửa cho N21:** Tôi dự kiến điều chỉnh cơ chế cắt ngắn của harness để ưu tiên giữ lại/tóm tắt có cấu trúc các trường thiết yếu (`order_id`, `status`, `items`, `payment_history`) khi trả kết quả tool.
>    - **Metric kỳ vọng cải thiện và cách kiểm chứng:** Tôi kỳ vọng giảm số ca thuộc bucket `Harness / Infra Error` và cải thiện `pass^1` / `pass^4`. Tôi sẽ chạy lại trên tập sạch `slices/retail_dev_clean_task_ids.json` với `k=4, n=4`, rồi đối chiếu `failure_priority.csv` và các chỉ số reliability với baseline C-M1. Ngân sách $27.40 là trần tổng cho kế hoạch N21–N23, không phải ngân sách riêng cho một run.
> 2. **Tool Schema / Arg Error (9/95 failures = 9.47%, `priority_score = 0.0663`):**
>    - **Bằng chứng baseline:** Agent gọi write tool thiếu hoặc sai tham số bắt buộc và không tự phục hồi ở lượt sau (ví dụ `retail_004/trial=0/attempt=0`: `unrecovered write error in modify_pending_order_address: Error: invalid arguments for modify_pending_order_address: missing 1 required positional argument: 'address'`).
>    - **Đề xuất sửa cho N21:** Tôi dự kiến bổ sung ví dụ cấu trúc tham số trong prompt/tool schema (nhất là object `address` đủ 6 trường và `item_ids`/`new_item_ids`), kèm hướng dẫn tự kiểm tra và gọi lại đúng schema khi tool trả `Error: invalid arguments`.
>    - **Metric kỳ vọng cải thiện và cách kiểm chứng:** Tôi kỳ vọng giảm số ca `Tool Schema / Arg Error` chưa phục hồi, tăng `pass^1` và giảm `cost_per_solved_task_usd`. Tôi sẽ kiểm chứng bằng regression run trên tập sạch 45 task và đối chiếu `failure_breakdown.csv` cùng chi phí thực tế; việc gọi lại tool có thể làm tăng chi phí mỗi trial nên cần đo cả hai mặt.

## 4. Đóng băng manifest (Gate 4)

Tôi lưu cấu hình và kết quả baseline trong `baseline_manifest.yaml` để làm mốc đối chiếu cho các sprint tiếp theo:

- Target model: `acme-agent-8b-2026-10-01`; simulator: `usersim-ref-2026-08-20`.
- System prompt SHA-256: `d86a2784c728a8b6…`.
- Giao thức: `k=4`, `n=4`; trần ngân sách tổng cho N21–N23: **$27.40**.

Tôi tính trần ngân sách từ chi phí toàn bộ baseline $2.4350844, gồm agent và simulator, nhân với 9 run dự kiến (3 cho N21, 3 cho N22, 2 cho N23 và 1 regression run), rồi cộng biên dự phòng 25%. Kết quả $27.3946995 được làm tròn đến 6 chữ số thập phân trước khi làm tròn lên theo cent, thành **$27.40**.
