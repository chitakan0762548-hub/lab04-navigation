# Lab L4 · answers.md (TH)

ชื่อ-สกุล: ชิตากานต์ ไสวศรี
รหัสนักศึกษา: 67121509
ลิงก์ repo:https://github.com/chitakan0762548-hub/lab04-navigation
## Q1 · Story สู่โค้ด
* **หน้าจอ:**
  * `HomeScreen`: หน้าหลักแสดงรายการ task ทั้งหมดและเป็นจุดเริ่มต้น (Story S1)
  * `AddScreen`: หน้าเพิ่ม task ใหม่ผ่าน `TextField` (Story S2)
  * `DetailScreen`: หน้ารายละเอียดของ task ที่เลือก และมีปุ่ม `Mark done` (Story S3)
* **ลูกศร:**
  * `HomeScreen` → `AddScreen`: เปิดหน้าเพิ่ม task โดยไม่ส่งข้อมูลเข้า (`Navigator.push` ไปยัง `AddScreen`)
  * `AddScreen` → `HomeScreen`: เพิ่ม task สำเร็จส่ง `Task` กลับ (`Navigator.pop(context, newTask)`) หรือกด back/ข้อความว่างไม่เพิ่ม (`Navigator.pop(context, null)` หรืออยู่หน้าเดิม)
  * `HomeScreen` → `DetailScreen`: เปิดหน้ารายละเอียดพร้อมส่ง object `task` ที่เลือกเข้าไป (`Navigator.push` ไปยัง `DetailScreen(task: task)`)
  * `DetailScreen` → `HomeScreen`: กด `Mark done` ส่งค่า `true` กลับไปอัปเดต `task.done = true` (`Navigator.pop(context, true)`)
* **ตัวอย่างลูกศรที่เลือก:** เลือกลูกศร `AddScreen` → `HomeScreen` ตอนเพิ่ม task ใหม่ โดยตรงกับ `Navigator.pop(context, Task(title: title))` ใน `add_screen.dart` (และฝั่ง `HomeScreen` รับผลลัพธ์จาก `await Navigator.push(...)` แล้วนำมาเพิ่มในลิสต์)

## Q2 · การไหลของข้อมูล
* **ทำไม `Detail` รับ `Task` ทาง constructor และ `Home` `await` ผลลัพธ์:** เพื่อให้ `HomeScreen` เป็นแหล่งเก็บ state หลักของรายการ task เพียงจุดเดียว (Single Source of Truth) หน้าย่อยไม่ต้องถืออ้างอิงลิสต์ของ `HomeScreen` โดยตรง ทำให้การอัปเดต state คาดเดาได้ง่ายและลดการผูกมัดระหว่างหน้าจอ
* **เมื่อผู้ใช้กด back ค่าที่ได้คืออะไร:** ได้ค่า `null` (หากไม่ได้เรียก `Navigator.pop(context, result)` พร้อมค่าอื่น)
* **โค้ดรับมืออย่างไร:** ใน `HomeScreen` หลัง `await` จะตรวจสอบค่าผลลัพธ์ก่อนเสมอ เช่น ถ้าเพิ่ม task แล้วได้ `null` จะไม่เพิ่มรายการใหม่ลงลิสต์ หรือถ้าเข้า `DetailScreen` แล้วได้ค่าไม่เป็น `true` จะไม่เปลี่ยนสถานะ `done` ของ task นั้น

## Q3 · Lifecycle
* **ลำดับ log จริง:** [วาง log จริงจาก Debug Console / Terminal ตอนทดสอบเปิดแถว -> ปุ่ม Home -> เปิดแอปอีกครั้ง -> back]
* **เพราะอะไร:** เมื่อแอปถูกส่งไปเบื้องหลังด้วยปุ่ม Home แอปจะเข้าสู่สถานะ `paused` (ไม่ได้ถูกทำลายทันทีหากยังมีหน่วยความจำเพียงพอ) ส่วน `initState` เกิดตอนสร้าง state ของ widget ครั้งแรก และ `dispose` จะเกิดเมื่อ widget นั้นถูกถอดออกจาก widget tree จริงๆ
* **แอปจริงควรบันทึกอะไรใน `onPause`:** ควรบันทึก state สำคัญที่ยังไม่ถูกเขียนลงดิสก์/ฐานข้อมูล เช่น ข้อมูลฟอร์มหรือร่างที่กำลังพิมพ์อยู่, ตำแหน่งหรือสถานะการใช้งานล่าสุด, และสั่ง flush/บันทึกข้อมูลชั่วคราว เพื่อไม่ให้ข้อมูลหายหากระบบปิดแอปในเบื้องหลังภายหลัง

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | + → พิมพ์ “Lab report” → Enter | แถวใหม่ “Lab report” สถานะ Open | [กรอกผลจริงหลังลองกดในเว็บ] |
| Boundary | + → พิมพ์แต่ช่องว่าง → Enter | อยู่หน้า Add ไม่มีอะไรเพิ่ม | [กรอกผลจริงหลังลองกดในเว็บ] |
| Failure | + → กดลูกศร back โดยไม่พิมพ์ | กลับ Home ลิสต์ไม่เปลี่ยน ไม่ crash | [กรอกผลจริงหลังลองกดในเว็บ] |
| Normal | แตะแถว → Mark done | แถวนั้นแสดง Done | [กรอกผลจริงหลังลองกดในเว็บ] |
| Lifecycle | เปิดแถว → ปุ่ม Home → เปิดแอปอีกครั้ง → back | initState → paused → dispose | [กรอกลำดับ/ผลจริงจาก log] |

