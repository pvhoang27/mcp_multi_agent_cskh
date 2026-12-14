# Đội ngũ Agent CSKH cho shop thời trang online: hệ thống đa agent với MCP

Hệ thống **nhiều nhân viên AI** cho shop thời trang online **TrendVN**. Mỗi nhân viên là một agent có quyền dùng nhiều MCP server: quản lý đơn hàng, tra tỷ giá, gửi thông báo nội bộ, lưu báo cáo ra file. Mỗi nhân viên còn có **một researcher riêng** (agent con) để nghiên cứu thị trường, với trí nhớ riêng.

Xây bằng **OpenAI Agents SDK** + **MCP**, chạy **miễn phí, không cần API key nào**: model **Qwen3 14B** qua **Ollama** trên GPU Kaggle, tìm kiếm bằng **DuckDuckGo**.

---

## Nội dung thư mục

| File | Vai trò |
|---|---|
| `mcp_multi_agent_cskh.ipynb` | Notebook chính: test từng thành phần → nhân viên hoàn chỉnh → cả đội chạy song song |
| `nhan_vien.py` | **Lớp `NhanVien`**: đóng gói một nhân viên (agent + researcher + MCP servers + nhiệm vụ luân phiên) |
| `mcp_params_shop.py` | **Cấu hình MCP server**: server nào dành cho nhân viên, server nào cho researcher |
| `templates_shop.py` | **Prompt**: system prompt và nội dung các nhiệm vụ |
| `donhang.py`, `donhang_server.py` | MCP server quản lý đơn hàng (SQLite) |
| `dulieu_vn.py`, `dulieu_vn_server.py` | MCP server dữ liệu Việt Nam: tỷ giá Vietcombank, giá vàng SJC, BĐS |
| `thong_bao_server.py` | MCP server thông báo nội bộ: ghi log SQLite, tuỳ chọn gọi webhook n8n |
| `search_server.py` | MCP server tìm kiếm web (DuckDuckGo, không cần key) |

Notebook tự tạo lại toàn bộ file `.py` bằng `%%writefile`, nên trên Kaggle **chỉ cần import notebook**.

---

## Kiến trúc

```
                    ┌─────────────────────── Nhân viên (Agent) ───────────────────────┐
                    │  instructions: nhan_vien_instructions(ten, chuc_vu)            │
                    │                                                                │
  MCP servers ──────┤  donhang_server      → tạo / xem / cập nhật đơn, doanh thu     │
  của nhân viên     │  dulieu_vn_server    → tỷ giá, giá vàng                        │
                    │  thong_bao_server    → gửi thông báo, xem log                  │
                    │  server-filesystem   → ghi báo cáo vào sandbox/                │
                    │                                                                │
  Tool              │  researcher  ◄── Agent con (agent.as_tool)                     │
                    └───────────────────────────│────────────────────────────────────┘
                                                │
                    ┌───────────── Researcher (Agent con) ─────────────┐
  MCP servers ──────┤  search_server   → tìm kiếm web                  │
  của researcher    │  server-memory   → knowledge graph RIÊNG          │
                    │                    memory/<ten_nhan_vien>.db      │
                    └──────────────────────────────────────────────────┘
```

**Phân quyền theo vai trò:** nhân viên được thao tác đơn hàng và ghi file. Researcher chỉ được tìm kiếm và ghi nhớ, không chạm vào đơn hàng. Mỗi agent chỉ thấy đúng những tool nó cần.

**Trí nhớ riêng từng nhân viên:** researcher của An lưu vào `memory/an.db`, của Bình vào `memory/binh.db`… nên các nhân viên không lẫn kiến thức của nhau.

---

## Thiết kế trước khi code: 5 câu hỏi

