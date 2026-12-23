<h1 align="center">สวัสดีครับ 👋 I'm Wirunwatcha "JR" Intakaew</h1>

<p align="center">
  <b>นักศึกษาวิทยาการคอมพิวเตอร์ มสธ. · สร้างเว็บแอปที่คนใช้งานจริง · ทำสื่อการเรียนและคลิปติว</b><br/>
  <sub>Computer Science student at STOU · I build small web apps that real people use, and turn hard topics into free tutoring videos 🗺️📚📊</sub>
</p>

<p align="center">
  <a href="https://intakaew.github.io/meter-map/"><img src="https://img.shields.io/badge/Demo-Meter_Map-2ea44f?style=flat-square" alt="Meter Map"></a>
  <a href="https://intakaew.github.io/flat-bill-demo/"><img src="https://img.shields.io/badge/Demo-Flat_Bills-1f6feb?style=flat-square" alt="Flat Bills demo"></a>
  <a href="https://sarabun-m1pan3.netlify.app/"><img src="https://img.shields.io/badge/Try-Letter_Drafter-8957e5?style=flat-square" alt="Letter Drafter"></a>
  <a href="https://kpquest-7mb.pages.dev"><img src="https://img.shields.io/badge/Play-Exam_Quest-f59e0b?style=flat-square" alt="Exam Quest"></a>
  <a href="https://www.youtube.com/@Intakaew159"><img src="https://img.shields.io/badge/YouTube-Tutoring_videos-ff0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube"></a>
</p>

---

### ⭐ ผลงานเด่น · Featured work

#### 🗺️ [แผนที่มิเตอร์ไฟฟ้า–น้ำประปา · Utility Meter Map](https://github.com/intakaew/meter-map) &nbsp;·&nbsp; [ลองใช้ (ข้อมูลสมมติ) ↗](https://intakaew.github.io/meter-map/)

เว็บติดตามการใช้ไฟฟ้าและน้ำประปาของหน่วยงานบนแผนที่ 3 มิติ มีหน่วยงานใช้งานจริง และเปิดโค้ดให้นำไปติดตั้งเองได้ฟรี
<br/><sub>Tracks an organisation's monthly electricity and water use on a 3D map. In real use, with the source open to everyone. ภาพและตัวอย่างเป็นวิทยาเขตสมมติ ไม่ใช่สถานที่จริง</sub>

<p align="center"><a href="https://intakaew.github.io/meter-map/"><img src="./meter-map-3d.jpg" width="100%" alt="วิทยาเขตสมมติ 3 มิติในเว็บแผนที่มิเตอร์: อาคาร ถนน ต้นไม้ และแนวท่อประปาสีน้ำเงิน"></a></p>

- แผนที่ 3 มิติวาดด้วย **WebGL2** บน **MapLibre GL** แตะหมุดมิเตอร์เพื่อดูกราฟรายเดือนและเทียบรายปี ใช้บนมือถือได้
- เตือนเมื่อใช้มากผิดปกติ บันทึกจุดน้ำรั่ว รวมรายงานประจำเดือนของแต่ละฝ่าย และสร้าง QR ไปติดที่มิเตอร์
- แบ่งสิทธิ์ผู้ชม ผู้กรอก และผู้ดูแล ตรวจสิทธิ์ฝั่งเซิร์ฟเวอร์ด้วย **Google Apps Script** เก็บข้อมูลใน Google Sheet มีทดสอบอัตโนมัติ 57 ข้อบน Google จำลอง

#### 📝 ร่างหนังสือราชการ · Thai Official Letter Drafter &nbsp;·&nbsp; [ลองใช้ ↗](https://sarabun-m1pan3.netlify.app/)

ร่างหนังสือราชการให้ถูกรูปแบบตามระเบียบงานสารบรรณ แล้วดาวน์โหลดเป็นไฟล์ Word ได้ทันที กำลังพัฒนาเป็นบริการรายเดือน
<br/><sub>Drafts Thai official letters in the regulation format and exports a print-ready .docx — becoming a subscription service.</sub>

