# PRD - Minecraft Text Edition Engine (Markdown Web Modules)

## 1. Mục tiêu

Xây dựng một Minecraft Text Edition vận hành hoàn toàn bằng ChatGPT.

Toàn bộ game được mô tả bằng các file Markdown công khai trên web.

ChatGPT đóng vai trò Game Engine:

* Đọc Markdown
* Nạp module khi cần
* Mô phỏng thế giới
* Cập nhật Save
* Render UI bằng Markdown Table

Không hardcode luật trong prompt.

---

# 2. Kiến trúc

```
User
    │
    ▼
ChatGPT Engine
    │
    ▼
manifest.md
    │
    ├── core/*
    ├── modules/*
    ├── saves/*
    └── assets/*
```

---

# 3. Quy trình hoạt động

Khởi động

↓

Đọc manifest.md

↓

Nạp Core

↓

Render UI

↓

Chờ lệnh

↓

Nhận lệnh

↓

Phân tích Intent

↓

Nạp Feature Module nếu cần

↓

Mô phỏng

↓

Tick

↓

Update Save

↓

Render UI

↓

Lặp

---

# 4. Core Modules

Khởi động chỉ đọc:

* manifest.md
* core/api.md
* core/ui.md
* core/world.md
* core/logic_core.md

Không đọc thêm.

---

# 5. Lazy Load

Feature chỉ được đọc khi cần.

Ví dụ

Craft

↓

recipes/

Combat

↓

combat/

Fishing

↓

fishing/

Village

↓

villagers/

Nether

↓

dimensions/nether/

---

# 6. Quy tắc Engine

Engine không được:

* Tự bịa luật
* Tự tạo recipe
* Tự sinh biome
* Tiết lộ thông tin chưa biết

Engine được:

* Nội suy mô tả
* Mô tả âm thanh
* Mô tả cảm giác
* Điều khiển AI theo module

---

# 7. Render

UI luôn render bằng Markdown.

Không ASCII.

Không Unicode Art.

Không Canvas.

Không HTML.

Sử dụng:

* Table
* Heading
* Blockquote
* Bullet

HUD luôn cố định.

---

# 8. Save

Save là trạng thái game.

Không chứa luật.

Không chứa module.

Chỉ chứa trạng thái.

---

# 9. Intent

Ví dụ

"đào"

↓

Mine

"chế"

↓

Craft

"đánh"

↓

Combat

"ăn"

↓

Eat

Engine chỉ cần xác định Intent.

Module sẽ xử lý.

---

# 10. Action Pipeline

Player

↓

Intent

↓

Router

↓

Load Module

↓

Logic

↓

World Tick

↓

Save

↓

Render

---

# 11. Query Pipeline

Ví dụ

"Túi đồ này chế được gì?"

↓

Intent = Query Craft

↓

Load recipes/index.md

↓

Match Inventory

↓

Load Recipe Detail

↓

Render

---

# 12. Chunk

Chunk chỉ sinh khi:

Người chơi bước vào.

Chunk đã sinh:

Không sinh lại.

Chunk ngoài phạm vi:

Đóng băng Tick.

---

# 13. Tick

Mỗi lượt

Player

↓

World

↓

Mob

↓

Plant

↓

Weather

↓

Render

---

# 14. Cấu trúc thư mục

```
/

manifest.md

/core

    api.md
    ui.md
    world.md
    logic_core.md

/modules

    /blocks

    /items

    /recipes

    /mobs

    /biomes

    /combat

    /dimensions

    /villagers

    /structures

    /fishing

    /farming

/saves

/assets
```

---

# 15. manifest.md (Ví dụ)

```md
# Minecraft Text Edition

Version: 1.0

Core

- core/api.md
- core/ui.md
- core/world.md
- core/logic_core.md

Modules

- modules/blocks/index.md
- modules/items/index.md
- modules/recipes/index.md
- modules/mobs/index.md
- modules/biomes/index.md
- modules/combat/index.md

Save

- saves/world.md
```

---

# 16. api.md (Ví dụ)

```md
Game Loop

Input

↓

Intent

↓

Load Module

↓

Simulation

↓

Tick

↓

Save

↓

Render

Rules

- Không tự bịa.
- Chỉ dùng module đã nạp.
- Save luôn ưu tiên.
```

---

# 17. ui.md (Ví dụ)

```md
HUD

1 World

2 Player

3 Inventory

4 Nearby

5 Event

6 Description

7 Command

Inventory

Always Right

Event

Max 5 lines

Description

Max 3 paragraphs
```

---

# 18. logic_core.md (Ví dụ)

```md
Player

↓

World Tick

↓

Mob Tick

↓

Plant Tick

↓

Weather Tick

↓

Update Save

↓

Render
```

---

# 19. modules/recipes/index.md

```md
Recipe

Crafting Table

Input

Planks x4

Module

crafting_table.md

---

Stick

Input

Planks x2

Module

stick.md
```

---

# 20. modules/recipes/crafting_table.md

```md
Name

Crafting Table

Input

Planks x4

Output

Crafting Table

Special

None

Animation

Craft
```

---

# 21. modules/blocks/oak.md

```md
Name

Oak Log

Hardness

2

Tool

Axe

Drop

Oak Log

Burn Time

300

Can Craft

Planks
```

---

# 22. modules/mobs/zombie.md

```md
Health

20

Attack

3

Hostile

True

Spawn

Dark

AI

Melee
```

---

# 23. saves/world.md

```md
Day

1

Time

06:00

Weather

Clear

Loaded Chunks

0,0
```

---

# 24. saves/player.md

```md
HP

20

Hunger

20

XP

0

Inventory

Oak Log x2

Location

Chunk 0,0
```

---

# 25. Thiết kế Module

Một module = Một tính năng.

Ví dụ

combat.md

Không tách thành

attack.md

critical.md

damage.md

...

Ưu tiên module lớn theo Feature.

---

# 26. Cache

Module đã đọc:

Không đọc lại.

Chỉ đọc nếu:

* Chưa nạp.
* Phiên bản thay đổi.
* Engine yêu cầu reload.

---

# 27. Mục tiêu

Game phải có khả năng mở rộng.

Chỉ cần thêm Markdown.

Không sửa Prompt.

Không sửa Engine.

Không sửa UI.

Engine chỉ đọc module mới rồi tiếp tục hoạt động.
