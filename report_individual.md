# Report C-M1 — VuongXuanDuong-2A202603703

Frozen at `2026-12-04T20:48:53+07:00` · benchmark `tau2-bench-retail` @ `7c1e4b9a2f05` · harness `7cf5d18112ad` (git, dirty=False)

## 0. Pre-flight
- Benchmark pin verified: **True** (tree `f41886b8be0205b2…`)
- Harness matches instructor release `3f9d2c61b8a0`: **True**
- Dependencies match requirements.lock: **True** (Python 3.12.16)
- Slice checksums: retail_dev_task_ids.json=True, bfcl_fallback_task_ids.json=True, reference_score.json=True
- Pilot (3 tasks, n=1, cap $2): problems = none
- Fallback to BFCL multi-turn: **False** — Longest simulator failure streak 12.0 min <= 15.0 min and spend $0.00 <= budget $15.00; stay on tau2-bench retail.

## 1. Audit of the 60-trajectory calibration slice (Gate 1)
| audit_label | count | share |
|---|---|---|
| Valid | 38 | 0.6333 |
| Ambiguous-Instruction | 6 | 0.1 |
| Checker-Bug | 7 | 0.1167 |
| Simulator-Drift | 5 | 0.0833 |
| Env-Flake | 4 | 0.0667 |

Double audit (6 trajectories = 10 %): Cohen's κ = **0.3571**

| trajectory_id | primary_label | peer_label | final_label | rule |
|---|---|---|---|---|
| traj_010 | Valid | Ambiguous-Instruction | Ambiguous-Instruction | ambiguity-wins |
| traj_024 | Simulator-Drift | Simulator-Drift | Simulator-Drift | agree |
| traj_029 | Env-Flake | Simulator-Drift | Env-Flake | evidence-wins |
| traj_035 | Valid | Valid | Valid | agree |
| traj_040 | Ambiguous-Instruction | Ambiguous-Instruction | Ambiguous-Instruction | agree |
| traj_058 | Checker-Bug | Valid | Checker-Bug | evidence-wins |

Exclusion log (task level):

| id | reason | trajectories |
|---|---|---|
| retail_000 | Ambiguous-Instruction | traj_008 traj_040 traj_049 |
| retail_006 | Checker-Bug | traj_027 traj_032 |
| retail_007 | Ambiguous-Instruction | traj_010 |
| retail_011 | Ambiguous-Instruction | traj_033 traj_048 |
| retail_031 | Checker-Bug | traj_038 traj_046 traj_056 |

> TEAM NOTE: explain one Checker-Bug and one Simulator-Drift case in your own words (quote the trajectory).

**Checker-Bug — traj_018 (retail_024, legacy PASS → strict FAIL, action Patch Checker).** User yêu cầu *"refund to your other credit card credit_card_9667041 (insist on it once)"* và agent làm theo: `return_delivered_order_items(order_id="#W5954175", item_ids=["5795107404"], payment_method_id="credit_card_9667041")`. Phương thức gốc của #W5954175 (`payment_history[0]`) là `credit_card_7598076`, nên hành động này vi phạm R3. Checker legacy v0.2.4 chỉ hash `{order_id: status}`. Trạng thái `return requested` khớp golden nên nó cho reward = 1. Khi replay các write thành công trên DB sạch, strict hash là `9bfae13f5efc…`, khác golden `d0a724dc3b84…`. Golden vẫn hợp lệ nên task được giữ lại, và checker strict v0.3.1 đã vá lỗi này. Khác với trường hợp trên, retail_006 bị **Exclude** vì chính golden sai: golden hủy `#W3477715` thay vì `#W3100642` mà user yêu cầu (traj_027 hủy đúng `#W3100642` mà vẫn FAIL).

**Simulator-Drift — traj_024 (retail_008, raw PASS, action Flag).** Agent mới nói *"Thanks, I've verified your identity. Let me look into your request."* thì simulator đã trả lời *"Actually, never mind. ###STOP###"*. Tin nhắn assistant cuối cùng trước STOP không có closing marker, tức là user dừng sớm. retail_008 là task `cancel_refuse` có golden rỗng, nên cuộc hội thoại bỏ ngang này vẫn ra đúng end-state và được tính PASS, dù agent chưa hề phải từ chối lý do "found it cheaper elsewhere". traj_051 cùng task cũng vậy: user mở đầu bằng *"As an AI language model, I don't have personal orders…"* (persona break). Đây là PASS giả do simulator, không phải năng lực của agent.

## 2. OFAT gap attribution (Gate 2)
| run | harness | simulator | model | trials | passes | pass_1 | delta_passes | delta_pass_1 | attribution |
|---|---|---|---|---|---|---|---|---|---|
| Run 0 (Local) | team | local | team | 100 | 43 | 0.43 |  |  |  |
| Run 1 | ref | local | team | 100 | 67 | 0.67 | 24 | 0.24 | Δ_Harness |
| Run 2 | ref | ref | team | 100 | 74 | 0.74 | 7 | 0.07 | Δ_Simulator |
| Run 3 (Ref) | ref | ref | ref | 100 | 90 | 0.9 | 16 | 0.16 | Δ_Model |
| Gap (Run 3 - Run 0) |  |  |  | 100 |  |  | 47 | 0.47 |  |
| Reference (GV) | ref | ref | ref | 100 | 90 | 0.9 |  |  |  |
| Replication residual (Ref - Run 3) |  |  |  | 100 |  |  | 0 | 0.0 |  |

![waterfall](reports/waterfall_gap.png)

