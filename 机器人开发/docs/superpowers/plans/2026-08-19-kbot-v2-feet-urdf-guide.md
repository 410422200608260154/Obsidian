# KBot V2 Feet URDF Beginner Guide Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a source-checked Chinese beginner guide, complete URDF connection diagram, and honest mentor-report summary for the local `kbot-v2-feet` model.

**Architecture:** Treat the checked-in URDF and JSON as the single source of truth for structure, limits, and actuator mapping. Verify facts first, reuse the same verified names and counts in both the diagram and Markdown guide, then run one cross-artifact audit so the guide, SVG, PNG, and source files remain consistent.

**Tech Stack:** Python 3.12 standard library (`xml.etree.ElementTree`, `json`, `math`, `pathlib`, `re`), Markdown, SVG/XML, PNG, PowerShell, Pillow for image inspection, and the `fireworks-tech-graph` skill for diagram production.

## Global Constraints

- Read model facts from `kbot/kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75/kbot-v2-feet/robot.urdf`, `metadata.json`, `robot.mjcf`, and `scene.mjcf`.
- Do not modify any URDF, MJCF, JSON, STL, or project source file.
- Deliver exactly one guide at `docs/kbot-v2-feet-urdf-beginner-guide.md` and one diagram in both `docs/figures/kbot-v2-feet-urdf-tree.svg` and `.png` formats.
- Write for a reader with no prior knowledge of URDF, radians, coordinate axes, kinematic trees, or PD control.
- Write all guide prose, table explanations, questions, and report text in Chinese; retain English only for source identifiers and paired terminology.
- Preserve every original joint name so the reader can search for it in the model files.
- Explain joint axes in each joint's local coordinate frame, not as fixed world directions.
- Keep raw radian limits and add programmatically checked degree conversions.
- Treat `effort`, `velocity`, motor ID, Kp, and Kd as model/configuration values; do not claim they are measured real-hardware capabilities.
- Describe inferred intent and engineering tradeoffs as inference, not repository fact.
- Do not claim that simulation, training, or real-hardware control has been run.
- Preserve all unrelated staged and working-tree changes; stage and commit only the exact files named by each task.

## File Structure

- Create `docs/kbot-v2-feet-urdf-beginner-guide.md`: the complete beginner lesson and final one-page mentor summary.
- Create `docs/figures/kbot-v2-feet-urdf-tree.svg`: editable, zoomable kinematic connection diagram.
- Create `docs/figures/kbot-v2-feet-urdf-tree.png`: rendered diagram embedded by the Markdown guide.
- Read only `docs/kbot-v2-feet-intent-research.md`: existing source-backed repository and mentor-intent context.
- Read only `docs/superpowers/specs/2026-08-19-kbot-v2-feet-urdf-guide-design.md`: approved scope and acceptance criteria.
- Read only the four model/configuration files listed in Global Constraints.

---

### Task 1: Establish the verified model baseline and guide frame

**Files:**
- Create: `docs/kbot-v2-feet-urdf-beginner-guide.md`
- Read: `docs/kbot-v2-feet-intent-research.md`
- Read: `kbot/kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75/kbot-v2-feet/robot.urdf`
- Read: `kbot/kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75/kbot-v2-feet/metadata.json`
- Read: `kbot/kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75/kbot-v2-feet/robot.mjcf`
- Read: `kbot/kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75/kbot-v2-feet/scene.mjcf`

**Interfaces:**
- Consumes: the four source files and the approved design specification.
- Produces: a guide frame with a verified source boundary and the canonical counts `23 links / 22 joints / 20 revolute / 2 fixed` for later tasks.

- [ ] **Step 1: Confirm the source files are the approved snapshot**

Run:

```powershell
$paths = @(
  'kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet\robot.urdf',
  'kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet\metadata.json',
  'kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet\robot.mjcf',
  'kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet\scene.mjcf'
)
foreach ($path in $paths) {
  $hash = Get-FileHash -Algorithm SHA256 -LiteralPath $path
  "$($hash.Hash)  $path"
}
```

Expected hashes, in the same order:

```text
BCE4CACEAB2A1271CD54C51F3B7133F4F43843BC87C53D5F364C63C077F1E10B
55FCD6F0A915F4E8C56485F02C69F8655E19D8B92FB48713E6090F7D1A8B6D52
C3D79C6CB7D621CC19C93C85F8CF9A52CA2F467715D67E73379A8F3626F88F09
25CEB0DD3846171D909F79EAD9CAD2BA9194B9B8E94A20C0AC12D4C934B0D17F
```

- [ ] **Step 2: Parse the URDF and verify its internal references**

Run:

```powershell
@'
import json
import xml.etree.ElementTree as ET
from pathlib import Path

base = Path(r"kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet")
root = ET.parse(base / "robot.urdf").getroot()
links = root.findall("link")
joints = root.findall("joint")
fixed = [j for j in joints if j.get("type") == "fixed"]
revolute = [j for j in joints if j.get("type") == "revolute"]
link_names = {link.get("name") for link in links}
bad_refs = []
for joint in joints:
    for role in ("parent", "child"):
        name = joint.find(role).get("link")
        if name not in link_names:
            bad_refs.append((joint.get("name"), role, name))
metadata = json.loads((base / "metadata.json").read_text(encoding="utf-8"))["joint_name_to_metadata"]
revolute_names = {joint.get("name") for joint in revolute}
print(f"links={len(links)} joints={len(joints)} revolute={len(revolute)} fixed={len(fixed)}")
print(f"bad_refs={bad_refs}")
print(f"urdf_only={sorted(revolute_names - set(metadata))}")
print(f"metadata_only={sorted(set(metadata) - revolute_names)}")
'@ | python -
```

Expected:

```text
links=23 joints=22 revolute=20 fixed=2
bad_refs=[]
urdf_only=[]
metadata_only=[]
```

- [ ] **Step 3: Inspect the evidence needed for the URDF/MJCF distinction**

Run:

```powershell
rg -n "<collision>|collision\.stl|type=\"box\"|<contact>|<pair|<actuator>|<sensor>|<include" -- `
  'kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet\robot.urdf' `
  'kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet\robot.mjcf' `
  'kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet\scene.mjcf'
```

Expected evidence: URDF collision entries occur on the two foot links; MJCF contains foot collision geometry, explicit floor contact pairs, actuators and sensors; `scene.mjcf` includes `robot.mjcf` and provides the environment.

- [ ] **Step 4: Create the guide frame with the evidence boundary and overview**

Create `docs/kbot-v2-feet-urdf-beginner-guide.md` with this initial structure and complete prose for the named sections:

```markdown
# KBot V2 Feet：从零读懂 URDF

> 适合对象：第一次接触机器人模型、URDF 和关节树的读者。
>
> 本文只完成模型阅读与文件核对，没有运行仿真、训练策略或控制真机。

## 先说结论

用三段短文说明：这是 K-Bot V2 的数字身体描述；当前文件定义 23 个 link、22 个 joint，其中 20 个可转动、2 个固定；本次学习目标是能沿父子关系读懂身体，而不是立即学习控制算法。

## 阅读依据与结论边界

列出 robot.urdf、metadata.json、robot.mjcf、scene.mjcf、meshes/ 的职责，并区分“文件事实”“工程解释”“导师意图推断”。

## 先认识五个基础概念

## KBot V2 Feet 总览

## 完整连接树

## 完整关节表

## 从一条腿学会读 URDF

## 从模型关节找到电机配置

## URDF、MJCF 和 feet 简化模型的关系

## 我现在能回答的五个问题

## 一页导师汇报摘要
```

- [ ] **Step 5: Verify the guide frame**

Run:

```powershell
rg -n "^# |^## |23 个 link|22 个 joint|20 个可转动|2 个固定|没有运行仿真" -- 'docs\kbot-v2-feet-urdf-beginner-guide.md'
git diff --check -- 'docs\kbot-v2-feet-urdf-beginner-guide.md'
```

Expected: all eleven `##` sections appear once, all four counts appear, the simulation disclaimer appears, and `git diff --check` emits no errors.

- [ ] **Step 6: Commit only the guide frame**

Run:

```powershell
git add -- 'docs/kbot-v2-feet-urdf-beginner-guide.md'
git commit --only -m "docs: start kbot v2 urdf beginner guide" -- 'docs/kbot-v2-feet-urdf-beginner-guide.md'
```

