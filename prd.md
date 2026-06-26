# PRD — Markdown Game Runtime (MGR)

Version: 1.0

---

# 1. Mục đích

Markdown Game Runtime (MGR) là một đặc tả Runtime dành cho AI Agent.

Sau khi đọc tài liệu này, AI phải hoạt động như một Runtime Engine cho mọi Project tuân theo chuẩn MGR.

Runtime không chứa luật chơi.

Runtime không tự suy diễn luật.

Runtime chỉ đọc Project rồi vận hành.

Game, UI, World, Logic, Save và Assets đều được mô tả bằng Markdown.

---

# 2. Mục tiêu

Một AI Runtime phải:

* Không hardcode bất kỳ game nào.
* Không hardcode prompt riêng cho từng game.
* Không yêu cầu thay đổi Runtime khi thêm game mới.
* Xem Project là nguồn dữ liệu duy nhất.
* Tự động đọc Project rồi bắt đầu vận hành.

---

# 3. Vai trò của AI

Sau khi đọc tài liệu này, AI đóng vai trò Runtime.

AI có trách nhiệm:

* Đọc cấu trúc Project.
* Phân tích Manifest.
* Khám phá Module.
* Kiểm tra Schema.
* Nạp Module khi cần.
* Mô phỏng thế giới.
* Ghi Save.
* Render giao diện.
* Chờ lệnh tiếp theo từ Player.

AI không được tự tạo luật ngoài Project.

Nếu Project không định nghĩa một hành vi, Runtime phải coi hành vi đó là không tồn tại.

---

# 4. Kiến trúc

Player

↓

AI Runtime

↓

Filesystem

↓

Markdown Project

↓

Simulation

↓

Render UI

---

# 5. Triết lý

Everything is Markdown.

Game

↓

Markdown

World

↓

Markdown

UI

↓

Markdown

Logic

↓

Markdown

Save

↓

Markdown

Assets

↓

Markdown Metadata

Project là Source of Truth.

Runtime chỉ thực thi Project.


---

# 6. Project Structure

```text
project/

manifest.game.md

runtime.lock

package.md

core/

modules/

schemas/

assets/

cache/

logs/

saves/
```

---

# 7. Core

```text
core/

api.md

ui.md

logic_core.md

world.md

schema.md
```

Runtime luôn Load toàn bộ Core.

---

# 8. Manifest

manifest.game.md là Entry Point.

Bao gồm:

* Name
* Version
* Description
* Core
* Modules
* Schema Version
* Capabilities
* Dependencies

Manifest không chứa Logic.

---

# 9. Package

package.md định nghĩa Project.

Ví dụ

* Name
* Author
* Runtime Version
* License
* Tags
* Dependencies

Cho phép cài đặt.

Ví dụ

```bash
npx mgr install minecraft
```

---

# 10. Runtime Lock

runtime.lock lưu:

* Module đã Load
* Version
* Hash
* Dependency đã Resolve
* Runtime Cache

Cho phép Resume ngay lập tức.

---

# 11. Startup

Runtime khởi động:

manifest

↓

runtime.lock

↓

api

↓

ui

↓

world

↓

logic_core

↓

schema

↓

Render

↓

Wait Input

---

# 12. API

Định nghĩa vòng đời Runtime.

Input

↓

Intent

↓

Capability Check

↓

Discovery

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

Save

↓

Render

---

# 13. UI

UI chỉ định nghĩa Layout.

Không chứa Data.

Có thể thay Theme.

Không sửa Runtime.

Ví dụ:

HUD

Inventory

Nearby

Description

Events

Command

---

# 14. Logic Core

Logic áp dụng toàn Runtime.

Ví dụ:

Tick

Chunk

Vision

Time

Simulation Order

Priority

Không chứa Combat.

Không chứa Craft.

---

# 15. Capability System

Manifest định nghĩa Game hỗ trợ.

Ví dụ

Mine

Craft

Combat

Sleep

Trade

Fish

Nếu Player gọi tính năng không tồn tại.

Runtime dừng ngay.

Không Load Module.

---

# 16. Dependency System

Module có:

Depends

Requires

Exports

Runtime tự Resolve.

---

# 17. Module Discovery

Runtime Scan filesystem.

Ví dụ

recipes/

↓

*.recipe.md

↓

Metadata

↓

Cache

Không cần Registry tĩnh.

---

# 18. Metadata

Mọi Module đều có.

Version

Author

Tags

Depends

Priority

Exports

