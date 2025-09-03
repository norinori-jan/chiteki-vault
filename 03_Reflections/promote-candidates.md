## 昇格候補一覧（Dataview）

```dataview
table file.name as "候補ノート", tags, status
from "03_Reflections"
where contains(tags, "問い") or contains(tags, "抽象") or contains(tags, "概念")