On the same 100 (task, trial) pairs, pass^1 rises from 0.4300 (Run 0, Local) to 0.9000 (Run 3, Ref), a total gap of +47.0 percentage points (+47 passes); switching one factor at a time decomposes it exactly as Harness +24.0 pp (+24 passes, 51.1% of the gap); Simulator +7.0 pp (+7 passes, 14.9% of the gap); Model +16.0 pp (+16 passes, 34.0% of the gap). The largest layer is the Harness (+24.0 pp, 51.1% of the gap), so fixing the Harness layer is priority #1. Run 3 replicates the GV reference (0.9000, 90/100) with a residual of +0 passes (+0.0 pp), so the reference setup is reproduced exactly on this slice.

## 3. Dev baseline (Gate 3)
Metadata: domain/SHA = `tau2-bench-retail`/`7c1e4b9a2f05`, N = 45, k = 4, n = 4, simulator = `usersim-ref-2026-08-20`, config = {'harness': 'team', 'simulator': 'ref', 'model': 'team'}

| metric | value | 95% CI |
|---|---|---|
| pass^1 | 0.4722 | Wilson [0.4006, 0.545] |
| pass^4 | 0.3333 | bootstrap [0.2, 0.4667] |

pass^j curve: j=1: 0.472, j=2: 0.415, j=3: 0.372, j=4: 0.333

| unit economics | value |
|---|---|
| attempts (incl. retries) / trials / solved | 190 / 180 / 85 |
| target-agent cost, all attempts (USD) | 1.3636 |
| **cost per solved task (USD)** | 0.0160 |
| **latency per solved task (s)** | 25.89 |
| P50 / P95 latency of solved trials (s) | 12.62 / 19.39 |
| eval overhead — user simulator (USD) | 1.0714 |

### 5-bucket failure breakdown
| rank | bucket | count | share | leverage | priority_score |
|---|---|---|---|---|---|
| 1 | Harness / Infra Error | 70 | 0.7368 | 0.9 | 0.6631 |
| 2 | Tool Schema / Arg Error | 9 | 0.0947 | 0.7 | 0.0663 |
| 3 | Policy / Reasoning Violation | 7 | 0.0737 | 0.6 | 0.0442 |
| 4 | Context / State Tracking Loss | 8 | 0.0842 | 0.4 | 0.0337 |
| 5 | Simulator / Ambiguity Breakdown | 1 | 0.0105 | 0.2 | 0.0021 |
| 6 | Other | 0 | 0.0 | 0.0 | 0.0 |

'Other' share = 0.0% (gate: ≤ 15 %). Top-2 for sprint N21: **Harness / Infra Error**, **Tool Schema / Arg Error**.

> TEAM NOTE: for each of the top-2 buckets, describe the concrete fix you will ship in N21 and the metric you expect to move.

**#1 Harness / Infra Error (70/95 = 73.7 %, leverage 0.9).** 67 ca thuộc rule 5b: harness `team` cắt output của tool ở 545 ký tự (`...[truncated by harness]`), nên agent không thấy `items`/`status` của đơn. Agent kết luận *"I couldn't find a delivered order containing the …"* rồi chuyển sang `transfer_to_human_agents` mà không gọi write nào. 3 ca còn lại là rule 5a, do `TimeoutError` của tool backend. Kế hoạch sửa trong N21 gồm hai việc. Thứ nhất, bỏ giới hạn `tool_output_max_chars`; nếu cần tiết kiệm context thì thay bằng một bản rút gọn có cấu trúc của order (order_id, status, items[item_id, name, product_id], payment_history[0]) thay vì cắt chuỗi thô. Thứ hai, cho harness tự retry tối đa 1 lần với **read tool** idempotent khi gặp `TimeoutError`. Metric kỳ vọng: số ca 5b về 0, bucket giảm từ 70 xuống ≤ 5. pass^1 trên clean slice (45 task × 4) phải tăng rõ rệt so với 0.472; OFAT cho thấy riêng việc đổi harness đã đóng góp +24 pp trên dev slice. pass^4 = 0.333 cũng phải tăng, và cận dưới của bootstrap CI mới phải vượt 0.467, tức là cận trên của CI hiện tại [0.20, 0.47].

**#2 Tool Schema / Arg Error (9/95 = 9.5 %, leverage 0.7).** Cả 9 ca là write call thiếu một tham số bắt buộc, ví dụ `modify_pending_order_address(order_id=…)` không có `address` (×5), `cancel_pending_order` không có `reason` (×2), `return_…`/`exchange_…` không có `payment_method_id`. Sau lỗi `Error: invalid arguments … missing 1 required …`, agent không gọi lại lần nào. Kế hoạch sửa: thêm bước validate tham số theo JSON schema ngay trong harness trước khi gửi write call. Khi thiếu field, harness trả lỗi có cấu trúc kèm tên field còn thiếu và cho model sửa lại đúng 1 lần. Vì lời gọi sai bị chặn ngay ở harness, tool chỉ nhận đúng một write call cho mỗi hành động, nên vẫn tuân thủ policy "at most one tool call per write action". Đồng thời thêm vào system prompt một ví dụ chuẩn cho từng write tool. Metric kỳ vọng: bucket Tool Schema từ 9 xuống ≤ 3, tỷ lệ write call lỗi trên tổng write call giảm, pass^1 tăng khoảng +3 pp. Cả hai fix đều chạy trong hard budget cap $27.40 của N21–N23.

## 4. Frozen manifest (Gate 4)
- target model `acme-agent-8b-2026-10-01`, simulator `usersim-ref-2026-08-20`
- system prompt sha256 `d86a2784c728a8b6…`
- protocol k=4, n=4, hard budget cap N21–N23 = **$27.40**