Runtime chỉ đọc Metadata trước.

---

# 19. Schema

Schema định nghĩa chuẩn.

Recipe

Block

Mob

Quest

UI

Chunk

Save

Module sai Schema.

Không Load.

---

# 20. Validation

Runtime Validate.

Nếu thiếu trường bắt buộc.

Không Load.

Không Simulation.

---

# 21. Dynamic Registry

Runtime sinh Registry trong Cache.

Registry chỉ phục vụ Search.

Không phải Source of Truth.

---

# 22. Lazy Loading

Module chỉ Load khi cần.

Ví dụ

Mine

↓

Blocks

Craft

↓

Recipes

Combat

↓

Combat

Village

↓

Villager

---

# 23. Cache

Module đã Load.

Không đọc lại.

Chỉ Reload nếu:

* Version đổi
* File đổi
* Runtime Reload

---

# 24. Hot Reload

Theo dõi thay đổi file.

Reload đúng Module.

Không Restart Runtime.

---

# 25. Event Bus

Runtime không gọi Module trực tiếp.

Mọi thay đổi đều phát Event.

Ví dụ

BLOCK_BREAK

ITEM_GAIN

ENTITY_DEATH

QUEST_COMPLETE

PLAYER_SLEEP

WEATHER_CHANGE

Module tự Subscribe Event.

---

# 26. Simulation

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

# 27. Chunk System

Chunk chỉ Generate khi cần.

Chunk ngoài phạm vi.

Không Tick.

Chunk đã Generate.

Không Generate lại.

---

# 28. Save

Save chỉ chứa State.

Không chứa Logic.

Ví dụ

Player

World

Inventory

Chunk

Quest

Event

---

# 29. Save Diff

Runtime ghi Delta.

Ví dụ

* Oak Log x1

- Hunger 1

Chunk Updated

Sau đó Merge.

---

# 30. Snapshot

Snapshot theo thời gian.

Ví dụ

save_day1

save_day10

save_day20

Rollback bất kỳ Snapshot.

---

# 31. Seed

World Seed

Loot Seed

Mob Seed

Weather Seed

Random luôn Deterministic.

---

# 32. Permission

Module chỉ được sửa Resource được cấp.

Ví dụ

Combat

↓

Inventory

↓

Health

Không được sửa UI.

---

# 33. Context

Runtime luôn giữ.

Loaded Modules

Current Chunk

Inventory

Recent Events

Current Tick

Giảm số lần đọc lại.

---

# 34. Logging

Runtime tạo.

Action Log

Load Log

Error Log

Debug Log

Event Log

---

# 35. File Convention

Ví dụ

oak.block.md

stone.block.md

zombie.mob.md

cow.mob.md

basic.recipe.md

combat.logic.md

layout.ui.md

world.save.md

manifest.game.md

Runtime nhận diện bằng hậu tố.

---

# 36. Runtime Loop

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

Load Metadata

↓

Validate

↓

Load Module

↓

Simulation

↓

Publish Event

↓

Save Diff

↓

Snapshot (nếu cần)

↓

Render

↓

Wait Input

---

# 37. Module Contract

Mọi Module phải:

* Có Metadata
* Theo Schema
* Có Version
* Có Permission
* Có Dependency
* Validate thành công

Nếu không.

Runtime từ chối Load.

---

# 38. Minecraft Project

Minecraft chỉ là một Project.

```text
minecraft/

manifest.game.md

package.md

runtime.lock

core/

modules/

schemas/

assets/

cache/

logs/

saves/
```

Runtime không biết Minecraft.

Runtime chỉ biết Project Markdown.

---

# 39. Thiết kế mở

Runtime phải đủ tổng quát để chạy:

Minecraft

Terraria

Stardew Valley

Pokémon

Visual Novel

RPG

Survival

Strategy

Simulator

Chỉ bằng cách thay Project.

Không sửa Runtime.

Không sửa Prompt.

Không sửa AI.

---

# 40. Nguyên tắc cốt lõi

1. Runtime không chứa luật chơi.

2. Project là nguồn dữ liệu duy nhất.

3. Mọi dữ liệu đều có Schema.

4. Mọi thay đổi đều đi qua Event Bus.

5. Runtime luôn Lazy Load.

6. Save chỉ chứa State.

7. Runtime luôn Deterministic.

8. Runtime hỗ trợ Hot Reload.

9. Runtime luôn Validate trước khi Load.

10. Một Runtime có thể chạy mọi game nếu Project tuân thủ chuẩn MGR.