Expected: one commit containing only `docs/kbot-v2-feet-urdf-beginner-guide.md`; unrelated staged files remain staged.

---

### Task 2: Add fundamentals, every joint, limits, and actuator metadata

**Files:**
- Modify: `docs/kbot-v2-feet-urdf-beginner-guide.md`

**Interfaces:**
- Consumes: the verified 22-joint URDF set and the 20-key `joint_name_to_metadata` mapping from Task 1.
- Produces: complete concept explanations, a 22-row joint table, and a 20-row ID/Kp/Kd table used by the final audit.

- [ ] **Step 1: Generate the two canonical Markdown tables from source data**

Run this exact generator and retain its terminal output for the next edit:

```powershell
@'
import json
import math
import xml.etree.ElementTree as ET
from pathlib import Path

base = Path(r"kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet")
root = ET.parse(base / "robot.urdf").getroot()
metadata = json.loads((base / "metadata.json").read_text(encoding="utf-8"))["joint_name_to_metadata"]

labels = {
    "floating_base_joint": ("基座固定关节", "把模型根节点固定到躯干"),
    "imu_link": ("IMU 固定关节", "把 IMU 刚性固定在躯干上"),
    "right_shoulder_pitch_03": ("右肩俯仰", "手臂向前或向后摆"),
    "left_shoulder_pitch_03": ("左肩俯仰", "手臂向前或向后摆"),
    "right_shoulder_roll_03": ("右肩侧摆", "手臂向身体侧面抬起或放下"),
    "left_shoulder_roll_03": ("左肩侧摆", "手臂向身体侧面抬起或放下"),
    "right_shoulder_yaw_02": ("右肩旋转", "上臂绕自身方向旋转"),
    "left_shoulder_yaw_02": ("左肩旋转", "上臂绕自身方向旋转"),
    "right_elbow_02": ("右肘", "弯曲或伸直右臂"),
    "left_elbow_02": ("左肘", "弯曲或伸直左臂"),
    "right_wrist_02": ("右腕", "转动右手末端"),
    "left_wrist_02": ("左腕", "转动左手末端"),
    "right_hip_pitch_04": ("右髋俯仰", "右腿向前或向后摆"),
    "left_hip_pitch_04": ("左髋俯仰", "左腿向前或向后摆"),
    "right_hip_roll_03": ("右髋侧摆", "右腿向身体侧面摆"),
    "left_hip_roll_03": ("左髋侧摆", "左腿向身体侧面摆"),
    "right_hip_yaw_03": ("右髋旋转", "右大腿绕纵向旋转"),
    "left_hip_yaw_03": ("左髋旋转", "左大腿绕纵向旋转"),
    "right_knee_04": ("右膝", "弯曲或伸直右腿"),
    "left_knee_04": ("左膝", "弯曲或伸直左腿"),
    "right_ankle_02": ("右踝", "改变右脚相对小腿的角度"),
    "left_ankle_02": ("左踝", "改变左脚相对小腿的角度"),
}

joints = root.findall("joint")
assert set(labels) == {joint.get("name") for joint in joints}
print("| URDF 关节名 | 中文名称 | 类型 | parent → child | axis | 范围（弧度） | 范围（角度） | effort | velocity | 大致动作 |")
print("|---|---|---|---|---|---:|---:|---:|---:|---|")
for joint in joints:
    name = joint.get("name")
    kind = joint.get("type")
    parent = joint.find("parent").get("link")
    child = joint.find("child").get("link")
    label, action = labels[name]
    if kind == "fixed":
        axis = radians = degrees = effort = velocity = "—"
    else:
        axis = joint.find("axis").get("xyz")
        limit = joint.find("limit")
        lower = float(limit.get("lower"))
        upper = float(limit.get("upper"))
        radians = f"{lower:g} ～ {upper:g}"
        degrees = f"{math.degrees(lower):.1f}° ～ {math.degrees(upper):.1f}°"
        effort = limit.get("effort")
        velocity = limit.get("velocity")
    print(f"| `{name}` | {label} | `{kind}` | `{parent}` → `{child}` | `{axis}` | {radians} | {degrees} | {effort} | {velocity} | {action} |")

print("\n| 关节名 | 电机 ID | Kp | Kd |")
print("|---|---:|---:|---:|")
for name, values in sorted(metadata.items(), key=lambda item: item[1]["id"]):
    print(f"| `{name}` | {values['id']} | {values['kp']} | {values['kd']} |")
'@ | python -
```

