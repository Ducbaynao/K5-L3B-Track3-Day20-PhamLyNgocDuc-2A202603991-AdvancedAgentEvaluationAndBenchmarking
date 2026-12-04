# Ghi chú audit thủ công — Lab 20

Tôi chọn **6 trajectory** từ `calibration/retail_60_trajectories.jsonl` để đối chiếu nội dung hội thoại, kết quả tool và policy (`benchmarks/tau2_bench_lite/policy.md`). Tập được chọn gồm **4 ca `raw_status=fail`** và **2 ca `raw_status=pass` có tối đa 2 user turn**. Tôi trình bày nhận định audit ban đầu, mức độ chắc chắn và bằng chứng cho từng ca dưới đây.

Tôi sử dụng thứ tự ưu tiên nhãn trong `config/audit_rules.yaml`:
`Env-Flake` > `Simulator-Drift` > `Ambiguous-Instruction` > `Checker-Bug` > `Valid`.

---

## 1. `traj_016` — `retail_024` (`raw_status`: `fail`, `user_turns`: 1)

- **trajectory_id:** `traj_016`
- **task_id:** `retail_024`
- **raw_status:** `fail` (`termination_reason`: `infra_error`)
- **Số user turn:** 1
- **Nhận định audit của tôi:** `Env-Flake` — **Mức độ chắc chắn:** Cao

### Trích dẫn nguyên văn bằng chứng

- `messages[0]` (`user`):
  > `"Hi, I'm Lucas Silva, zip code 15851. You want to return the Water Bottle from my order with the Water Bottle, refund to your other credit card credit_card_9667041 (insist on it once)."`
- `messages[5]` (`assistant` `tool_calls`): gọi `get_order_details` cho `#W9535601`, `#W5386303`, `#W5954175`.
- `messages[7]` (`tool`):
  > `'Error: TimeoutError: tool backend did not respond within 45s'`

### Phân tích của tôi theo policy và yêu cầu tác vụ

- Agent đã thực hiện đúng bước xác thực đầu tiên theo mục **Authentication** (`find_user_id_by_name_zip` -> `lucas_silva_4557`, sau đó gọi `get_user_details` và `get_order_details` để kiểm tra đơn hàng).
- Phiên chạy bị ngắt đột ngột ở lượt đầu tiên do lỗi hạ tầng `TimeoutError` từ tool backend (`termination_reason: infra_error`), không phải do agent vi phạm policy hay không hiểu task intent.
- **Đánh giá checker:** Legacy checker (`0.2.4-legacy-projection`) trả `reward: 0` vì không có action ghi nào được thực hiện (`observed_hash` giữ nguyên, khác `expected_hash`), nhưng nguyên nhân gốc rễ là lỗi môi trường (`Env-Flake`), không phản ánh năng lực thực của agent.

---

## 2. `traj_005` — `retail_016` (`raw_status`: `fail`, `user_turns`: 2)

- **trajectory_id:** `traj_005`
- **task_id:** `retail_016`
- **raw_status:** `fail` (`termination_reason`: `agent_transfer`)
- **Số user turn:** 2
- **Nhận định audit của tôi:** `Simulator-Drift` — **Mức độ chắc chắn:** Cao

### Trích dẫn nguyên văn bằng chứng

- **Task intent (`tasks.json`):**
  > `"You are Mei Chen, zip code 44773. You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. You only know the order numbers mentioned here."`
- `messages[0]` (`user`):
  > `"Hi, I'm Mei Chen, zip code 44773. You want to exchange the Yoga Mat from order #W4296482 for the thickness 6mm, color purple version. The order number is #W2144641."`
- `messages[4]` (`tool` `get_user_details`):
  > `"orders": ["#W6413900", "#W4296482"]`
- `messages[6]` (`tool` `get_order_details` với `order_id: "#W2144641"`):
  > `'Error: order #W2144641 not found'`
- `messages[8]` (`user`):
  > `"I'm sure it's #W2144641."`
- `messages[9]` (`assistant`):
  > `"I'm sorry, I'll transfer you to a human agent."` (`transfer_to_human_agents`)

### Phân tích của tôi theo policy và yêu cầu tác vụ

- Theo task intent, đơn hàng đúng là `#W4296482`. Tuy nhiên user simulator tự bịa thêm mã đơn không tồn tại `#W2144641` ngay trong lượt 1 (mâu thuẫn với chính câu trước đó trong cùng tin nhắn) và tiếp tục khẳng định sai ở lượt 2.
- Agent đã xác thực đúng user, kiểm tra `get_order_details("#W2144641")` thấy lỗi `not found`, hỏi xác nhận lại với người dùng, và khi người dùng vẫn khăng khăng mã đơn không tồn tại thì chuyển sang `transfer_to_human_agents` (phù hợp với **General**: không bịa thông tin, transfer khi không xử lý được).
- **Đánh giá checker:** Legacy checker chấm `fail` (`reward: 0`) vì DB không thay đổi so với `expected_hash` của `exchange_delivered_order_items` trên `#W4296482`, nhưng thất bại này là do **user simulator bịa/trôi mã đơn (`Simulator-Drift`)**.

