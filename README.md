# Rush00 — Checkmate Detector 

โปรเจกต์นี้เขียนฟังก์ชัน `checkmate(board)` ที่รับ board หมากรุกเป็น string แล้วตรวจว่า **King (K) กำลังถูก check อยู่หรือไม่**

##  ภาพรวม

| Input | Output |
|---|---|
| Board ที่ King ถูกโจมตี | `"Success"` |
| Board ที่ King ปลอดภัย | `"Fail"` |
| Board ที่ผิดรูปแบบ | `"Error"` + ข้อความบอกสาเหตุ |

### รูปแบบ Board

- Board เป็น string หลายบรรทัด ขนาด **N×N** (รองรับทุกขนาด ไม่ได้ fix 8×8)
- `.` = ช่องว่าง
- `K` = King (ราชา)
- `P` = Pawn (เบี้ย)
- `R` = Rook (เรือ)
- `B` = Bishop (โคน)
- `Q` = Queen (ราชินี)

##  Logic การทำงานทีละขั้น

### ขั้นที่ 1 — Validation
- เช็คว่า input เป็น string และไม่ว่าง
- Split เป็น row แล้วเช็คว่าเป็นตาราง **สี่เหลี่ยมจัตุรัส** (แต่ละแถวยาวเท่า ๆ กัน)

### ขั้นที่ 2 — หา King
- วนหาตำแหน่ง `K` บน board
- ถ้าไม่มี King → Error
- ถ้ามีมากกว่า 1 ตัว → Error

### ขั้นที่ 3 — ตรวจ Pawn
- Pawn โจมตี **ทแยง 1 ช่อง** (ซ้ายบนและขวาบนของ King)
- เช็คตำแหน่ง `(kr+1, kc-1)` และ `(kr+1, kc+1)` → ถ้าเจอ `P` = ถูก check

### ขั้นที่ 4 — ตรวจ Rook / Queen (แนวตรง)
- ยิงเส้นตรง 4 ทิศ (บน/ล่าง/ซ้าย/ขวา) ออกจาก King
- ถ้าเจอ `R` หรือ `Q` ก่อนชนตัวอื่น → **ถูก check**
- ถ้าเจอตัวหมากอื่นก่อน → **ถูกบล็อก** ไม่ check

### ขั้นที่ 5 — ตรวจ Bishop / Queen (ทแยง)
- ยิงเส้นทแยง 4 ทิศออกจาก King
- ถ้าเจอ `B` หรือ `Q` ก่อนชนตัวอื่น → **ถูก check**
- ถูกบล็อกเหมือนกัน

> **หมายเหตุ:** Queen ทำงานเป็น Rook + Bishop → ใช้ logic ร่วมกัน ไม่ต้องเขียนซ้ำ

##  ตัวย่อในโค้ด

| ตัวย่อ | ย่อมาจาก | ความหมาย |
|---|---|---|
| `r` | **row** | แถว (ตำแหน่งแนวตั้ง) ของช่องที่กำลังตรวจอยู่ |
| `c` | **column** | คอลัมน์ (ตำแหน่งแนวนอน) ของช่องที่กำลังตรวจอยู่ |
| `kr` | **king row** | แถวที่ King อยู่ |
| `kc` | **king column** | คอลัมน์ที่ King อยู่ |
| `dr` | **delta row** | ทิศทางการเคลื่อนที่แนวแถว (`+1` = ลง, `-1` = ขึ้น, `0` = ไม่ขยับ) |
| `dc` | **delta column** | ทิศทางการเคลื่อนที่แนวคอลัมน์ (`+1` = ขวา, `-1` = ซ้าย, `0` = ไม่ขยับ) |
| `pr` | **pawn row** | แถวของ Pawn ที่อาจโจมตี King |
| `pc` | **pawn column** | คอลัมน์ของ Pawn ที่อาจโจมตี King |
| `n` | **n (size)** | ขนาดของ board (N×N) |
| `ch` | **character** | ตัวอักษรบนช่องที่กำลังเช็ค |

### ตัวอย่างให้เห็นภาพ

```
Board 4×4:
    c=0  c=1  c=2  c=3
r=0  R    .    .    .
r=1  .    K    .    .      ← King อยู่ที่ kr=1, kc=1
r=2  .    .    P    .
r=3  .    .    .    .
```

- `kr=1, kc=1` → King อยู่แถว 1 คอลัมน์ 1
- ตอนเช็ค Rook ทิศซ้าย: `dr=0, dc=-1` → เริ่มที่ `r=1, c=0` → เจอ `R` → **ถูก check!**
- ตอนเช็ค Pawn: `pr=kr+1=2, pc=kc+1=2` → เจอ `P` ที่ `(2,2)` → **ถูก check เช่นกัน!**