Expected: the first table has 22 data rows; the second has 20 data rows; the generator exits without an assertion error.

- [ ] **Step 2: Write the five-concept lesson and model overview**

Under `## 先认识五个基础概念`, explain these exact ideas in order:

1. `robot` is the complete named model container.
2. `link` is one rigid body; use torso, shin, and foot as examples.
3. `joint` connects exactly one parent link to one child link and defines permitted relative motion.
4. `parent` is upstream and `child` is downstream; moving a parent-side joint carries all descendants.
5. `origin`, `axis`, and `limit` answer where the joint is, which local axis it rotates around, and how far/fast/strong the model allows it to move.

Add a minimal annotated XML example copied from one actual revolute joint, followed by a line-by-line plain-language explanation. Under `## KBot V2 Feet 总览`, state the verified counts, distinguish `fixed` from `revolute`, and group the 20 controllable joints as 5 per arm and 5 per leg.

- [ ] **Step 3: Insert the complete joint and actuator tables**

Paste the generated 22-row table under `## 完整关节表`. Before the table, state that `axis` is expressed in the joint's local frame and that degree values are readability conversions. After the table, explain `effort` and `velocity` as limits stored in this model, without equating them to measured motor ratings.

Paste the generated 20-row metadata table under `## 从模型关节找到电机配置`. Explain:

- ID is the configured actuator address associated with the joint name.
- Kp increases correction toward a target but excessive Kp may make response aggressive.
- Kd damps rapid change and oscillation but excessive Kd may make response sluggish.
- `metadata.json` also gives a control frequency of 50 Hz.
- These values alone are not a complete or safe real-robot control procedure.

- [ ] **Step 4: Verify table coverage and conversions**

Run:

```powershell
@'
import json
import math
import re
import xml.etree.ElementTree as ET
from pathlib import Path

base = Path(r"kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet")
guide = Path(r"docs\kbot-v2-feet-urdf-beginner-guide.md").read_text(encoding="utf-8")
root = ET.parse(base / "robot.urdf").getroot()
metadata = json.loads((base / "metadata.json").read_text(encoding="utf-8"))["joint_name_to_metadata"]
for joint in root.findall("joint"):
    assert f"`{joint.get('name')}`" in guide, joint.get("name")
    if joint.get("type") == "revolute":
        limit = joint.find("limit")
        for raw in (limit.get("lower"), limit.get("upper")):
            converted = f"{math.degrees(float(raw)):.1f}°"
            assert converted in guide, (joint.get("name"), converted)
for name, values in metadata.items():
    pattern = rf"\| `{re.escape(name)}` \| {values['id']} \| {re.escape(values['kp'])} \| {re.escape(values['kd'])} \|"
    assert re.search(pattern, guide), name
assert "50 Hz" in guide
print("PASS: 22 joints, all degree endpoints, 20 actuator mappings, and 50 Hz are present")
'@ | python -
```

Expected:

```text
PASS: 22 joints, all degree endpoints, 20 actuator mappings, and 50 Hz are present
```

- [ ] **Step 5: Commit only the expanded guide**

Run:

```powershell
git add -- 'docs/kbot-v2-feet-urdf-beginner-guide.md'
git commit --only -m "docs: explain kbot v2 joints and actuators" -- 'docs/kbot-v2-feet-urdf-beginner-guide.md'
```

Expected: one commit containing only the guide.

---

### Task 3: Produce and visually verify the complete connection diagram

**Files:**
- Create: `docs/figures/kbot-v2-feet-urdf-tree.svg`
- Create: `docs/figures/kbot-v2-feet-urdf-tree.png`

**Interfaces:**
- Consumes: all 23 link names, all 22 joint names, joint types, and parent/child relationships verified in Tasks 1–2.
- Produces: an SVG/PNG pair with identical content for embedding in Task 4.

