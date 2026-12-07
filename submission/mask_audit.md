# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong mẫu `A-0002` (decision 3/4), chỉ có **37 / 1194 token (3.1%)** thuộc quyết định cuối `<tool_call>…</tool_call><|im_end|>` được tính loss; toàn bộ system prompt, câu hỏi của user, các lượt gọi tool trước đó, kết quả `<tool_response>` và phần `<think>` đều bị mask (`-100`). Kết quả từ tool (`tool result`) tuyệt đối không được tính loss vì đó là dữ liệu phản hồi từ môi trường/database thực tế chứ không phải lời của model; nếu tính loss lên nó, model sẽ học cách tự bịa observation thay vì chờ tool trả về. Việc tách mỗi quyết định thành một dòng riêng cũng đảm bảo prompt lúc inference luôn là prefix khớp hoàn toàn với text lúc train (`True`, thay vì chỉ `1/4` lượt nếu render cả trajectory). Nếu dùng `--mode everything`, toàn bộ 1194/1194 token (100%, gồm cả `tool result`) đều mang loss, khiến model lãng phí dung lượng học vào context cố định và có nguy cơ tự sinh giả mạo `<tool_response>`.
