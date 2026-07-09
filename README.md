# FPT Internet Landing Page

> Trang đích giới thiệu dịch vụ Internet chất lượng cao của **FPT Telecom**, tích hợp dữ liệu động và tối ưu hóa hiệu năng.

---

## 📌 Mục lục
- [Giới thiệu](#-giới-thiệu)
- [Công nghệ sử dụng (Tech Stack)](#-công-nghệ-sử-dụng-tech-stack)
- [Cấu trúc thư mục](#-cấu-trúc-thư-mục)
- [Hướng dẫn cài đặt & Chạy Local](#-hướng-dẫn-cài-đặt--chạy-local)
- [Tài liệu API (Mock REST API)](#-tài-liệu-api-mock-rest-api)
- [Các scripts khả dụng](#-các-scripts-khả-dụng)
- [Tài liệu liên quan](#-tài-liệu-liên-quan)

---

## 🚀 Giới thiệu

**FPT Internet Landing Page** là một trang đơn (Single-Page) giới thiệu các gói cước và dịch vụ của **CÔNG TY CỔ PHẦN VIỄN THÔNG FPT**. Trang web được thiết kế hiện đại, responsive, và tối ưu hóa tốc độ tải trang cực nhanh nhằm:
- Giới thiệu trực quan 6 gói cước Internet cá nhân & gia đình (Giga, Sky, Meta, Combo Giga, Combo Sky, Combo VVIP).
- Cung cấp form đăng ký tư vấn trực tuyến nhanh chóng.
- Trình diễn các công nghệ và thiết bị tiên tiến như **Wi-Fi 7** và **FPT Play Box**.
- Hỗ trợ tải dữ liệu động thông qua API để dễ dàng cập nhật thông tin từ Headless CMS.

---

## 🛠 Công nghệ sử dụng (Tech Stack)

### Frontend
- **HTML5**: Cấu trúc tài liệu chuẩn Semantic HTML.
- **CSS3 (Vanilla)**: Tùy chỉnh giao diện mượt mà (`style.css`), thiết kế chuyển động (micro-animations) và màu sắc chủ đạo FPT `#FF7E00` (Cam FPT).
- **Bootstrap 5.3.8**: Grid system và các thành phần giao diện responsive nhanh chóng.
- **Bootstrap Icons**: Bộ icon định dạng SVG sắc nét.
- **Vanilla JS (ES6+)**: Xử lý DOM, hiệu ứng slide và Fetch API để giao tiếp dữ liệu động.

### Backend (Local Server)
- **Node.js (>= 18)**: Runtime môi trường thực thi.
- **server.js**: Mock REST API server kiêm server phục vụ static files tĩnh, chạy thuần module `http` (không phụ thuộc Express) nhằm tối ưu hiệu năng.
- **Jimp**: Thư viện xử lý và tối ưu hóa hình ảnh ở phía máy chủ.
- **dotenv**: Quản lý các biến cấu hình môi trường bảo mật.

---

## 📂 Cấu trúc thư mục

```text
FPT-Internet-Landing-Page/
├── index.html                  # Giao diện chính của Landing Page (Single-Page)
├── server.js                   # Mock API server & static file server (Port 3001)
├── package.json                # Quản lý dependencies & scripts khởi chạy
├── .env                        # File biến môi trường (không commit)
├── .env.example                # File cấu hình mẫu môi trường
├── .gitignore                  # Chỉ định các tệp không lưu trữ trên Git
│
├── assets/
│   ├── css/
│   │   └── style.css           # Mã nguồn CSS tùy chỉnh giao diện
│   └── images/                 # Tài nguyên hình ảnh của dự án (PNG/WebP)
│
├── docs/                       # Tài liệu thiết kế, kiến trúc & tiêu chuẩn dự án
│   ├── project-overview-pdr.md # Tổng quan dự án
│   ├── codebase-summary.md     # Tóm tắt cấu trúc mã nguồn
│   ├── design-guidelines.md    # Hướng dẫn thiết kế UI/UX
│   ├── system-architecture.md  # Kiến trúc hệ thống
│   ├── code-standards.md       # Quy chuẩn viết code
│   ├── deployment-guide.md     # Hướng dẫn triển khai
│   └── development-roadmap.md  # Lộ trình phát triển
│
├── scripts/
│   └── optimize-images.js      # Script tự động tối ưu hóa dung lượng ảnh
└── node_modules/               # Các thư viện phụ thuộc cài đặt qua NPM
```

---

## 💻 Hướng dẫn cài đặt & Chạy Local

### Yêu cầu hệ thống
- **Node.js**: Phiên bản `18.x` hoặc mới hơn.
- **npm**: Phiên bản `9.x` hoặc mới hơn.

### Các bước khởi chạy

1. **Tải mã nguồn về máy:**
   ```bash
   git clone <repository-url>
   cd FPT-Internet-Landing-Page
   ```

2. **Cài đặt các gói phụ thuộc:**
   ```bash
   npm install
   ```

3. **Cấu hình môi trường:**
   Sao chép tệp cấu hình mẫu `.env.example` thành `.env`:
   ```bash
   cp .env.example .env
   ```
   *Mở file `.env` và thiết lập các giá trị phù hợp:*
   ```env
   VITE_CMS_URL=http://localhost:3000
   VITE_API_KEY=hcms_769befc7640e98bc1fbbee3390dd921dc00d6422c90be6590b01e31d974188f0
   ```

4. **Khởi chạy ứng dụng ở chế độ phát triển:**
   ```bash
   npm run dev
   ```

5. **Truy cập ứng dụng:**
   Mở trình duyệt và truy cập địa chỉ: [http://localhost:3001](http://localhost:3001).

---

## 🔌 Tài liệu API (Mock REST API)

Server chạy trên cổng `3001` cung cấp các API endpoint trả về dữ liệu mẫu (Mock Data) định dạng JSON cho giao diện Landing Page:

### Danh sách API Endpoints

| Phương thức | Endpoint | Mô tả | Định dạng dữ liệu trả về |
| :--- | :--- | :--- | :--- |
| **GET** | `/api/fpt/banners` | Lấy danh sách ảnh banner chạy slider | Danh sách các đối tượng banner |
| **GET** | `/api/fpt/packages` | Lấy thông tin chi tiết 6 gói cước Internet | Danh sách gói cước (Giga, Sky, Meta...) |
| **GET** | `/api/fpt/promotions` | Lấy danh sách các ưu đãi & khuyến mãi | Danh sách thông tin khuyến mãi |
| **GET** | `/api/fpt/menus` | Cấu hình thanh menu điều hướng | Danh sách các liên kết định tuyến |
| **GET** | `/api/fpt/footer/settings` | Lấy thông tin cấu hình chân trang (Footer) | Logo, địa chỉ, thông tin bản quyền |
| **GET** | `/api/fpt/footer/links` | Danh mục nhóm liên kết chân trang | Các nhóm liên kết hỗ trợ khách hàng |
| **GET** | `/api/fpt/faqs` | Danh sách câu hỏi thường gặp | Danh sách câu hỏi và câu trả lời mẫu |
| **POST** | `/api/fpt/registrations` | Gửi biểu mẫu đăng ký dịch vụ của khách hàng | Trạng thái đăng ký thành công/thất bại |

---

## 🛠 Các scripts khả dụng

Trong thư mục dự án, bạn có thể chạy các lệnh sau:

- **`npm run dev`**: Khởi động server phát triển tại cổng `3001`, tự động tải tĩnh các file tĩnh và cung cấp API mock.
- **`npm run optimize-images`**: Chạy script tối ưu hóa dung lượng hình ảnh trong thư mục `assets/images/` để cải thiện chỉ số Core Web Vitals (LCP) và tăng tốc độ tải trang.

---

## 📖 Tài liệu liên quan

Để có cái nhìn chi tiết hơn về dự án, vui lòng đọc các tài liệu kỹ thuật trong thư mục [docs/](file:///d:/FPT-Internet-Landing-Page/docs):
- [Tổng quan PDR](file:///d:/FPT-Internet-Landing-Page/docs/project-overview-pdr.md)
- [Tóm tắt Codebase](file:///d:/FPT-Internet-Landing-Page/docs/codebase-summary.md)
- [Quy chuẩn thiết kế](file:///d:/FPT-Internet-Landing-Page/docs/design-guidelines.md)
- [Kiến trúc hệ thống](file:///d:/FPT-Internet-Landing-Page/docs/system-architecture.md)
- [Hướng dẫn triển khai](file:///d:/FPT-Internet-Landing-Page/docs/deployment-guide.md)
