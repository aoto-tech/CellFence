# Bắt đầu với CellFence

Bản dịch tiếng Việt do cộng đồng đóng góp, dựa trên [README tiếng Anh](../../../README.md).

CellFence kiểm tra xem mã nguồn trong kho có tuân thủ các quy tắc kiến trúc của dự án hay không. Mỗi phần của dự án (gọi là một *cell*) có thể khai báo những tệp mình quản lý và điểm truy cập công khai cho các phần khác.

Ví dụ, nếu `reporting` nhập trực tiếp mã nội bộ của `parser` thay vì dùng điểm truy cập công khai đã khai báo, CellFence sẽ báo lỗi `CELLFENCE_PRIVATE_IMPORT`. Mã vẫn có thể biên dịch và vượt qua các bài kiểm thử thông thường.

## Thử trong một phút

Bạn cần Node.js từ phiên bản 20 trở lên. Trong một thư mục trống, chạy các lệnh sau bằng Bash:

```bash
npm install --save-dev cellfence
npx cellfence init                              # writes cellfence.manifest.json
mkdir -p src/example
echo 'export const example = 1;' > src/example/public.ts
npx cellfence check
```

Kết quả mong đợi:

```text
CellFence check passed.
```

Lệnh `init` tạo tệp cấu hình `cellfence.manifest.json` với một cell tên là `example`, quản lý các tệp trong `src/example/**`. Bạn có thể đổi tên cell, thêm các cell của dự án rồi chạy lại `check`.

## Thử trong kho đã có mã nguồn

Tại thư mục gốc của kho, cài CellFence và tạo bản nháp cấu hình:

```bash
npm install --save-dev cellfence
npx cellfence init --no-scaffold
```

Nếu không suy ra được cấu trúc từ mã nguồn hiện có, `init --no-scaffold` sẽ dừng thay vì tạo tệp mẫu. Khi lệnh tạo được `cellfence.manifest.json`, hãy kiểm tra các đường dẫn, điểm truy cập công khai và quan hệ phụ thuộc giữa các cell trước khi đưa tệp vào Git. Bản nháp có thể còn thiếu những ranh giới bạn muốn kiểm soát.

Chạy lần kiểm tra đầu tiên và đọc báo cáo Markdown:

```bash
npx cellfence check --format markdown
```

## Giới hạn và bước tiếp theo

CellFence đang ở giai đoạn trước bản phát hành ổn định (v0.x). Cấu trúc tệp cấu hình và các tùy chọn dòng lệnh có thể thay đổi giữa các phiên bản nhỏ. CellFence không cách ly chương trình khi chạy và không bảo đảm chương trình hoạt động đúng chức năng.

Xem [các giới hạn hiện tại](../../limitations.md) và [hướng dẫn tích hợp CI](../../ci.md) bằng tiếng Anh.
