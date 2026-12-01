# pet-adoption-center
# PAWS & HOME – Pet Adoption & Care Center

## 1. Giới thiệu, Mục tiêu & Phạm vi dự án
- **Đề tài:** 15. Pet Adoption & Care Center (INS2112 – Web Design & Management, 2026)
- **Mục tiêu:** Xây dựng website hỗ trợ tìm kiếm thú cưng, làm trắc nghiệm mức độ tương thích, nộp đơn đăng ký nhận nuôi trực tuyến, đặt lịch chăm sóc thú y/grooming, quyên góp và đăng ký tình nguyện viên.
- **Phạm vi & Công nghệ:** Website Front-End gồm 12 Major Pages, sử dụng thuần HTML5, CSS3 và Vanilla JavaScript (ES6+), chạy trực tiếp qua `index.html` hoặc Live Server (không dùng backend hay JS framework). Dữ liệu render từ mảng JS (`js/data/*.js`) và lưu trạng thái yêu thích qua `localStorage`.
- **Chức năng trọng tâm (Front-End Focus):**
  1. **Bộ lọc thú cưng đa điều kiện:** Lọc kết hợp theo loài, độ tuổi, kích thước, giới tính, hợp trẻ em + lưu danh sách yêu thích.
  2. **Trắc nghiệm độ tương thích (Compatibility Quiz):** Chấm điểm câu trả lời bằng JS để gợi ý thú cưng phù hợp nhất.
  3. **Đơn nhận nuôi nhiều bước (Multi-step Form):** Validate inline và hiển thị trường điều kiện theo loại nhà ở (Chung cư / Nhà riêng).

## 2. Phân công thành viên & 12 Major Pages

| Thành viên | MSSV | GitHub Username | Major Pages phụ trách | Bộ 3 file (HTML / CSS / JS) |
| :--- | :--- | :--- | :--- | :--- |
| **1. Đặng Ngọc Huyền** *(Leader)* | `24070591` | `@dngochuyen24` | 1. Home<br>2. Adoptable Pets<br>3. Pet Profile | `index.html`, `css/home.css`, `js/home.js`<br>`pages/pets.html`, `css/pets.css`, `js/pets.js`<br>`pages/pet-detail.html`, `css/pet-detail.css`, `js/pet-detail.js` |
| **2. Vũ Ngọc Huyền** | `23071038` | `@vungochuyen19062004-del` | 4. Compatibility Quiz<br>5. Adoption Application<br>6. Success Stories | `pages/quiz.html`, `css/quiz.css`, `js/quiz.js`<br>`pages/adopt.html`, `css/adopt.css`, `js/adopt.js`<br>`pages/stories.html`, `css/stories.css`, `js/stories.js` |
| **3. Nguyễn Khánh Lê** | `24070665` | `@khanhle2810` | 7. Vet & Grooming<br>8. Pet Care Guides<br>9. Lost & Found Board | `pages/services.html`, `css/services.css`, `js/services.js`<br>`pages/care-guides.html`, `css/care-guides.css`, `js/care-guides.js`<br>`pages/lost-found.html`, `css/lost-found.css`, `js/lost-found.js` |
| **4. Chu Thị Thanh Thúy** | `24070646` | `@thanhthuychu173-eng` | 10. Donate<br>11. Volunteer<br>12. Events | `pages/donate.html`, `css/donate.css`, `js/donate.js`<br>`pages/volunteer.html`, `css/volunteer.css`, `js/volunteer.js`<br>`pages/events.html`, `css/events.css`, `js/events.js` |

*(Lưu ý: Shared Header, Desktop/Mobile Menu và Footer do cả nhóm cùng xây dựng trong `base.css`, `layout.css`, `components.css` và `main.js`.)*