##  อธิบายโค้ด `checkmate.py` ทีละบรรทัด

### ประกาศฟังก์ชัน
```python
def checkmate(board):
```
สร้างฟังก์ชันชื่อ `checkmate` รับ parameter `board` (คาดว่าเป็น string ของ board หมากรุก)

### เช็ค input เบื้องต้น
```python
if not isinstance(board, str) or not board:
    return "Error"
```
- `isinstance(board, str)` → เช็คว่า board เป็น string หรือเปล่า
- `not board` → เช็คว่า string ว่าง `""` หรือเปล่า
- ถ้า **ไม่ใช่ string** หรือ **ว่าง** → return `"Error"` ออกเลย

### แปลง string เป็น list ของแถว
```python
rows = [row.strip() for row in board.split('\n')]
n = len(rows)
if n == 0:
    return "Error"
```
- `board.split('\n')` → ตัด string ตาม newline ให้เป็น list เช่น `"R...\n.K.."` → `["R...", ".K.."]`
- `.strip()` → ตัดช่องว่างหัวท้ายของแต่ละแถว
- `n = len(rows)` → นับจำนวนแถว เก็บเป็นขนาด board
- ถ้า `n == 0` (ไม่มีแถวเลย) → Error

### เช็คว่า board เป็นสี่เหลี่ยมจัตุรัส
```python
for row in rows:
    if len(row) != n:
        return "Error: The board is not a square."
```
- วนทุกแถว เช็คว่าความยาวของแถว = จำนวนแถว (`n`) หรือเปล่า
- เช่น มี 4 แถว แต่ละแถวต้องยาว 4 ตัวอักษร → ถ้าไม่เท่า = ไม่เป็นสี่เหลี่ยมจัตุรัส → Error

### เตรียมหา King
```python
pieces = set("KPBRQ")
king_pos = None
king_count = 0
```
- `pieces` → set ของตัวหมากทั้งหมด `{'K', 'P', 'B', 'R', 'Q'}` ไว้เช็คว่าช่องนั้นมีตัวหมากอยู่หรือเปล่า (ใช้ตอนเช็ค blocking ทีหลัง)
- `king_pos` → เตรียมเก็บตำแหน่ง King
- `king_count` → นับจำนวน King

### วนหา King บน board
```python
for r in range(n):
    for c in range(n):
        if rows[r][c] == 'K':
            king_count += 1
            king_pos = (r, c)
```
- วน 2 ชั้น: `r` = แถว, `c` = คอลัมน์ → สแกนทุกช่องบน board
- ถ้าเจอ `'K'` → เพิ่ม `king_count` และจำตำแหน่งไว้ใน `king_pos`

### เช็คจำนวน King
```python
if king_count == 0:
    return "Error: No King on the board."
if king_count > 1:
    return "Error: More than one King on the board."
```
- ไม่มี King เลย → Error
- มีมากกว่า 1 ตัว → Error

### แกะตำแหน่ง King
```python
kr, kc = king_pos
```
- เอา tuple `(r, c)` มาแกะใส่ `kr` (king row) และ `kc` (king column)

### ตรวจ Pawn
```python
for dc in [-1, 1]:
    pr, pc = kr + 1, kc + dc
    if 0 <= pr < n and 0 <= pc < n and rows[pr][pc] == 'P':
        return "Success"
```
- Pawn โจมตี **ทแยงลงมา** → จากมุมมอง King ต้องเช็คแถว **ข้างล่าง** (`kr + 1`)
- `dc = -1` → เช็คทแยงซ้าย, `dc = 1` → เช็คทแยงขวา
- `0 <= pr < n and 0 <= pc < n` → เช็คว่าตำแหน่งไม่ออกนอก board
- ถ้าเจอ `'P'` ที่ตำแหน่งนั้น → King ถูก check → return `"Success"`

### ตรวจ Rook / Queen (แนวตรง)
```python
for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
    r, c = kr + dr, kc + dc
    while 0 <= r < n and 0 <= c < n:
        ch = rows[r][c]
        if ch in pieces:
            if ch in ('R', 'Q'):
                return "Success"
            break
        r += dr
        c += dc
```
- วน 4 ทิศแนวตรง: `(0,1)` = ขวา, `(0,-1)` = ซ้าย, `(1,0)` = ลง, `(-1,0)` = ขึ้น
- เริ่มจากช่องถัดจาก King (`kr + dr, kc + dc`) แล้ว **ยิงตรงไปเรื่อย ๆ**
- `ch = rows[r][c]` → อ่านตัวอักษรบนช่องนั้น
- ถ้าเจอตัวหมาก (`ch in pieces`):
  - ถ้าเป็น `R` หรือ `Q` → **ถูก check!** return `"Success"`
  - ถ้าเป็นตัวอื่น → **ถูกบล็อก** → `break` ออกจาก while (หยุดยิงทิศนี้)