<table>
<tr>
<td width="62%"><img src="./sarabun-light.jpg" width="100%" alt="หน้าจอร่างบันทึกข้อความ: ฟอร์มด้านซ้าย ตัวอย่างหนังสือจริงด้านขวา (ข้อมูลสมมติ)"></td>
<td width="38%"><img src="./sarabun-ai.jpg" width="100%" alt="กล่องให้ AI ช่วยร่างเนื้อความจากประเด็นย่อ"><br/><br/><img src="./sarabun-dark.jpg" width="100%" alt="โหมดมืด"></td>
</tr>
</table>

- รองรับหนังสือครบ 7 ชนิด มีครุฑ ระยะขอบ และฟอนต์ตามระเบียบ เลือกคำขึ้นต้นและคำลงท้ายตามผู้รับให้อัตโนมัติ
- **AI ช่วยร่างเนื้อความ** ผ่านฟังก์ชันฝั่งเซิร์ฟเวอร์ที่ซ่อนคีย์ จำกัดจำนวนครั้งที่ใช้ และต้องใช้รหัสเข้าใช้
- หนังสือที่มีชั้นความลับจะไม่ถูกบันทึกและไม่ส่งให้ AI โดยล็อกไว้ทั้งฝั่งหน้าเว็บและฝั่งเซิร์ฟเวอร์ · สร้าง .docx ในเบราว์เซอร์และทดสอบเปิดด้วย Word แล้ว

<sub>🔒 ไม่เปิดเผยโค้ด เพราะกำลังทำเป็นผลิตภัณฑ์ · ภาพทั้งหมดใช้ข้อมูลสมมติ</sub>

#### 🏢 ระบบค่าไฟและค่าบำรุงแฟลต · Flat Utility Bills &nbsp;·&nbsp; [ลองใช้ฉบับตัวอย่าง ↗](https://intakaew.github.io/flat-bill-demo/) &nbsp;·&nbsp; [โค้ด](https://github.com/intakaew/flat-bill-demo)

ใช้แทนสมุดและ Excel สำหรับเก็บค่าไฟและค่าบำรุงแฟลตที่พัก ฉบับจริงมีผู้พักใช้งานอยู่ ส่วนฉบับตัวอย่างใช้ข้อมูลสมมติ ลองกดได้ทุกปุ่ม
<br/><sub>Replaces a paper/Excel ledger for staff-flat utility fees. Live version in use; the demo runs on made-up data.</sub>

<table>
<tr>
<td width="50%"><img src="./flat-light.jpg" width="100%" alt="ใบแจ้งยอดค่าไฟรายเดือน โหมดสว่าง แถวเขียวจ่ายแล้ว แดงค้างจ่าย"></td>
<td width="50%"><img src="./flat-dark.jpg" width="100%" alt="ใบแจ้งยอดค่าไฟรายเดือน โหมดมืด"></td>
</tr>
</table>

- กรอกเลขมิเตอร์แล้วระบบคิดค่าไฟตามอัตราขั้นบันไดให้ แนบสลิปได้ แบ่งจ่ายครึ่งได้ และบันทึกใบแจ้งยอดเป็นรูปเพื่อส่งทางไลน์
- ฉบับจริงใช้ **Supabase** (PostgreSQL, Auth, Storage) กับ Netlify ส่วนฉบับตัวอย่างใช้ฐานข้อมูลจำลองในเบราว์เซอร์

#### 🎮 ภาค ก Quest · Exam Quest &nbsp;·&nbsp; [เล่นฟรี ↗](https://kpquest-7mb.pages.dev)

เกมฝึกโจทย์สอบ ก.พ. ภาค ก 21 ด่าน กว่า 1,600 ข้อ มีเฉลยทีละขั้น ทบทวนข้อที่ผิด และสอบจำลองจับเวลา เล่นบนมือถือและออฟไลน์ได้
<br/><sub>A free, offline-ready practice game for Thailand's civil service exam. โจทย์แต่งขึ้นใหม่เพื่อฝึก ไม่ใช่ข้อสอบจริง</sub>