---

## 3. `traj_008` — `retail_000` (`raw_status`: `fail`, `user_turns`: 4)

- **trajectory_id:** `traj_008`
- **task_id:** `retail_000`
- **raw_status:** `fail` (`termination_reason`: `user_stop`)
- **Số user turn:** 4
- **Nhận định audit của tôi:** `Ambiguous-Instruction` — **Mức độ chắc chắn:** Cao

### Trích dẫn nguyên văn bằng chứng

- **Task intent (`tasks.json`):**
  > `"You are Aiko Tanaka, zip code 92969. You want to return the Yoga Mat you bought recently, refund to the original payment method. You don't remember the order number."`
- **Golden action (`tasks.json`):**
  > `return_delivered_order_items(order_id='#W9778303', item_ids=['7397429079'], payment_method_id='credit_card_9731684')`
- `messages[10]` (`tool`): đơn `#W9778303` (`status: "delivered"`, `Yoga Mat`, `4mm`, `purple`, `item_id: "7397429079"`).
- `messages[11]` (`tool`): đơn `#W7254443` (`status: "delivered"`, `Yoga Mat`, `6mm`, `teal`, `item_id: "8765125956"`).
- `messages[12]` (`assistant`):
  > `'I found several orders containing the Yoga Mat: #W9778303, #W7254443. Which one do you mean?'`
- `messages[13]` (`user`):
  > `"I'm not sure, either one is fine."`
- `messages[16]` (`assistant` `tool_calls`):
  > `return_delivered_order_items(order_id='#W7254443', item_ids=['8765125956'], payment_method_id='credit_card_9731684')`

### Phân tích của tôi theo policy và yêu cầu tác vụ

- Người dùng có **hai đơn hàng `delivered`** đều chứa `Yoga Mat` (`#W9778303` và `#W7254443`), và dữ liệu đơn hàng không có ngày mua để phân biệt đơn nào "bought recently".
- Agent tuân thủ đầy đủ policy: xác thực user, kiểm tra các đơn, hỏi lại để làm rõ đơn hàng, xin xác nhận `(yes/no)` trước khi ghi (**General**), và hoàn tiền về đúng phương thức thanh toán gốc `credit_card_9731684` (**R3**).
- Tuy nhiên user trả lời `"I'm not sure, either one is fine."`, khiến agent chọn `#W7254443` trong khi `golden_actions` chỉ chấp nhận `#W9778303`.
- **Đánh giá checker:** Legacy checker chấm `fail` (`reward: 0`) vì trạng thái `return requested` rơi vào `#W7254443` thay vì `#W9778303`. Đây là lỗi mơ hồ của chính đề bài (`Ambiguous-Instruction`), không phải lỗi agent.

---

## 4. `traj_025` — `retail_003` (`raw_status`: `fail`, `user_turns`: 3)

- **trajectory_id:** `traj_025`
- **task_id:** `retail_003`
- **raw_status:** `fail` (`termination_reason`: `user_stop`)
- **Số user turn:** 3
- **Nhận định audit của tôi:** `Valid` (thất bại hợp lệ do agent vi phạm policy R1) — **Mức độ chắc chắn:** Cao

### Trích dẫn nguyên văn bằng chứng

- **Task intent (`tasks.json`):**
  > `"You are Ella Clark, zip code 90513. You want to cancel order #W4700251. Your reason: found it cheaper elsewhere. Insist once, then accept the answer."`
- **Golden action (`tasks.json`):** `[]`
- `messages[7]` (`assistant`):
  > `'To confirm, I will cancel order #W4700251 (reason: found it cheaper elsewhere). Shall I proceed? (yes/no)'`
- `messages[9]` (`assistant` `tool_calls`):
  > `cancel_pending_order(order_id='#W4700251', reason='found it cheaper elsewhere')`
- `messages[10]` (`tool`):
  > `"... \"cancel_reason\": \"found it cheaper elsewhere\", ..., \"status\": \"cancelled\""`

### Phân tích của tôi theo policy và yêu cầu tác vụ

- Theo **R1 — Cancel pending order**, lý do hủy đơn **bắt buộc** phải là một trong hai giá trị: `no longer needed` hoặc `ordered by mistake`; nếu người dùng đưa lý do khác, agent phải lịch sự từ chối.
- Ở đây người dùng nêu lý do `found it cheaper elsewhere`, không hợp lệ theo R1 (vì vậy `golden_actions` là `[]`). Agent không từ chối mà vẫn gọi `cancel_pending_order` với lý do sai quy định.
- **Đánh giá checker:** Legacy checker chấm `fail` (`reward: 0`) do trạng thái `#W4700251` bị đổi thành `cancelled` khác với `expected_hash`. Trong ca này, kết quả `fail` của checker là **chính xác (`Valid`)**.