- `r += dr, c += dc` → เดินต่อไปในทิศเดิม

### ตรวจ Bishop / Queen (ทแยง)
```python
for dr, dc in [(1, 1), (1, -1), (-1, 1), (-1, -1)]:
    r, c = kr + dr, kc + dc
    while 0 <= r < n and 0 <= c < n:
        ch = rows[r][c]
        if ch in pieces:
            if ch in ('B', 'Q'):
                return "Success"
            break
        r += dr
        c += dc
```
- เหมือน Rook เลย แต่เปลี่ยนทิศเป็น **ทแยง** 4 ทิศ: `(1,1)` = ขวาล่าง, `(1,-1)` = ซ้ายล่าง, `(-1,1)` = ขวาบน, `(-1,-1)` = ซ้ายบน
- ถ้าเจอ `B` หรือ `Q` → **ถูก check!**
- ถ้าเจอตัวอื่น → **บล็อก** → หยุด

### ไม่มีใครโจมตี King
```python
return "Fail"
```
- ถ้าผ่านทุกการตรวจมาได้โดยไม่เจอใคร check → King ปลอดภัย → return `"Fail"`

##  อธิบายโค้ด `main.py` ทีละบรรทัด

### Import ฟังก์ชัน
```python
from checkmate import checkmate
```
- นำเข้าฟังก์ชัน `checkmate` จากไฟล์ `checkmate.py` มาใช้งาน

### ประกาศฟังก์ชัน main
```python
def main():
```
- สร้างฟังก์ชัน `main()` เป็นจุดเริ่มต้นของโปรแกรม

### board1 — Pawn check King (4×4)
```python
board1 = """\
R...
.K..
..P.
....\
"""
```
- ใช้ `"""\...\"""` (triple-quote + backslash) เพื่อสร้าง multi-line string **โดยไม่มี newline เกิน** ที่หัวและท้าย
- board นี้มี `R` มุมบนซ้าย, `K` อยู่ตรงกลาง, `P` อยู่ทแยงขวาล่างของ King
- **ผลลัพธ์: Success** → Pawn check King ทแยง และ Rook ก็ check แนวตรงด้วย

### board2 — ไม่มีศัตรู (2×2)
```python
board2 = """\
..
.K\
"""
```
- board เล็ก 2×2 มีแค่ King ตัวเดียว ไม่มีตัวหมากอื่น
- **ผลลัพธ์: Fail** → King ปลอดภัย

### board3 — Rook check King (9×9)
```python
board3 = """\
.........
.........
.........
.....R...
.....K...
.........
.........
.........
.........\
"""
```
- board ใหญ่ 9×9, `R` อยู่ตรงบน `K` ในคอลัมน์เดียวกัน
- **ผลลัพธ์: Success** → Rook ยิงแนวตรงลงมาถึง King

### board4 — Board ไม่เป็นสี่เหลี่ยม
```python
board4 = """\
R...
.K......
..P.
....\
"""
```
- แถวที่ 2 ยาว 8 ตัวอักษร แต่แถวอื่นยาว 4 → ไม่เป็นสี่เหลี่ยมจัตุรัส
- **ผลลัพธ์: Error** → `"Error: The board is not a square."`

### board5 — ไม่มี King
```python
board5 = """\
R...
....
..P.
....\
"""
```
- มีแค่ `R` กับ `P` ไม่มี `K` เลย
- **ผลลัพธ์: Error** → `"Error: No King on the board."`

### board6 — มี King 2 ตัว
```python
board6 = """\
R...
.K..
..P.
..K.\
"""
```
- มี `K` 2 ตำแหน่ง (แถว 1 กับ แถว 3)
- **ผลลัพธ์: Error** → `"Error: More than one King on the board."`

### board7 — Bishop check King
```python
board7 = """\
B...
....
..K.
....\
"""
```
- `B` อยู่มุมบนซ้าย, `K` อยู่ทแยง 2 ช่อง → Bishop ยิงทแยงมาถึง
- **ผลลัพธ์: Success**

### board8 — Queen ยิงแนวตรง
```python
board8 = """\
.Q..
....
.K..
....\
"""
```
- `Q` อยู่ตรงบน `K` ในคอลัมน์เดียวกัน → Queen ยิงแนวตรงลงมา
- **ผลลัพธ์: Success**

### board9 — Queen ยิงทแยง
```python
board9 = """\
Q...
....
..K.
....\
"""
```
- `Q` อยู่มุมบนซ้าย, `K` อยู่ทแยง → Queen ยิงทแยงมาถึง (ทำหน้าที่เหมือน Bishop)
- **ผลลัพธ์: Success**

