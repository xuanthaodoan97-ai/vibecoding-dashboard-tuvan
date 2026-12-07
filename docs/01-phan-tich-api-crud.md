# Phân tích API CRUD của Dashboard tư vấn

Dashboard dùng Supabase Auth để đăng nhập nhân viên, Supabase JS v2 để gọi bảng `yeu_cau_tu_van`, và RLS/RPC để kiểm tra quyền ở database. Khóa `sb_publishable` là khóa công khai; quyền thật phải được giới hạn bằng chính sách database, không dựa vào việc ẩn nút trên giao diện.

## 1. Chuẩn bị Supabase

1. Tạo tài khoản nhân viên trong **Supabase Auth**. Trang không có chức năng tự đăng ký công khai.
2. Mở `docs/supabase-auth-shared-access.sql` và chạy toàn bộ nội dung trong **Supabase SQL Editor**. Script thu hồi quyền anon, cấp SELECT/INSERT/UPDATE cho nhân viên đã đăng nhập, và tạo RPC xóa một dòng/đặt lại dữ liệu.
3. Gán `app_metadata.role = "admin"` cho tài khoản được phép đặt lại dữ liệu. Chỉ quản trị viên mới có thể thay đổi `app_metadata`; không gán vai trò này từ giao diện người dùng.
4. Mở `dashboard.html` bằng một máy chủ web cục bộ hoặc host HTTPS. Thư viện Supabase JS v2 được tải từ CDN.

Script SQL giữ nguyên các cột của bảng. Nếu `id` chưa có sequence/identity tự tăng, script sẽ thêm identity để thao tác tạo bản ghi có thể nhận ID tự động.

## 2. Cấu trúc và phản hồi

Tệp dashboard gồm HTML, CSS và JavaScript. JavaScript khởi tạo `SupabaseAPI`, các hàm này truy cập trực tiếp bảng và RPC Supabase, rồi trả một object có dạng `{ status, data, message }`.

| Hàm | Cách giao tiếp | Kết quả thường gặp |
|---|---|---|
| `list(searchText)` | `from(...).select(...).order(...)`; dùng bộ lọc `ilike` cho tên/email khi có từ khóa | `200` và danh sách |
| `get(id)` | `select().eq("id", id).maybeSingle()` | `200` hoặc `404` |
| `create(values)` | Kiểm tra tên/email/nhu cầu/trạng thái, rồi `insert().select().single()` | `201` hoặc `400` |
| `update(id, changes)` | Kiểm tra các trường cho phép, rồi `update().eq("id", id).select().maybeSingle()` | `200`, `400` hoặc `404` |
| `remove(id)` | Gọi RPC `delete_yeu_cau(p_id)` để chỉ xóa một ID sau khi người dùng xác nhận | `200` hoặc `404` |
| `reset()` | Gọi RPC `reset_yeu_cau_tu_van()`; database xác minh vai trò admin, xóa dữ liệu và nạp lại 5 mẫu trong một transaction | `200` hoặc lỗi quyền/dữ liệu |

`400` biểu thị dữ liệu đầu vào không hợp lệ; `404` là không có dòng mang ID đó. Lỗi Supabase khác được trả kèm thông báo để giao diện hiển thị. Công tắc mô phỏng lỗi mạng cố ý phát sinh lỗi phía trình duyệt để kiểm thử trạng thái lỗi.

## 3. Luồng tạo bản ghi

1. Người dùng đăng nhập bằng `signInWithPassword`.
2. Khi gửi form, giao diện tạo `payload` từ tên, email, nhu cầu và trạng thái.
3. `SupabaseAPI.create(payload)` kiểm tra dữ liệu, gửi lệnh INSERT và yêu cầu Supabase trả lại dòng vừa tạo.
4. Supabase ghi vào PostgreSQL; nếu thành công, hàm trả `201`.
5. Giao diện đóng form, báo thành công, rồi gọi lại `list()` để dựng danh sách mới.

Tạo mới không gửi `id` vì cột này được cấu hình tự tăng; thời gian `tao_luc` được gửi bằng thời điểm hiện tại.

## 4. Quyền truy cập và lưu ý an toàn

- `anon` bị thu hồi quyền trên bảng. Người chưa đăng nhập không thể đọc hoặc sửa yêu cầu.
- Nhân viên đã đăng nhập có thể xem, thêm và cập nhật các bản ghi theo chính sách RLS. Đây là dashboard dùng chung: mọi nhân viên có quyền đều nhìn thấy cùng danh sách.
- Xóa từng dòng đi qua RPC có tham số ID; quyền DELETE trực tiếp trên bảng bị thu hồi.
- Đặt lại toàn bảng chỉ qua RPC kiểm tra `app_metadata.role = "admin"`. Ẩn nút trên giao diện chỉ giúp UX; RPC mới là lớp bảo vệ thật.
- Không đặt `service_role` key trong HTML/JavaScript. Chỉ dùng publishable key ở trình duyệt cùng RLS đã cấu hình.

## 5. Dữ liệu sau khi tải lại trang

Khác với MockAPI trong bộ nhớ, thay đổi gửi qua Supabase được ghi vào PostgreSQL nên vẫn còn sau khi tải lại trang. Nút đặt lại mẫu là ngoại lệ có chủ ý: nó thay toàn bộ dữ liệu bằng năm bản ghi giả lập và chỉ dành cho admin.

## 6. Nếu không đăng nhập được

Form hiện dùng `signInWithPassword`, nên email phải tồn tại trong **Authentication → Users** của đúng dự án Supabase và phải có mật khẩu Supabase Auth hợp lệ. Mật khẩu Gmail hoặc mật khẩu đăng nhập Supabase Dashboard không tự động dùng được ở đây. Form chưa triển khai Google OAuth; muốn đăng nhập bằng nút Google cần bật Google provider và dùng luồng OAuth riêng.