<p align="center"><a href="https://kpquest-7mb.pages.dev"><img src="./kpquest.png" width="80%" alt="ภาพปกเกม ภาค ก Quest: เกมฝึกโจทย์ ก.พ. ภาค ก 21 ด่าน 1,600+ ข้อ เล่นฟรีบนมือถือ"></a></p>

#### 🎬 คลิปติว · Tutoring videos &nbsp;·&nbsp; [ช่อง Intakaew ติวสอบ ↗](https://www.youtube.com/@Intakaew159)

สรุปเนื้อหาพร้อมแบบฝึกและเฉลยพร้อมเหตุผล สำหรับคนทำงานที่มีเวลาอ่านน้อย เสียงพากย์และสไลด์สร้างด้วยสคริปต์ Python ที่เขียนเอง
<br/><sub>Free exam-prep videos, produced with my own Python slide and narration pipeline.</sub>

**ติวสอบ**

<table>
<tr>
<td align="center" width="25%"><a href="https://www.youtube.com/playlist?list=PLQShSNrE0Qc0"><img src="https://i.ytimg.com/vi/Ynpm_be6FXQ/hqdefault.jpg" width="100%" alt="ก.พ. ภาค ก เริ่มที่นี่ แล้วต่อรายวิชา"></a><br/><b>ก.พ. ภาค ก</b><br/><sub>เริ่มที่นี่ แล้วต่อรายวิชา</sub></td>
<td align="center" width="25%"><a href="https://www.youtube.com/playlist?list=PLCxSQ0DVLKtk"><img src="https://i.ytimg.com/vi/zPNfg2e-UZ8/hqdefault.jpg" width="100%" alt="สัสดี ติวสอบตามตัวบทกฎหมาย"></a><br/><b>สัสดี</b><br/><sub>ติวสอบตามตัวบทกฎหมาย</sub></td>
<td align="center" width="25%"><a href="https://www.youtube.com/playlist?list=PLT51aIf-YL-s"><img src="https://i.ytimg.com/vi/C9yosK4dn4o/hqdefault.jpg" width="100%" alt="นายสิบตำรวจ คลิปเต็มรายพาร์ต"></a><br/><b>นายสิบตำรวจ</b><br/><sub>คลิปเต็มรายพาร์ต</sub></td>
<td align="center" width="25%"><a href="https://www.youtube.com/playlist?list=PLV-0hTKwQTT4"><img src="https://i.ytimg.com/vi/8vFCTNgq1os/hqdefault.jpg" width="100%" alt="อังกฤษจากศูนย์ 4 ตอน เรียนตามลำดับ"></a><br/><b>อังกฤษจากศูนย์</b><br/><sub>4 ตอน เรียนตามลำดับ</sub></td>
</tr>
</table>

**วิชา มสธ.** (วิชาละ 15 ตอน ครบทุกหน่วย)

<table>
<tr>
<td align="center" width="20%"><a href="https://www.youtube.com/playlist?list=PLZRH1BAzc41c"><img src="https://i.ytimg.com/vi/jo5_oE_KeBg/hqdefault.jpg" width="100%" alt="96414 การโปรแกรมคอมพิวเตอร์"></a><br/><b>96414</b><br/><sub>การโปรแกรมคอมพิวเตอร์</sub></td>
<td align="center" width="20%"><a href="https://www.youtube.com/playlist?list=PLYOUs3n7NpDg"><img src="https://i.ytimg.com/vi/-PB-5t1yBcI/hqdefault.jpg" width="100%" alt="96415 ระบบธุรกิจอัจฉริยะ"></a><br/><b>96415</b><br/><sub>ระบบธุรกิจอัจฉริยะ</sub></td>
<td align="center" width="20%"><a href="https://www.youtube.com/playlist?list=PLLaFe0H3jEsA"><img src="https://i.ytimg.com/vi/d7hfY4d1DeE/hqdefault.jpg" width="100%" alt="96412 การบริหารโครงการด้าน IT"></a><br/><b>96412</b><br/><sub>การบริหารโครงการด้าน IT</sub></td>
<td align="center" width="20%"><a href="https://www.youtube.com/playlist?list=PLBC8iGysAT8E"><img src="https://i.ytimg.com/vi/sF2zBynNk1I/hqdefault.jpg" width="100%" alt="99202 การวิเคราะห์ข้อมูล"></a><br/><b>99202</b><br/><sub>การวิเคราะห์ข้อมูล</sub></td>
<td align="center" width="20%"><a href="https://www.youtube.com/playlist?list=PLOpWmKg_VcPE"><img src="https://i.ytimg.com/vi/2aJKZTK2EvA/hqdefault.jpg" width="100%" alt="99322 องค์กรดิจิทัลฯ"></a><br/><b>99322</b><br/><sub>องค์กรดิจิทัลฯ</sub></td>
</tr>
</table>

