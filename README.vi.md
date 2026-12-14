<div align="center">

<a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <strong>Tiếng Việt</strong> · <a href="README.th.md">ไทย</a>

<p><a href="https://mangaflow.cn"><img src="assets/brand.svg" width="226" alt="MangaFlow"></a></p>

<h1>Một yêu cầu cho trợ lý AI, cả loạt phim bắt đầu từ đó.</h1>

<strong>Any Agent. One Prompt. An Entire Series.</strong>

<a href="https://mangaflow.cn/cli/install"><img alt="MangaFlow CLI" src="https://img.shields.io/badge/MangaFlow-CLI-1685e6"></a> <a href="https://agentskills.io/specification"><img alt="Agent Skills" src="https://img.shields.io/badge/Agent-Skills-087e82"></a> <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/commits/main/"><img alt="GitHub · main" src="https://img.shields.io/github/last-commit/mangaflow-duanju/mangaflow-cli-skills"></a>

<a href="#start">Bắt đầu</a> · <a href="#architecture">Kiến trúc</a> · <a href="#studio">Công cụ</a> · <a href="#agents">Kết nối trợ lý</a> · <a href="#examples">Ví dụ</a> · <a href="#faq">Hỏi đáp</a> · <a href="#community">Đóng góp</a>

</div>

MangaFlow là nền tảng sản xuất phim ngắn nhiều tập và truyện tranh chuyển động bằng AI. Với Skill này, trợ lý trên máy của bạn có thể chuyển kịch bản thành phân cảnh, thử một cảnh trên bảng vẽ vô hạn rồi gửi lại bản dựng để bạn chỉnh tiếp. Bạn chọn cảnh và duyệt chi phí.

<p align="center">
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><img src="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-preview.gif" alt="Từ kịch bản đến phân cảnh, giọng thoại và video" width="640"></a><br>
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><strong>↓ Tải video đầy đủ</strong></a> · 29 giây · Tiếng Trung · MP4
</p>

<a name="start"></a>

## Bắt đầu

### 1. Cài CLI và Skill