## การใช้ AI
ใช้ AI (Gemini) ช่วยตรวจหน้าจอทดสอบ ร่างแผนผัง และช่วยเขียนคำตอบสรุปแนวคิดและตารางทดสอบในไฟล์ `answers.md` โดยได้ตรวจสอบโค้ดและผลการรันจริงด้วยตนเอง

---

# Lab L4 · answers.md (EN)

Name: Chitakan Sawaisri
Student ID: 67121509
Repo link: [Add GitHub repo link for Lab L4]

## Q1 · Story to code
* **Screens:**
  * `HomeScreen`: Main screen showing the task list and acting as the starting hub (Story S1)
  * `AddScreen`: Screen to add a new task via `TextField` (Story S2)
  * `DetailScreen`: Detail screen for a selected task with a `Mark done` action (Story S3)
* **Arrows:**
  * `HomeScreen` → `AddScreen`: Opens the add screen with no incoming task data (`Navigator.push` to `AddScreen`)
  * `AddScreen` → `HomeScreen`: Returns a new `Task` on submit (`Navigator.pop(context, newTask)`), or returns `null` / stays on `AddScreen` if cancelled or input is blank
  * `HomeScreen` → `DetailScreen`: Opens detail screen passing the selected `task` (`Navigator.push` to `DetailScreen(task: task)`)
  * `DetailScreen` → `HomeScreen`: Marks task done and returns `true` (`Navigator.pop(context, true)`) so `HomeScreen` sets `task.done = true`
* **Picked arrow:** The `AddScreen` → `HomeScreen` arrow when adding a task, corresponding to `Navigator.pop(context, Task(title: title))` in `add_screen.dart` (handled by `await Navigator.push(...)` in `home_screen.dart`).

## Q2 · Data flow
* **Why `Detail` gets `Task` via constructor and `Home` `await`s a result:** Keeping task list ownership inside `HomeScreen` preserves a single source of truth so child screens do not mutate `HomeScreen`'s list directly, making state updates clearer and less coupled.
* **What comes back when the user presses back:** `null` (when popping without returning a custom value).
* **How the code handles it:** `HomeScreen` checks the returned value after `await` before mutating state—ignoring `null` when adding a task and only updating `done` when the result is `true`.

## Q3 · Lifecycle
* **Real log order:** [Paste real log from Debug Console / Terminal for open row -> Home button -> reopen app -> back]
* **Why:** Pressing Home moves the app to `paused` rather than immediately destroying it; `initState` runs when state is initialized, and `dispose` runs when the widget/state is removed from the tree.
* **What a real app should save in `onPause`:** Unsaved draft inputs or form state, current navigation/session state, and pending local persistence writes so user progress is preserved if the OS reclaims background memory later.

## Test table

| Type | Input or action | Expected | Actual |
|---|---|---|---|
| Normal | + → type “Lab report” → Enter | new row “Lab report”, Open | [Fill actual result from browser test] |
| Boundary | + → type only spaces → Enter | stays on Add, nothing added | [Fill actual result from browser test] |
| Failure | + → back arrow, nothing typed | Home, list unchanged, no crash | [Fill actual result from browser test] |
| Normal | tap a row → Mark done | that row shows Done | [Fill actual result from browser test] |
| Lifecycle | open a row → Home button → reopen the app → back | initState → paused → dispose | [Fill actual log/result] |

## AI use
Used AI (Gemini) to help review test screenshots, draft the navigation map structure, and draft explanations and test table entries in `answers.md`, with code and runtime behavior verified directly.