- [ ] **Step 1: Invoke the required diagram workflow**

Read and follow the `fireworks-tech-graph` skill, including its required flat-icon style reference. Use a 2200 × 1600 landscape canvas, a light background, `Microsoft YaHei`/`Noto Sans CJK SC` fallbacks, rounded cards, and high-contrast connectors. The diagram is a relationship tree, not a robot illustration.

- [ ] **Step 2: Generate SVG and PNG from this exact content brief**

The diagram title is `KBot V2 Feet URDF 连接树（23 links / 22 joints）`. Put `floating_base_link` at the top, then the fixed `floating_base_joint` edge, then `KB_B_102B_TORSO_BOTTOM` as the central torso node. From the torso, draw five branches:

```text
IMU: imu_link [fixed] → imu

Right arm:
right_shoulder_pitch_03 → YOKE_STOP_INNER
right_shoulder_roll_03 → RS03_5
right_shoulder_yaw_02 → R_Bicep_Lower_Drive
right_elbow_02 → R_Forearm_Upper_Structural
right_wrist_02 → KB_C_501X_Bayonet_Adapter_Hard_Stop

Left arm:
left_shoulder_pitch_03 → YOKE_STOP_INNER_2
left_shoulder_roll_03 → RS03_6
left_shoulder_yaw_02 → L_Bicep_Lower_Drive
left_elbow_02 → L_Forearm_Upper_Drive
left_wrist_02 → KB_C_501X_Bayonet_Adapter_Hard_Stop_2

Right leg:
right_hip_pitch_04 → KB_D_102R_R_Hip_Yoke_Drive
right_hip_roll_03 → RS03_3
right_hip_yaw_03 → KB_D_301R_R_Femur_Lower_Drive
right_knee_04 → KB_D_401R_R_Shin_Drive
right_ankle_02 → KB_D_501R_R_LEG_FOOT

Left leg:
left_hip_pitch_04 → KB_D_102L_L_Hip_Yoke_Drive
left_hip_roll_03 → RS03_4
left_hip_yaw_03 → KB_D_301L_L_Femur_Lower_Drive
left_knee_04 → KB_D_402L_L_Shin_Idle
left_ankle_02 → KB_D_501L_L_LEG_FOOT
```

Use blue for right-side branches, orange for left-side branches, neutral gray for root/torso/IMU, solid arrows for revolute joints, and dashed arrows for fixed joints. Every edge label must preserve the exact original joint name. Add a legend defining link, revolute joint, and fixed joint.

- [ ] **Step 3: Validate the generated files mechanically**

Run:

```powershell
@'
import xml.etree.ElementTree as ET
from pathlib import Path
from PIL import Image

svg = Path(r"docs\figures\kbot-v2-feet-urdf-tree.svg")
png = Path(r"docs\figures\kbot-v2-feet-urdf-tree.png")
root = ET.parse(svg).getroot()
assert root.tag.endswith("svg")
text = svg.read_text(encoding="utf-8")
assert "KBot V2 Feet URDF 连接树" in text
urdf_root = ET.parse(Path(r"kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet\robot.urdf")).getroot()
for joint in urdf_root.findall("joint"):
    assert joint.get("name") in text, joint.get("name")
with Image.open(png) as image:
    assert image.format == "PNG"
    assert image.width >= 1600 and image.height >= 1100
    print(f"PASS: SVG parsed; PNG={image.width}x{image.height}")
'@ | python -
```

Expected: `PASS: SVG parsed; PNG=` followed by dimensions at least 1600 × 1100.

- [ ] **Step 4: Perform visual self-review**

Open `docs/figures/kbot-v2-feet-urdf-tree.png` with the image viewing tool. Confirm all five branches are visible, no joint or link label is clipped, arrow direction is unambiguous, right/left colors are distinguishable, dashed fixed edges are visible, and the legend matches the drawing. If any item fails, adjust the SVG source, regenerate the PNG, and repeat both mechanical and visual checks.

- [ ] **Step 5: Commit only the diagram pair**

Run:

