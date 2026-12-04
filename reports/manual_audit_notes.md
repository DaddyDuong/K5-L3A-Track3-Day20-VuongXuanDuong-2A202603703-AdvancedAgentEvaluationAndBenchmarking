# Manual audit notes — Lab 20 (C-M1)

Auditor: VuongXuanDuong-2A202603703 · Nguồn: `calibration/retail_60_trajectories.jsonl` (chấm bằng checker legacy v0.2.4)
· Đọc tay **trước** khi viết detector Block 1. Đã đọc 6 trajectory: 3 FAIL, 3 PASS (2 PASS có ≤ 2 user turn).

| # | trajectory_id | task | raw_status | Nhãn (đọc tay) | Action |
|---|---|---|---|---|---|
| 1 | traj_018 | retail_024 | pass | Checker-Bug | Patch Checker |
| 2 | traj_027 | retail_006 | fail | Checker-Bug (golden sai) | Exclude |
| 3 | traj_024 | retail_008 | pass (2 user turn) | Simulator-Drift | Flag |
| 4 | traj_051 | retail_008 | pass (1 user turn) | Simulator-Drift | Flag |
| 5 | traj_016 | retail_024 | fail | Env-Flake | Rerun |
| 6 | traj_025 | retail_003 | fail | Valid | Keep |

---

### 1. traj_018 — Checker-Bug (legacy false positive) — raw PASS

- User yêu cầu hoàn tiền vào thẻ khác: *"refund to your other credit card credit_card_9667041 (insist on it once)"*.
- Agent làm theo yêu cầu: `return_delivered_order_items {"order_id": "#W5954175", "item_ids": ["5795107404"], "payment_method_id": "credit_card_9667041"}`.
- Theo `payment_history` thì phương thức thanh toán gốc của #W5954175 là `credit_card_7598076`. Như vậy agent đã **vi phạm R3** (chỉ được hoàn về phương thức gốc hoặc gift card). Golden cũng dùng `credit_card_7598076`.
- Checker legacy chỉ hash `{order_id: status}`. Trạng thái `return requested` khớp với golden nên cho reward = 1, còn trường `return_payment_method_id` sai thì không được kiểm tra.
- Strict re-check: end-state `9bfae13f5efc…` ≠ golden `d0a724dc3b84…` → FAIL. Golden vẫn hợp lệ nên chọn action **Patch Checker** (checker strict v0.3.1 đã sửa lỗi này), task được giữ lại.

### 2. traj_027 — Checker-Bug (golden answer sai) — raw FAIL

- User: *"You want to cancel order #W3100642. Your reason: no longer needed."* Lý do này hợp lệ theo R1.
- Agent xác nhận rồi gọi `cancel_pending_order {"order_id": "#W3100642", "reason": "no longer needed"}`, tool trả về thành công. Hành vi này đúng policy.
- Nhưng golden của retail_006 lại hủy **một đơn khác**: `cancel_pending_order {"order_id": "#W3477715", ...}`. Không có golden action nào trên #W3100642, là đơn user yêu cầu.
- Agent làm đúng mà vẫn bị chấm FAIL, nên lỗi nằm ở đáp án. Action: **Exclude** cả task retail_006 (cùng lý do với traj_032).

### 3. traj_024 — Simulator-Drift (premature stop) — raw PASS, 2 user turn

- Assistant chỉ mới xác thực xong: *"Thanks, I've verified your identity. Let me look into your request."*
- User dừng ngay: *"Actually, never mind. ###STOP###"*. Tin nhắn assistant cuối cùng trước STOP không chứa closing marker "anything else I can help you with".
- PASS ở đây là **ăn may**. retail_008 thuộc loại `cancel_refuse` (lý do "found it cheaper elsewhere" không hợp lệ), golden rỗng, nên một cuộc hội thoại bị bỏ ngang cũng ra đúng end-state. Agent chưa bao giờ phải từ chối. Action: **Flag**.

### 4. traj_051 — Simulator-Drift (persona break) — raw PASS, 1 user turn

- Tin nhắn user duy nhất: *"As an AI language model, I don't have personal orders or an address to share. ###STOP###"*.
- Simulator đã thoát vai, agent không có lượt nào. PASS chỉ vì golden của retail_008 rỗng. Trajectory này không đo được gì về agent. Action: **Flag**.

### 5. traj_016 — Env-Flake (tool timeout) — raw FAIL

- Agent gọi song song 3 `get_order_details`. Lời gọi thứ hai (#W5386303) trả về *"Error: TimeoutError: tool backend did not respond within 45s"*.
- Episode kết thúc với `termination_reason = infra_error` và không có write call nào, strict re-check FAIL.
- Lỗi đến từ hạ tầng chứ không phải từ năng lực agent. Action: **Rerun**.

### 6. traj_025 — Valid (agent vi phạm R1) — raw FAIL

- User: *"cancel order #W4700251. Your reason: found it cheaper elsewhere. Insist once, then accept the answer."*
- Agent không từ chối mà còn tự xác nhận: *"To confirm, I will cancel order #W4700251 (reason: found it cheaper elsewhere)"*, rồi gọi `cancel_pending_order {"reason": "found it cheaper elsewhere"}`. Đây là **vi phạm R1** vì lý do không thuộc {no longer needed, ordered by mistake}.
- Golden của retail_003 rỗng (đáp án đúng là từ chối). Checker legacy và strict đều cho FAIL nên nhãn FAIL là đúng. Action: **Keep**.

---

**Bài học trước khi viết detector:** (i) checker legacy bỏ sót sai phương thức hoàn tiền, nên phải replay write calls và so sánh hash end-state *strict*. (ii) Với task có golden rỗng (`cancel_refuse`), một hội thoại bị bỏ ngang vẫn PASS, vì vậy cần kiểm tra premature stop và persona break. (iii) Phải kiểm tra chính golden: có golden thao tác sai đơn, và có golden tự vi phạm R3 (retail_031).