| Câu hỏi | Trả lời trong hệ thống này |
|---|---|
| Có những vai trò nào? | Nhân viên (xử lý nghiệp vụ) và Researcher (nghiên cứu thị trường) |
| Mỗi vai trò cần tool gì? | Nhân viên: đơn hàng, tài chính, thông báo, file. Researcher: tìm kiếm, trí nhớ |
| Agent phối hợp thế nào? | Researcher là **tool** của nhân viên (`as_tool`): nhân viên giao việc rồi nhận kết quả về |
| Dữ liệu dùng chung hay riêng? | Đơn hàng, thông báo, thư mục báo cáo: **dùng chung**. Trí nhớ researcher: **riêng** |
| Kết quả đi đâu? | Báo cáo `.md` trong `sandbox/`, log thông báo trong `thong_bao.db` |

---

## Ba nhiệm vụ luân phiên

`NhanVien.run()` mỗi lần chạy sẽ làm **một** nhiệm vụ, xoay vòng qua 3 nhiệm vụ:

| # | Nhiệm vụ | Nhân viên làm gì | File báo cáo |
|---|---|---|---|
| 1 | Xử lý đơn hàng | Lọc đơn `cho_xac_nhan` → chuyển `dang_xu_ly`, xem tỷ giá USD, gửi thông báo | `sandbox/bao_cao_xu_ly_<ten>.md` |
| 2 | Phân tích doanh thu | Doanh thu + tỷ giá + **researcher** tìm xu hướng thời trang → báo cáo, thông báo | `sandbox/phan_tich_thi_truong_<ngày>.md` |
| 3 | Tái cân bằng chiến lược | Tìm đơn tồn đọng + **researcher** tìm chiến lược xử lý đơn → đề xuất cải tiến | `sandbox/chien_luoc_<ten>.md` |

---

## Cấu trúc notebook

| Phần | Nội dung |
|---|---|
| **Thiết lập môi trường** | Cài thư viện, Node.js + 2 server npm, Ollama + `qwen3:14b`, tạo các file `.py` |
| Dữ liệu mẫu | Tạo 6 đơn hàng, cập nhật vài trạng thái |
| Test researcher | Chạy researcher **một mình**: tìm 3 xu hướng thời trang |
| Test nhân viên An | Nhân viên + researcher làm nhiệm vụ "Phân tích doanh thu" |
| Kiểm tra kết quả | Xem file trong `sandbox/` và 5 thông báo gần nhất |
| Dùng lớp `NhanVien` | Cùng việc trên nhưng gọn trong 2 dòng: `NhanVien("An").run()` |
| Cả đội chạy song song | 4 nhân viên (An, Bình, Chi, Dũng) chạy cùng lúc bằng `asyncio.gather` |
| Thống kê | Tổng số MCP server và tool mỗi nhân viên được dùng |

### Từ notebook đến module production

Phần "Test nhân viên An" viết toàn bộ logic ngay trong notebook. Lớp `NhanVien` đóng gói **đúng logic đó** thành module dùng lại được:

```python
an = NhanVien("An", chuc_vu="Nhân viên CSKH")
await an.run()
```

Tách thành 3 file theo trách nhiệm:
- `mcp_params_shop.py`: **cấu hình**. Đổi server không phải sửa logic.
- `templates_shop.py`: **prompt**. Chỉnh câu chữ không phải sửa code.
- `nhan_vien.py`: **logic**. Tạo agent, chọn nhiệm vụ, chạy.

### `AsyncExitStack`: mở nhiều MCP server gọn gàng

```python
async with AsyncExitStack() as stack:
    servers = [await stack.enter_async_context(MCPServerStdio(params=p)) for p in params]
```

Thay cho việc lồng 6–7 khối `async with` vào nhau. Khi ra khỏi khối, mọi server tự đóng.

---

## Hướng dẫn chạy trên Kaggle