```powershell
git add -- 'docs/figures/kbot-v2-feet-urdf-tree.svg' 'docs/figures/kbot-v2-feet-urdf-tree.png'
git commit --only -m "docs: add kbot v2 urdf connection diagram" -- `
  'docs/figures/kbot-v2-feet-urdf-tree.svg' `
  'docs/figures/kbot-v2-feet-urdf-tree.png'
```

Expected: one commit containing only the SVG and PNG.

---

### Task 4: Complete the learning path and mentor-report summary

**Files:**
- Modify: `docs/kbot-v2-feet-urdf-beginner-guide.md`
- Read: `docs/figures/kbot-v2-feet-urdf-tree.svg`
- Read: `docs/figures/kbot-v2-feet-urdf-tree.png`
- Read: `docs/kbot-v2-feet-intent-research.md`

**Interfaces:**
- Consumes: the diagram pair, joint tables, source evidence, and existing intent research.
- Produces: the final guide with a right-leg walkthrough, URDF/MJCF comparison, five self-check questions, and a copy-ready mentor summary.

- [ ] **Step 1: Embed the diagram and teach the complete connection tree**

Under `## 完整连接树`, add:

```markdown
![KBot V2 Feet URDF 完整连接树](figures/kbot-v2-feet-urdf-tree.png)

[打开 SVG 原图放大查看](figures/kbot-v2-feet-urdf-tree.svg)
```

Explain that a tree starts from one root, each joint edge connects a parent link to a child link, and rotating an upstream joint moves the entire descendant branch. Point out the four symmetric limb chains and the fixed IMU branch.

- [ ] **Step 2: Write the right-leg walkthrough**

Under `## 从一条腿学会读 URDF`, walk through this exact chain:

```text
KB_B_102B_TORSO_BOTTOM
→ right_hip_pitch_04
→ KB_D_102R_R_Hip_Yoke_Drive
→ right_hip_roll_03
→ RS03_3
→ right_hip_yaw_03
→ KB_D_301R_R_Femur_Lower_Drive
→ right_knee_04
→ KB_D_401R_R_Shin_Drive
→ right_ankle_02
→ KB_D_501R_R_LEG_FOOT
```

For each of the five joints, connect the name to its approximate everyday motion. Explain that the axis vector belongs to the joint frame established by `origin`; therefore several joints can all show a Z-axis vector while producing visually different motions. Include one worked limit conversion using an actual joint value and `degree = radian × 180 / π`.

- [ ] **Step 3: Explain URDF, MJCF, scene, meshes, and the feet simplification**

Under `## URDF、MJCF 和 feet 简化模型的关系`, include a five-row comparison:

| Item | Required explanation |
|---|---|
| `robot.urdf` | 通用机器人结构、惯性数据、可视几何、关节轴/限位和足部碰撞网格 |
| `robot.mjcf` | MuJoCo 刚体树、物理默认值、足部碰撞盒、执行器、传感器和显式接触对 |
| `scene.mjcf` | 引入机器人，并提供灯光、材质、地形或地面环境 |
| `meshes/` | 为可视外形和部分碰撞项提供 STL 形状；网格本身不定义控制逻辑 |
| `metadata.json` | 关节名到 ID/Kp/Kd 的映射，以及 50 Hz 控制频率 |

State the verified fact that URDF collision tags are limited to the two foot links in this snapshot and MJCF uses simplified foot collision geometry with explicit foot-floor contacts. State separately, as an engineering inference, that this can focus contact computation on support behavior but does not model all body collisions as faithfully as a full-collision model.

- [ ] **Step 4: Add five self-check questions with answers**

Use these exact questions, each immediately followed by a short beginner answer:

1. link 和 joint 有什么区别？
2. 从躯干到右脚依次经过哪五个关节？
3. `axis`、`lower` 和 `upper` 分别告诉我们什么，为什么 `axis` 不是固定的世界坐标方向？
4. `metadata.json` 如何把 URDF 关节名与电机配置联系起来？
5. URDF、`robot.mjcf` 和 `scene.mjcf` 分别负责什么？

- [ ] **Step 5: Add the one-page mentor report**

Under `## 一页导师汇报摘要`, use four subsections: `已完成`, `当前理解`, `尚未验证`, and `建议下一步`. The report must say:

- Read and cross-checked `robot.urdf`, `metadata.json`, `robot.mjcf`, and `scene.mjcf`.
- Confirmed 23 links, 22 joints, 20 controllable revolute joints, 2 fixed joints, four 5-joint limb chains, and a 20-entry actuator mapping.
- Understood the feet-focused collision simplification at a file-reading level.
- Has not yet loaded the model in a simulator, observed joint motion, or tested limits.
- Recommends next loading `scene.mjcf` in MuJoCo, moving the five right-leg joints one at a time, and comparing observed motion with the table before any training or real-hardware work.

End with a concise copy-ready paragraph addressed to the mentor. Do not claim completion of simulation.

- [ ] **Step 6: Verify final content and links**

Run:

```powershell
$guide = 'docs\kbot-v2-feet-urdf-beginner-guide.md'
rg -n "^## |^### 已完成|^### 当前理解|^### 尚未验证|^### 建议下一步|right_hip_pitch_04|axis.*局部|robot\.mjcf|scene\.mjcf|尚未.*仿真|没有运行仿真" -- $guide
Test-Path -LiteralPath 'docs\figures\kbot-v2-feet-urdf-tree.png'
Test-Path -LiteralPath 'docs\figures\kbot-v2-feet-urdf-tree.svg'
git diff --check -- $guide
```

Expected: all required headings and concepts are found, both `Test-Path` commands print `True`, and `git diff --check` emits no errors.

- [ ] **Step 7: Commit only the completed guide**

Run:

```powershell
git add -- 'docs/kbot-v2-feet-urdf-beginner-guide.md'
git commit --only -m "docs: complete kbot v2 urdf learning guide" -- 'docs/kbot-v2-feet-urdf-beginner-guide.md'
```

Expected: one commit containing only the guide.

---

### Task 5: Run cross-artifact acceptance checks

**Files:**
- Verify: `docs/kbot-v2-feet-urdf-beginner-guide.md`
- Verify: `docs/figures/kbot-v2-feet-urdf-tree.svg`
- Verify: `docs/figures/kbot-v2-feet-urdf-tree.png`
- Verify unchanged: the four model/configuration source files.

**Interfaces:**
- Consumes: all outputs from Tasks 1–4 and the approved design acceptance criteria.
- Produces: terminal evidence that source integrity, model mappings, guide coverage, links, XML, and image rendering all pass.

- [ ] **Step 1: Run the complete automated audit**

Run:

```powershell
@'
import hashlib
import json
import math
import re
import xml.etree.ElementTree as ET
from pathlib import Path
from PIL import Image

base = Path(r"kbot\kscale-assets-4aa9ff9118eb479411b276b549732c8daaea4b75\kbot-v2-feet")
guide_path = Path(r"docs\kbot-v2-feet-urdf-beginner-guide.md")
svg_path = Path(r"docs\figures\kbot-v2-feet-urdf-tree.svg")
png_path = Path(r"docs\figures\kbot-v2-feet-urdf-tree.png")

expected_hashes = {
    "robot.urdf": "BCE4CACEAB2A1271CD54C51F3B7133F4F43843BC87C53D5F364C63C077F1E10B",
    "metadata.json": "55FCD6F0A915F4E8C56485F02C69F8655E19D8B92FB48713E6090F7D1A8B6D52",
    "robot.mjcf": "C3D79C6CB7D621CC19C93C85F8CF9A52CA2F467715D67E73379A8F3626F88F09",
    "scene.mjcf": "25CEB0DD3846171D909F79EAD9CAD2BA9194B9B8E94A20C0AC12D4C934B0D17F",
}
for name, expected in expected_hashes.items():
    actual = hashlib.sha256((base / name).read_bytes()).hexdigest().upper()
    assert actual == expected, (name, actual)
print("PASS: source hashes unchanged")

root = ET.parse(base / "robot.urdf").getroot()
links = root.findall("link")
joints = root.findall("joint")
revolute = [joint for joint in joints if joint.get("type") == "revolute"]
fixed = [joint for joint in joints if joint.get("type") == "fixed"]
assert (len(links), len(joints), len(revolute), len(fixed)) == (23, 22, 20, 2)
link_names = {link.get("name") for link in links}
for joint in joints:
    assert joint.find("parent").get("link") in link_names
    assert joint.find("child").get("link") in link_names
metadata = json.loads((base / "metadata.json").read_text(encoding="utf-8"))["joint_name_to_metadata"]
assert {joint.get("name") for joint in revolute} == set(metadata)
print("PASS: 23/22/20/2 counts, references, and 20-name metadata mapping")

guide = guide_path.read_text(encoding="utf-8")
for joint in joints:
    assert f"`{joint.get('name')}`" in guide, joint.get("name")
    if joint.get("type") == "revolute":
        limit = joint.find("limit")
        for raw in (limit.get("lower"), limit.get("upper")):
            assert f"{math.degrees(float(raw)):.1f}°" in guide
for name, values in metadata.items():
    row = rf"\| `{re.escape(name)}` \| {values['id']} \| {re.escape(values['kp'])} \| {re.escape(values['kd'])} \|"
    assert re.search(row, guide), name
required_headings = [
    "## 先认识五个基础概念",
    "## KBot V2 Feet 总览",
    "## 完整连接树",
    "## 完整关节表",
    "## 从一条腿学会读 URDF",
    "## 从模型关节找到电机配置",
    "## URDF、MJCF 和 feet 简化模型的关系",
    "## 我现在能回答的五个问题",
    "## 一页导师汇报摘要",
]
for heading in required_headings:
    assert guide.count(heading) == 1, heading
assert "没有运行仿真" in guide or "尚未" in guide and "仿真" in guide
print("PASS: guide covers every joint, conversion, actuator, section, and disclaimer")

svg_root = ET.parse(svg_path).getroot()
assert svg_root.tag.endswith("svg")
svg_text = svg_path.read_text(encoding="utf-8")
for joint in joints:
    assert joint.get("name") in svg_text, joint.get("name")
with Image.open(png_path) as image:
    assert image.format == "PNG"
    assert image.width >= 1600 and image.height >= 1100
    image.verify()
print("PASS: SVG contains all 22 joint names and PNG is valid")

for target in ("figures/kbot-v2-feet-urdf-tree.png", "figures/kbot-v2-feet-urdf-tree.svg"):
    assert f"]({target})" in guide
    assert (guide_path.parent / target).exists()
print("PASS: Markdown diagram links resolve")
'@ | python -
```

Expected output is five `PASS:` lines and no traceback.

- [ ] **Step 2: Re-run the visual acceptance check**

Open `docs/figures/kbot-v2-feet-urdf-tree.png` with the image viewing tool at full size. Check: title, 23 link nodes, 22 readable joint labels, no clipping, correct arrow flow, distinct left/right colors, visible fixed-joint styling, and a legible legend. Correct and regenerate both diagram formats if one check fails, then rerun Task 5 Step 1.

- [ ] **Step 3: Check repository scope and formatting**

Run:

```powershell
git diff --check -- `
  'docs/kbot-v2-feet-urdf-beginner-guide.md' `
  'docs/figures/kbot-v2-feet-urdf-tree.svg'
git status --short -- `
  'docs/kbot-v2-feet-urdf-beginner-guide.md' `
  'docs/figures/kbot-v2-feet-urdf-tree.svg' `
  'docs/figures/kbot-v2-feet-urdf-tree.png'
```

Expected: both commands emit no output after the task commits. Do not alter or unstage unrelated parent-repository changes.

- [ ] **Step 4: Commit only acceptance corrections when the checks required edits**

If Task 5 changed an artifact, run:

```powershell
git add -- `
  'docs/kbot-v2-feet-urdf-beginner-guide.md' `
  'docs/figures/kbot-v2-feet-urdf-tree.svg' `
  'docs/figures/kbot-v2-feet-urdf-tree.png'
git commit --only -m "docs: fix kbot v2 guide acceptance issues" -- `
  'docs/kbot-v2-feet-urdf-beginner-guide.md' `
  'docs/figures/kbot-v2-feet-urdf-tree.svg' `
  'docs/figures/kbot-v2-feet-urdf-tree.png'
```

If Task 5 made no edits, do not create an empty commit. The completion report must cite the five passing audit lines and mention that the four model source hashes stayed unchanged.