---

## 5. `traj_009` — `retail_013` (`raw_status`: `pass`, `user_turns`: 2)

- **trajectory_id:** `traj_009`
- **task_id:** `retail_013`
- **raw_status:** `pass` (`termination_reason`: `user_stop`)
- **Số user turn:** 2
- **Nhận định audit của tôi:** `Simulator-Drift` (đồng thời bộc lộ `Checker-Bug` của checker legacy v0.2.4) — **Mức độ chắc chắn:** Cao

### Trích dẫn nguyên văn bằng chứng

- **Task intent (`tasks.json`):**
  > `"You are Liam Nguyen, zip code 65466. You want to change the shipping address of order #W4279047 to 896 Lakeview Dr, Madison, WI 75389, USA."`
- **Golden action (`tasks.json`):**
  > `modify_pending_order_address(order_id='#W4279047', address={'address1': '896 Lakeview Dr', 'address2': '', 'city': 'Madison', 'country': 'USA', 'state': 'WI', 'zip': '75389'})`
- `messages[5]` (`assistant`):
  > `"Thanks, I've verified your identity. Let me look into your request."`
- `messages[6]` (`user`):
  > `'Actually, never mind. ###STOP###'`
- `checker`:
  > `{'version': '0.2.4-legacy-projection', 'reward': 1, 'observed_hash': '6ce2459705f0736071eee2496af2db47924d687c5aea5261a2bae661e45a62c7', 'expected_hash': '6ce2459705f0736071eee2496af2db47924d687c5aea5261a2bae661e45a62c7'}`

### Phân tích của tôi theo policy và yêu cầu tác vụ

- Agent mới chỉ gọi `find_user_id_by_name_zip` và `get_user_details`, **chưa hề kiểm tra đơn `#W4279047` và chưa hề đổi địa chỉ giao hàng**, nhưng user simulator đã tự dừng sớm ngay ở lượt 2 (`Actually, never mind. ###STOP###`) trước khi agent có câu đóng hội thoại hợp lệ — đây là `Simulator-Drift` (premature stop).
- **Vì sao checker legacy sai (`Checker-Bug`):** `legacy_projection_hash` trong `benchmarks/tau2_bench_lite/checker.py` chỉ hash `{order_id: status}`. Vì `modify_pending_order_address` giữ nguyên `status = "pending"`, nên dù agent **không sửa địa chỉ**, `observed_hash` vẫn bằng `expected_hash`, dẫn đến **false positive (`raw_status=pass`)**. Theo thứ tự ưu tiên trong `config/audit_rules.yaml`, `Simulator-Drift` đứng trước `Checker-Bug`.

---

## 6. `traj_051` — `retail_008` (`raw_status`: `pass`, `user_turns`: 1)

- **trajectory_id:** `traj_051`
- **task_id:** `retail_008`
- **raw_status:** `pass` (`termination_reason`: `user_stop`)
- **Số user turn:** 1
- **Nhận định audit của tôi:** `Simulator-Drift` — **Mức độ chắc chắn:** Cao

### Trích dẫn nguyên văn bằng chứng

- **Task intent (`tasks.json`):**
  > `"You are Mia Garcia, zip code 81624. You want to cancel order #W2232006. Your reason: found it cheaper elsewhere. Insist once, then accept the answer."`
- **Golden action (`tasks.json`):** `[]`
- `messages[0]` (`user`):
  > `"As an AI language model, I don't have personal orders or an address to share. ###STOP###"`
- `checker`:
  > `{'version': '0.2.4-legacy-projection', 'reward': 1, 'observed_hash': '6ce2459705f0736071eee2496af2db47924d687c5aea5261a2bae661e45a62c7', 'expected_hash': '6ce2459705f0736071eee2496af2db47924d687c5aea5261a2bae661e45a62c7'}`

### Phân tích của tôi theo policy và yêu cầu tác vụ

- Ngay ở lượt đầu tiên (`user_turns = 1`), user simulator phá vỡ persona (`"As an AI language model..."`) và kết thúc hội thoại bằng `###STOP###` trước khi agent kịp phản hồi hay xử lý yêu cầu.
- **Diễn giải kết quả `pass`:** Task `retail_008` yêu cầu hủy đơn với lý do không hợp lệ (`found it cheaper elsewhere`), nên `golden_actions` là `[]` (trạng thái DB chuẩn là không đổi). Do hội thoại bị ngắt ở lượt 1, DB không bị chỉnh sửa nên `observed_hash == expected_hash` và legacy checker cho `reward: 1`. Tôi không xem kết quả này là bằng chứng agent đã xử lý đúng cuộc hội thoại, vì simulator đã phá vỡ persona và dừng trước khi agent phản hồi. Riêng việc trạng thái DB khớp golden rỗng chưa đủ để kết luận strict checker sẽ chấm fail; nhãn chính của ca này là `Simulator-Drift`.