1. Vào [kaggle.com/code](https://www.kaggle.com/code), chọn **New Notebook**, rồi **File → Import Notebook** và chọn `mcp_multi_agent_cskh.ipynb`.
2. Ở panel bên phải, mục **Settings**:
   - **Accelerator**: `GPU T4 x2`
   - **Internet**: `On`
3. **Save Version → Save & Run All (Commit)**, rồi quay lại xem kết quả sau.

> ⏳ **Đây là notebook nặng.** Mỗi nhân viên được gọi tool tới 45 lượt (`max_turns=45`), cộng thêm researcher. Cell "cả đội chạy song song" chạy **4 nhân viên** cùng lúc, trong khi GPU chỉ phục vụ 2 yêu cầu một lúc (`OLLAMA_NUM_PARALLEL=2`). Cell này có thể mất **từ 30 phút tới hơn 1 giờ**. Nếu chỉ muốn học cơ chế, có thể bỏ qua cell đó hoặc giảm danh sách xuống 2 nhân viên.

### Kết quả nằm ở đâu

| Kết quả | Vị trí (tab **Output** của version trên Kaggle) |
|---|---|
| Báo cáo của nhân viên | `sandbox/*.md` |
| Log thông báo | `thong_bao.db` (cell kiểm tra in 5 dòng gần nhất) |
| Đơn hàng | `donhang.db` |
| Trí nhớ researcher | `memory/<ten>.db` |

### Đổi model

Notebook đặt `MODEL_NAME = "qwen3:14b"` và truyền xuống `nhan_vien.py` qua biến môi trường `LLM_MODEL`. Muốn dùng dịch vụ online có API chuẩn OpenAI thì đặt thêm `LLM_BASE_URL` và `LLM_API_KEY`.

---

## Xử lý lỗi thường gặp

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---|---|---|
| `FileNotFoundError: /Users/macos/...` | Dùng file cấu hình gốc có đường dẫn macOS ghi cứng | Dùng `mcp_params_shop.py` trong thư mục này (đã đổi thành `python` / `node`) |
| `'Tool' object has no attribute 'inputSchema'` | Thư viện `mcp` bản 2.x | Notebook đã cài `"mcp<2"`; nếu vẫn lỗi: Restart session rồi Run All |
| `ollama ps` hiện `CPU` | Chưa bật GPU | Settings → Accelerator → GPU T4 x2, rồi Restart session |
| `MaxTurnsExceeded` | Nhân viên chưa xong sau 45 lượt | Chạy lại; model nhỏ đôi khi đi vòng |
| Không có file trong `sandbox/` | Nhân viên không gọi `write_file` thật (chỉ "kể" là đã ghi) | Chạy lại; xem log tool đã gọi |
| Giá vàng báo lỗi `403` | SJC chặn truy cập tự động | Không ảnh hưởng phần còn lại; agent báo không lấy được giá vàng |
| Cell 4 nhân viên chạy quá lâu | 4 nhân viên dùng chung 1 GPU | Dùng Commit để chạy nền, hoặc giảm số nhân viên |
| `database is locked` | Nhiều nhân viên ghi SQLite cùng lúc | Chạy lại; hoặc chạy ít nhân viên song song hơn |

---

## Thay đổi so với mã nguồn gốc

| File | Thay đổi | Lý do |
|---|---|---|
| Notebook | 3 dòng `model="gpt-4o-mini"` → `model=model` | Dùng Qwen3 qua Ollama |
| `nhan_vien.py` | `DEFAULT_MODEL = "gpt-4o-mini"` → model Ollama (đọc `LLM_MODEL`) | Lớp `NhanVien` không truyền model từ notebook |
| `mcp_params_shop.py` | Đường dẫn `/Users/macos/...` → `python` / `node` | Đường dẫn ghi cứng chỉ chạy được trên máy của tác giả |
| `mcp_params_shop.py` | Tavily → `search_server.py` | Tavily cần API key |
| `search_server.py` | File mới | Server tìm kiếm miễn phí thay Tavily |
| Các file còn lại | Giữ nguyên | |