<p align="center"><sub>กดภาพเพื่อเปิดเพลย์ลิสต์</sub></p>

---

### 🎓 การเรียน · Education

**วท.บ. วิทยาการคอมพิวเตอร์ (วิชาเอก ICT) · มหาวิทยาลัยสุโขทัยธรรมาธิราช (มสธ.)**
<br/><sub>B.Sc. Computer Science (ICT major), Sukhothai Thammathirat Open University</sub>

- **กำลังเรียน (ภาค 1/2569):** 96414 การโปรแกรมคอมพิวเตอร์ (Java) · 96415 ระบบธุรกิจอัจฉริยะ · 99202 การวิเคราะห์ข้อมูล
- **ตัวอย่างวิชาที่ผ่านแล้ว:** 96304 การสื่อสารข้อมูลและเครือข่าย · 96404 IT Audit และการควบคุมภายใน · 99322 องค์กรดิจิทัลและการบริหารจัดการ

---

### 🧠 ทักษะ · Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=js,html,css,java,python,postgres,mysql,supabase,git,github,linux,vscode&theme=dark" alt="skill icons" />
</p>

| ด้าน | ใช้ในงานจริง | จากการเรียน |
|---|---|---|
| 💻 Web | JavaScript · HTML/CSS · MapLibre GL · WebGL2 · Google Apps Script · Supabase · Cloudflare / Netlify / GitHub Pages | Java (OOP) |
| 🗄️ Data | PostgreSQL (Supabase) · Google Sheets as a backend · Python scripting | SQL · ER modeling · Normalization · สถิติวิเคราะห์ข้อมูล |
| 🛡️ Security | สิทธิ์ตามบทบาท · ตรวจสิทธิ์ฝั่งเซิร์ฟเวอร์ · แฮชรหัสผ่านใส่เกลือ · จำกัดจำนวนคำขอ | CIA triad · cryptography · network fundamentals |
| 🧰 Tools | ทดสอบอัตโนมัติด้วยบริการจำลอง · Git · Python + ffmpeg ทำวิดีโอ | IT Audit |

<p align="center"><sub>📄 <a href="./SKILLS.md">ดูทักษะแบบละเอียด · Full skills breakdown →</a></sub></p>

---

### 📬 ติดต่อ · Contact

- **จ้างงาน:** [Fastwork ↗](https://fastwork.co/user/intakaew99) รับทำเว็บแอปบันทึกข้อมูล เชื่อม Google Sheets กับ LINE แปลง PDF เป็น Word และสอนใช้ Claude
- **ติวสอบ:** [เพจ Intakaew ติวสอบ ↗](https://www.facebook.com/profile.php?id=61597120201889) บน Facebook และ[ช่อง YouTube ↗](https://www.youtube.com/@Intakaew159)

<sub>Hire me on Fastwork for small web apps, Google Sheets + LINE integrations, document conversion, or Claude coaching. Exam-prep updates are on Facebook and YouTube.</sub>

---

<p align="center">
  <sub>⚡ "Build what people actually use — then test it properly." · สร้างของที่คนใช้จริง แล้วทดสอบให้ถูกวิธี</sub>
</p>
