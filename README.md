# Hoàng Đình Khải — Operations & Process Automation Portfolio

Class operations specialist (4+ years, online learning) who builds Python tools with AI assistance to replace repetitive manual work during shifts.

**Portfolio:** https://hoangdinhkhai.github.io/portfolio
**Live demo:** https://hoangdinhkhai-portfolio.onrender.com (the free server can take about a minute to wake up the first time)

---

## About the tools

| Tool | What it does | Result |
|---|---|---|
| Cancelled-class tracking and substitute-teacher assignment | Watches cancelled classes and teacher availability at the same time, accepts only genuine student cancellations by comparing revenue with teacher income, and sends the assignment right away. | From 10–15 minutes by hand to under 1 second, about 50 cancellations per peak evening. In daily use since 08/2025, shared with 5–6 colleagues. |
| Fixed multi-week teacher search | Scans several weeks of availability, checks real teaching history, removes teachers whose slot is locked by a parent-requested teacher for another student, keeps teachers with a flexible-learning student and warns you to check the profile, suggests up to 3 teachers to share a course, and slows its own requests to protect the system. | From about 15–45 minutes to about 5–10 minutes per student (estimate). |
| Ops Automation Studio | A simulated class-management system that shows how the two tools above behave. | Runs in the browser with sample data only. |

The first two tools run against an internal system, so they are not published. Ops Automation Studio recreates their behavior with 100% synthetic data so anyone can try it. This repository contains no data from my workplace.

---

## What is in this repository

* `index.html` — bilingual (Vietnamese / English) portfolio page. Its "Product demo" section has two short in-page simulations that mirror the two guided demos of the real app, and buttons that open or embed the real demo.
* `ops_automation_studio.py` — Ops Automation Studio: a mock class system plus the tools, in a single file that uses only the Python standard library.
* `requirements.txt` — used by the Render deployment. No third-party packages are needed.

## Run Ops Automation Studio locally

Requires Python 3 (tested with 3.12). No packages to install.

```bash
python ops_automation_studio.py
```

It opens `http://127.0.0.1:8080` on the 50/50 split screen: the company mock LMS on the left, the automation tool on the right, and a table of the real HTTP requests at the bottom (button "Xem các yêu cầu thật" / "Show real requests"). Useful options:

* `--port 9000` — use another port
* `--no-browser` — do not open the browser automatically
* `--cli` — run a quick simulation in the terminal

### Two guided demos (for people who see it for the first time)

The strip under the top bar has two buttons. Each demo runs slowly, outlines where the action happens in **orange** and where to compare on the other side in **green**, and has **Pause** and **Next step** buttons.

1. **Demo 1 — a class is cancelled → the tool assigns a substitute teacher.** A staff member records a cancellation on the left; the tool on the right sees it, checks it is a genuine student cancellation, and assigns a teacher in under 1 second. A second case, a cancellation made by staff but shown as a student cancellation, is blocked.
2. **Demo 2 — weekly calendar ↔ fixed-teacher search.** The tool scans for teachers free on Monday and Thursday at 19:00 (the scan is sped up for the demo), then the weekly calendar of each teacher found opens on the left and the matching cells are outlined.

Every tab of the tool and of the LMS also has its own box "What is this tab for?" with a button that runs a short demo of that tab.

You can start a demo from a link, which the portfolio uses:

* `/?tour=1&demo=1` or `/?tour=1&demo=2` — open the split screen and start Demo 1 or Demo 2
* add `&lang=en` or `&lang=vi` to choose the language
* `/studio` and `/company-dashboard` — the tool and the LMS on their own pages

### Two terms used in the calendar

* **Parent-requested teacher** (red cells): the parent asked for this teacher, so the student studies only with them. The slot is locked, so the teacher is not chosen for another student.
* **Flexible-learning student** (yellow cells): the student does not ask for one fixed teacher and studies with several teachers. The system checks the calendars of teachers who taught the student in the most recent lessons, then arranges a teacher who is not yet on the student profile. The tool keeps such a teacher but warns you to check the profile.

## Deploy on Render

1. Create a **Web Service** from this GitHub repository (branch `main`).
2. Runtime: **Python 3**. Build command: `pip install -r requirements.txt`. Start command: `python ops_automation_studio.py --no-browser`.
3. Instance type: Free. The server reads the `PORT` variable by itself.
4. The free server sleeps when idle, so the first visit can take about a minute. The portfolio wakes it up while the visitor is reading.

## Contact

* Email: khaihoangvt1998@gmail.com
* Location: Ho Chi Minh City, Vietnam

---

## Tiếng Việt

Chuyên viên vận hành lớp học trực tuyến với hơn 4 năm kinh nghiệm, tự xây các công cụ Python với sự hỗ trợ của AI để thay thế các thao tác thủ công lặp lại trong ca trực.

* **Công cụ theo dõi ca hủy và gán giáo viên dạy thay:** từ 10–15 phút làm tay xuống dưới 1 giây, khoảng 50 ca hủy mỗi tối cao điểm.
* **Công cụ tìm giáo viên cố định nhiều tuần:** từ khoảng 15–45 phút xuống khoảng 5–10 phút mỗi học viên (ước tính).
* **Ops Automation Studio:** môi trường giả lập với 100% dữ liệu mẫu để bạn tự thử công cụ ngay trên trình duyệt. Có hai demo tự chạy: (1) lớp bị hủy → công cụ gán giáo viên dạy thay; (2) lịch tuần giáo viên ↔ tìm giáo viên cố định. Hai demo chạy chậm, khung cam là nơi đang thao tác, khung xanh là nơi cần đối chiếu.
* **Hai thuật ngữ trong lịch:** *Phụ huynh chỉ định giáo viên* (ô đỏ): học viên chỉ học đúng giáo viên đó nên ô lịch bị khóa. *Học viên học linh hoạt* (ô vàng): học viên không đòi giáo viên cố định; hệ thống kiểm tra lịch các giáo viên đã dạy học viên gần đây rồi xếp giáo viên chưa gắn vào hồ sơ, công cụ giữ lại nhưng cảnh báo.

Hai công cụ đầu chạy trên hệ thống nội bộ nên không được công khai. Kho mã này không chứa dữ liệu của nơi tôi làm việc.
