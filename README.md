readme_content = """# UdchabeA - Sports News & Interactive Web Application

An elegant, highly interactive, and responsive sports news platform dedicated to basketball updates, featuring real-time data simulation, full client-side authentication with advanced security protocols, and dynamic view routing. 

Built beautifully using **Tailwind CSS**, vanilla modern **JavaScript**, and enriched with a playful **Capybara Mascot Easter Egg** 🦫🍊.

---

## 🚀 Key Features

### 🏀 1. Sports Desk & News Feed System
* **Real News Data Integration:** Features curated historical mock-ups of real NBA events from June 2026, including the New York Knicks' historic 2026 NBA Championship victory and the 2026 NBA Draft summaries.
* **Dynamic Article Modal View:** Full content rendering dynamically when clicking on articles, incorporating clean semantic markup tags.
* **Interactive Social Engagement:** Fully functional Like/Unlike toggles synced perfectly across views (Home Hero card vs. News Feed list grid) alongside an functional comment engine supporting anonymous and user-tied commenting.
* **Category Filtering System:** Fluid sorting chips allowing users to seamlessly filter articles between `All (ทั้งหมด)`, `NBA Finals`, and `NBA Draft`.

### 🦫 2. Playful Capybara Interactive Mascot & Audio Synthesis
* Click the dynamic **Capybara 🦫🕶️** in the navbar header to trigger unique conversational dialogues alongside an automated sound synthesis effect generated cleanly through the native **Web Audio API** (simulating a crisp pop chirping noise without heavy audio files).

### 🎨 3. Design & Usability Optimization
* **Responsive Layout Grid:** Mobile-first fluid structures adjusting dynamically across device breakpoints from narrow handheld wrappers to extensive desktop 12-column grids.
* **Visual Polish:** Implements customizable custom-scrollbars, subtle overlay hover states, glassmorphism components via backdrop-blurs (`backdrop-blur-md`), and intuitive slide-up toast alert notices.

---

## 🛠️ Technology Stack
* **Markup:** HTML5 (Semantic Structure)
* **Styling Framework:** Tailwind CSS (via CDN) + Custom Embedded Page Rules
* **Icons & Typography:** Font Awesome v6.4.0, Google Fonts (`Prompt` & `Sarabun`)
* **Logic/Core:** Modern ECMAScript (Vanilla ES6+ JavaScript)
* **Security & System APIs:** Web Crypto API, Web Audio API, LocalStorage (Web Storage API)

---

## 🛠️ ระบบหลังบ้าน (Admin Back-Office)

ระบบจัดการเนื้อหาฝั่ง client สำหรับผู้ดูแล เข้าถึงได้ผ่านการล็อกอินด้วย **บัญชีแอดมิน** (ต่อยอดจากระบบล็อกอินเดิม ใช้ PBKDF2 + session/lockout ร่วมกัน)

* **การเข้าใช้งาน:** ล็อกอินด้วยบัญชีแอดมินสำเร็จรูป → ปุ่ม **"หลังบ้าน"** จะปรากฏบนแถบเมนู (เห็นเฉพาะผู้ที่มีสิทธิ์ `role: 'admin'`) หรือเปิดผ่าน `#admin` โดยตรง — ผู้ที่ไม่ใช่แอดมินจะถูกเด้งกลับหน้าหลักอัตโนมัติ
* **บัญชีแอดมินเริ่มต้น:** `admin@udchabea.com` / `Admin@1234` — *ควรเปลี่ยนรหัสผ่านก่อนใช้งานจริง (แก้ที่ `DEMO_ADMIN` ในไฟล์)*
* **จัดการข่าว (CRUD):** เพิ่ม / แก้ไข / ลบบทความ (หัวข้อ, หมวดหมู่, วันที่, คำโปรย, เนื้อหาแบบหลายย่อหน้า, รูปภาพ, ยอดไลก์) — ข่าวถูกย้ายจาก hardcode มาเก็บใน `localStorage` (`udchaba_articles`) จึงแก้ไขและคงอยู่ข้ามการรีโหลดได้
* **จัดการสมาชิก:** ดูรายชื่อผู้ใช้ (ไม่แสดงรหัสผ่าน/แฮช), ปลดล็อกบัญชีที่ถูกล็อกจากการพยายามเข้าสู่ระบบผิดซ้ำ ๆ และลบสมาชิก — โดยกันไม่ให้ลบบัญชีแอดมินหรือบัญชีที่กำลังใช้งานอยู่

> ⚠️ **หมายเหตุด้านความปลอดภัย:** เป็นระบบฝั่ง client ล้วน ข้อมูลทั้งหมดอยู่ใน `localStorage` ของเบราว์เซอร์แต่ละเครื่อง (ไม่ใช่ CMS ที่แชร์ข้อมูลข้ามผู้ใช้) และสิทธิ์ `role` สามารถถูกแก้ผ่าน DevTools ได้ หากต้องการความปลอดภัยจริงจำเป็นต้องมี backend/เซิร์ฟเวอร์

---