Chuẩn bị Node.js 20.18.1 trở lên và npm. Với Codex, hãy tải tệp cài đặt chính thức vào thư mục trống, kiểm tra rồi chạy. CLI sẽ được cài toàn cục và Skill cùng tên ở thư mục đích sẽ bị thay thế. Nếu dùng trợ lý khác hoặc bản trong kho này, hãy đọc hướng dẫn kết nối trước. [Cài đặt chính thức](https://mangaflow.cn/cli/install) · [Bảng tương thích](docs/agents.md)

**macOS / Linux / PowerShell 7+** · Windows PowerShell 5.1 → `curl.exe`

```sh
curl -fsSL https://tos.taojinseek.com/mangaflow-cli/releases/install.cjs -o install.cjs
```

```sh
node install.cjs --channel production
mangaflow --version
mangaflow auth status
```

Khởi động lại trợ lý. Nếu chưa đăng nhập, chạy `mangaflow login web` và xác nhận trên trình duyệt. Kiểm tra `mangaflow capabilities` trong cùng không gian làm việc. Không dán mã truy cập vào cuộc trò chuyện.

### 2. Gửi thư mục kịch bản hoặc tệp ZIP có thể giải nén trên máy và nhập yêu cầu sau

```text
Dùng MangaFlow Skill ở chế độ Workflow để dựng loạt phim ngắn từ các kịch bản này.
Giữ nhất quán nhân vật, phục trang và phong cách hình ảnh. So sánh giá hiện tại để chọn mô hình phù hợp với câu chuyện và ngân sách.
Thiết kế nhân vật, bối cảnh, phân cảnh, tạo video, lồng tiếng, thêm nhạc, hiệu ứng âm thanh và dựng tự động.
Cho tôi xem phạm vi, tổng điểm dự kiến và các mục chưa có báo giá. Chờ tôi duyệt trước mọi thao tác tính phí.
Xuất MP4 cho từng tập và dự án Jianying (剪映) nếu có hỗ trợ.
```

> Một yêu cầu có thể gồm nhiều công đoạn tính phí riêng. Dịch vụ đám mây có thu phí. Ngay cả khi cần xác nhận 0 điểm lúc bắt đầu, hãy kiểm tra phần tính phí khi hệ thống phân việc.

<a name="architecture"></a>

## Quản lý cả loạt phim ngoài cửa sổ trò chuyện

Tự kết nối nhiều API đòi hỏi thời gian so sánh nhà cung cấp, chỉnh câu lệnh và khôi phục cảnh lỗi. MangaFlow lưu các lựa chọn mô hình, tư liệu dùng chung và biên nhận theo dự án. Bạn có thể so sánh chi phí cho mỗi cảnh được chọn, kể cả những lần làm lại.

![So sánh lịch sử trò chuyện với tác vụ lưu trên đám mây](assets/architecture.svg)

Nếu xử lý mọi cảnh trong cùng một cuộc trò chuyện, kịch bản và ghi chú sẽ tích lũy theo từng tập. Với **Workflow as a Tool**, trợ lý chuyển phạm vi đã duyệt cho MangaFlow. Các tác nhân nội bộ và bộ lập lịch thực hiện từng công đoạn. Trợ lý giữ mã tác vụ, kiểm tra lỗi và truy xuất kết quả đã lưu.

Mô hình nhỏ có khả năng gọi công cụ cũng dùng được quy trình này. Các mốc 100, 500 và 1.000 tập là mục tiêu thiết kế, chưa có kết quả thử tải công khai ở các quy mô đó.

<a name="studio"></a>

## Công cụ

### Workflow · Từ kịch bản đến video

Tách nhân vật, bối cảnh và đạo cụ. Duyệt hình tham chiếu và ghép giọng nhân vật. Kiểm tra bố cục rồi tạo video cho các phân cảnh của nhiều tập đã đăng ký nếu hệ thống hỗ trợ. Dựng tự động là bước riêng.

![Phân cảnh và tư liệu tham chiếu](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/storyboards.webp)

[Workflow ↗](docs/workflow-batch.md) · [Tất cả ảnh màn hình](docs/gallery.md)

### Canvas · Thử cách dàn cảnh

Tạo ảnh để so sánh ánh sáng và trang phục. Nối ảnh đã chọn với nút video, thử góc máy và cách di chuyển của diễn viên. Theo dõi các nút bên cạnh bảng trợ lý phía phải, kiểm tra kết quả đã lưu rồi chỉnh tiếp.

![Các nút ảnh và bảng trợ lý bên phải](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/canvas.png)

[Canvas ↗](skills/mangaflow-cli/commands/canvas-pipeline.md) · [Tất cả ảnh màn hình](docs/gallery.md)

### Dựng phim · Từ bản nháp đến bàn giao

Ghép các cảnh đã chọn, thêm phụ đề, nhạc và hiệu ứng khi có hỗ trợ. Đổi giọng hoặc đọc lại đúng từ bị sai, thay một cảnh rồi dùng AI rà soát. Tải MP4 hoặc dự án Jianying nếu có. Xóa phụ đề đã in vào hình bằng công cụ riêng trên Canvas.

![Xem trước phim với dòng thời gian nhiều lớp](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/timeline.png)

[Editing ↗](skills/mangaflow-cli/commands/film-center.md) · [Tất cả ảnh màn hình](docs/gallery.md)

### Chọn mô hình và chỉ đạo cảnh quay

Nếu có MiniMax H3, hãy thử một đoạn đối thoại và một cảnh hành động với cùng ảnh tham chiếu. So sánh độ nhất quán của nhân vật, nhịp diễn, chuyển động máy và chi phí. Chỉ làm lại cảnh chưa đạt. Xem danh sách mô hình và báo giá hiện tại của dự án.

<a name="agents"></a>

## Kết nối trợ lý

Trợ lý cần chạy được lệnh cục bộ, đọc tệp dự án và kết nối mạng. Codex và Claude Code dùng thư mục khác nhau. WorkBuddy có trình kết nối riêng. Xem bảng tương thích để biết phạm vi đã kiểm tra.

[Bảng tương thích](docs/agents.md) · [Cài đặt chính thức](https://mangaflow.cn/cli/install) · [Tra cứu lệnh](skills/mangaflow-cli/SKILL.md)

<a name="examples"></a>

## Một đêm mưa ở sân ga

> Nhân vật · Tạo hai phương án chân dung cô giao thư mặc áo mưa vàng dưới đèn sân ga. Báo giá trước.

> Video · Dùng chân dung đã chọn. Tiến máy chậm khi cô mở phong bì ướt rồi dừng lúc cô ngẩng lên. Báo giá một cảnh trước.

> Dựng · Ghép ba cảnh đã chọn, để tiếng còi tàu kéo sang cảnh sau và thêm phụ đề. Cho tôi xem báo giá.

> Sửa thoại · Chỉ đọc lại địa danh trong câu cuối tập 2. Giữ nguyên hình và cho tôi nghe thử trước khi áp dụng.

<a name="faq"></a>

## Hỏi đáp

**Có thể làm một tập không?**

Tập mới riêng lẻ mặc định dùng Canvas. Chế độ bạn chỉ định hoặc dự án đang làm sẽ được ưu tiên.

**Nếu mất kết nối thì sao?**

Tra mã tác vụ cũ, kết quả và chi phí trước khi thử lại. Hết thời gian chờ không đồng nghĩa với việc tác vụ đã bị hủy.

**Phần nào được công khai?**

Kho này cung cấp Skill và ví dụ. CLI được phân phối riêng. Tạo nội dung trên đám mây cần tài khoản và có thể tốn điểm. Kho chưa kèm giấy phép nguồn mở riêng.

<a name="community"></a>

## Đóng góp

Khi báo lỗi, hãy ghi tên trợ lý, hệ điều hành, phiên bản CLI, kết quả mong đợi và nhật ký đã ẩn thông tin riêng. Hoan nghênh bản sửa tài liệu có ví dụ tái hiện. Đừng đăng mã truy cập, kịch bản riêng hay liên kết duyệt phim.

[Báo lỗi](https://github.com/mangaflow-duanju/mangaflow-cli-skills/issues) · [Ghi chú phát hành](docs/release.md) · [MangaFlow](https://mangaflow.cn)