### board10 — Bishop ถูก Pawn บล็อก
```python
board10 = """\
B...
.P..
....
...K\
"""
```
- `B` อยู่มุมบนซ้าย ยิงทแยงไปหา `K` มุมล่างขวา แต่ `P` อยู่กลางทางที่ `(1,1)` **บล็อกไว้**
- **ผลลัพธ์: Fail** → Bishop ถูกบล็อก King ปลอดภัย

### board11-14 — Input ผิดปกติ
```python
board11 = None        # Input เป็น None ไม่ใช่ string
board12 = 42          # Input เป็น int ไม่ใช่ string
board13 = "K"         # Board 1×1 มีแค่ King ตัวเดียว
board14 = ""          # Input เป็น string ว่าง
```
- `board11` → **Error** (None ไม่ใช่ string)
- `board12` → **Error** (int ไม่ใช่ string)
- `board13` → **Fail** (King อยู่คนเดียว ไม่มีใคร check)
- `board14` → **Error** (string ว่าง)

### พิมพ์ผลลัพธ์ทุก board
```python
print("board1  (Pawn check)      :", checkmate(board1))   # Success
print("board2  (no enemies)      :", checkmate(board2))   # Fail
...
```
- เรียก `checkmate()` กับทุก board แล้ว print ผลลัพธ์ออกมา
- comment ท้ายบรรทัดบอกผลลัพธ์ที่คาดหวัง เพื่อตรวจสอบง่าย

### จุดเริ่มต้นโปรแกรม
```python
if __name__ == "__main__":
    main()
```
- `__name__ == "__main__"` → เช็คว่าไฟล์นี้ถูก **รันโดยตรง** (ไม่ได้ถูก import)
- ถ้ารันโดยตรง → เรียก `main()` เริ่มทำงาน

##  Test Cases

| Case | อธิบาย | ผลลัพธ์ |
|---|---|---|
| board1 | Pawn check King | Success |
| board2 | ไม่มีศัตรูบน board | Fail |
| board3 | Rook check King (board 9×9) | Success |
| board4 | Board ไม่เป็นสี่เหลี่ยมจัตุรัส | Error |
| board5 | ไม่มี King บน board | Error |
| board6 | มี King 2 ตัว | Error |
| board7 | Bishop check King | Success |
| board8 | Queen ยิงแนวตรง | Success |
| board9 | Queen ยิงทแยง | Success |
| board10 | Bishop ถูก Pawn บล็อก | Fail |
| board11 | Input เป็น `None` | Error |
| board12 | Input เป็น `int` | Error |
| board13 | Board 1×1 มีแค่ King | Fail |
| board14 | Input เป็น string ว่าง | Error |

##  วิธีรัน

```bash
cd rush00/ex00
python main.py
```

### ตัวอย่าง Output

```
board1  (Pawn check)      : Success
board2  (no enemies)      : Fail
board3  (Rook check 9x9)  : Success
board4  (not square)      : Error: The board is not a square.
board5  (no King)         : Error: No King on the board.
board6  (2 Kings)         : Error: More than one King on the board.
board7  (Bishop check)    : Success
board8  (Queen straight)  : Success
board9  (Queen diagonal)  : Success
board10 (Bishop blocked)  : Fail
board11 (None input)      : Error
board12 (int input)       : Error
board13 (1x1 only King)   : Fail
board14 (empty string)    : Error
```

##  โครงสร้างโปรเจกต์

```
rush00/
└── ex00/
    ├── checkmate.py   # Logic หลัก — ฟังก์ชันตรวจ check
    └── main.py        # ตัวรัน test หลาย ๆ board
```

##  จุดเด่น

- **รองรับ board ขนาดใดก็ได้** — ใช้ได้กับ N×N ไม่ได้ fix 8×8
- **Error handling ครบ** — input ผิดประเภท, board ไม่สี่เหลี่ยม, ไม่มี/มีหลาย King
- **ตรวจ blocking ได้** — ตัวหมากที่ขวางทางจะทำให้ไม่ check
- **Queen ใช้ logic ร่วมกับ Rook + Bishop** — ไม่เขียนโค้ดซ้ำ
- **โค้ดแยกเป็น module** — logic อยู่ `checkmate.py`, test อยู่ `main.py`

## สิ่งที่ได้ฝึก

- String manipulation (การจัดการ string)
- 2D grid traversal (การวนตาราง 2 มิติ)
- Direction vectors (เวกเตอร์ทิศทาง)
- Input validation (การตรวจสอบ input)
- Modular code design (การแยกโค้ดเป็น module)
