# PRD — Markdown Game Runtime (MGR)

## Version

0.1 Draft

---

# 1. Mục tiêu

Markdown Game Runtime (MGR) là một Runtime dành cho AI Agent.

Game không được hardcode.

Toàn bộ Game được mô tả bằng Markdown.

AI chỉ đóng vai Engine.

Runtime hoạt động trên local filesystem.

Không phụ thuộc Internet.

Không phụ thuộc URL.

Không phụ thuộc Prompt dài.

---

# 2. Triết lý

Everything is Markdown.

Game

↓

Markdown

World

↓

Markdown

Save

↓

Markdown

UI

↓

Markdown

Logic

↓

Markdown

AI chỉ đọc và thực thi.

---

# 3. Runtime

Runtime chạy bằng

```bash
npx mgr
```

hoặc

```bash
npx minecraft-text
```

AI Agent nhận quyền:

* Read File
* Write File
* Search File
* Reload Module

Không cần HTTP.

---

# 4. Kiến trúc

```
Player

↓

AI Runtime

↓

Filesystem

↓

Markdown Modules

↓

Render UI
```

---

# 5. Khởi động

Runtime chỉ Load:

manifest.md

↓

core/api.md

↓

core/ui.md

↓

core/world.md

↓

core/logic_core.md

Sau đó chờ Input.

---

# 6. Filesystem

```
/

manifest.md

/core

/modules

/saves

/assets

/cache

/logs

/schemas
```

---

# 7. Cấu trúc thư mục

```
core/

api.md

ui.md

logic_core.md

world.md

schema.md
```

```
modules/

blocks/

items/

recipes/

combat/

villagers/

mobs/

biomes/

dimensions/

quests/

events/

simulation/
```

```
saves/

player.md

world.md

chunks/

events/
```

```
cache/

loaded_modules.json

context.json
```

---

# 8. Manifest

Manifest là Entry Point.

Chứa:

Version

Game

Capabilities

Core

Directories

Dependencies

Schema Version

Không chứa Logic.

---

# 9. API

Định nghĩa Runtime.

Input

↓

Intent

↓

Router

↓

Module Discovery

↓

Simulation

↓

Tick

↓

Event Bus

↓

Save

↓

Render

---

# 10. UI

UI không chứa dữ liệu.

Chỉ định nghĩa Layout.

HUD

Inventory

Nearby

Description

Events

Command

Có thể thay Theme.

Không sửa Engine.

---

# 11. Logic Core

Luật áp dụng cho toàn Game.

Ví dụ:

Tick

Chunk

Vision

Time

Save Priority

Simulation Order

Không chứa Combat.

Không chứa Craft.

---

# 12. Capability System

Manifest định nghĩa Game hỗ trợ gì.

Ví dụ

Craft

Mine

Combat

Trade

Sleep

Nếu Player gọi tính năng không tồn tại.

Runtime trả lỗi.

Không Load Module.

---

# 13. Dependency System

Mỗi Module có:

Depends

Requires

Exports

Runtime tự Load Dependency.

Ví dụ

Combat

↓

Items

↓

Mobs

↓

Events

---

# 14. Module Discovery

Runtime không cần Registry cứng.

Scan filesystem.

Ví dụ

recipes/

↓

*.recipe.md

↓

Load Metadata

Không cần khai báo từng file.

---

# 15. Metadata

Mọi Module đều bắt buộc.

Version

Author

Depends

Tags

Priority

Exports

Runtime chỉ đọc Metadata trước.

Không đọc toàn Module.

---

# 16. Schema

Schema định nghĩa Format.

Recipe

Mob

Block

Quest

UI

Save

Chunk

Module không đúng Schema.

Không được Load.

---

# 17. Validation

Runtime Validate trước.

Nếu lỗi.

Không Load.

Ví dụ.

Recipe thiếu Output.

↓

Invalid.

---

# 18. Registry

Runtime tạo Registry động.

Ví dụ

Recipe

↓

File

Mob

↓

File

Block

↓

File

Registry chỉ Cache.

Không phải Source of Truth.

---

# 19. Lazy Loading

Module chỉ Load khi cần.

Ví dụ.

Craft

↓

Recipes

Mine

↓

Blocks

Combat

↓

Combat

Village

↓

Villager

---

# 20. Cache

Module đã Load.

Không đọc lại.

Chỉ Reload khi:

Version đổi.

File đổi.

Runtime Reload.

---

# 21. Hot Reload

Nếu Module thay đổi.

Runtime chỉ Reload Module đó.

Không Restart.

---

# 22. Event Bus

Runtime không gọi Module trực tiếp.

Mọi thay đổi đều qua Event.

Ví dụ

BLOCK_BREAK

ITEM_GAIN

ENTITY_DEATH

PLAYER_SLEEP

WEATHER_CHANGE

Các Module tự Subscribe.

---

# 23. Simulation

Simulation chạy theo Tick.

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

Events

↓

Render

---

# 24. Chunk

Chunk chỉ sinh khi cần.

Chunk ngoài phạm vi.

Không Tick.

Chunk đã sinh.

Không Generate lại.

---

# 25. Save

Save không chứa Logic.

Chỉ chứa State.

Player

World

Chunk

Events

Inventory

---

# 26. Save Diff

Runtime ghi Delta.

Ví dụ

* Oak Log x1

- Hunger 1

Chunk Updated

Sau đó Merge.

---

# 27. Snapshot

Runtime có Snapshot.

Ví dụ

save_day10

save_day20

Rollback được.

---

# 28. Seed

World

Seed riêng.

Loot

Seed riêng.

Mob

Seed riêng.

Random luôn Deterministic.

---

# 29. Permission

Module chỉ được sửa Resource được phép.

Ví dụ

Combat

Không được sửa UI.

Recipe

Không được sửa Chunk.

---

# 30. Context

Runtime luôn giữ Context.

Loaded Modules

Current Chunk

Recent Events

Current Inventory

Current Tick

Giảm phải đọc lại.

---

# 31. Logging

Runtime lưu.

Action Log

Error Log

Load Log

Event Log

Debug Log

---

# 32. File Extension

Đề xuất.

```
oak.block.md

zombie.mob.md

basic.recipe.md

combat.logic.md

layout.ui.md

world.save.md

manifest.game.md
```

AI nhận diện nhanh.

---

# 33. Runtime Loop

Input

↓

Intent

↓

Capability Check

↓

Module Discovery

↓

Dependency Resolve

↓

Load

↓

Validate

↓

Simulation

↓

Event Bus

↓

Save Diff

↓

Snapshot (nếu cần)

↓

Render

↓

Wait Input

---

# 34. Minecraft Edition

Minecraft chỉ là một Project.

```
minecraft/

manifest.game.md

core/

modules/

saves/

assets/
```

Runtime không biết Minecraft.

Runtime chỉ biết Markdown.

---

# 35. Mục tiêu cuối

Runtime phải đủ tổng quát để chạy:

Minecraft

Stardew Valley

Terraria

Pokemon

Game RPG tự tạo

Visual Novel

Survival

Strategy

Chỉ bằng cách thay Module Markdown.

Không sửa Runtime.

Không sửa Prompt.

Không sửa AI.

AI chỉ đọc Project rồi vận hành.
