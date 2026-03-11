# Gemini 图片生成 Skill

## 简介
使用 Google Gemini (gemini.google.com) 生成图片并自动下载到本地。

## 准备工作
1. 确保已登录 Gemini 账号
2. 确保浏览器可用
3. 创建图片保存目录：
```bash
mkdir -p ~/.openclaw/workspace/agents/output/images/
```

## 自动化生成流程

### 完整自动化脚本

```
1. browser open https://gemini.google.com

2. 点击 "🖼️ 制作图片" 按钮 (ref=制作图片)

3. 输入提示词并发送：
   browser act: type, ref: <输入框ref>, text: <英文提示词>
   browser act: press, key: Enter

4. 等待生成 (30-60秒)：
   sleep 30 或 exec sleep 30

5. 截图记录 (用于确认效果)：
   browser action: screenshot

6. 自动下载高清版 - 点击下载按钮：
   browser act: click, ref: <"下载完整尺寸的图片"按钮的ref>
   
   按钮 ref 通常是: e519, e659, e802, e1143 等 (每次生成后ref会变化)
   查找方法: 在 snapshot 中找到 "下载完整尺寸的图片" 对应的 ref

7. 等待下载完成 (5-10秒)

8. 将下载的图片移动到工作区：
   exec: mv ~/Downloads/*.png ~/.openclaw/workspace/agents/output/images/

9. 重复步骤 3-8 生成下一张
```

## 关键步骤详解

### 步骤1: 打开 Gemini
```python
browser action: open, url: https://gemini.google.com
```

### 步骤2: 进入图片生成模式
在页面找到 "🖼️ 制作图片" 按钮并点击

### 步骤3: 输入提示词
```
browser action: act, request: {"kind": "type", "ref": "e344", "text": "Your prompt here"}
browser action: act, request: {"key": "Enter", "kind": "press"}
```

### 步骤4: 等待生成
```python
# 等待 30-60 秒
exec command: "sleep 30"
```

### 步骤5: 截图确认
```python
browser action: screenshot
```

### 步骤6: 自动下载高清版 (关键！)

**重要**：每次生成后，下载按钮的 ref 会变化。需要从 snapshot 中动态获取。

从 snapshot 输出中找到类似这样的元素：
```
button "下载完整尺寸的图片" [ref=e519]:
  - img [ref=e522]: download
```

获取 ref 后点击：
```
browser action: act, request: {"kind": "click", "ref": "e519"}
```

### 步骤7: 移动文件到工作区
```bash
# 找到最新的下载文件并移动
mv ~/Downloads/*.png ~/.openclaw/workspace/agents/output/images/
```

**注意**：如果 exec 命令执行有问题，可以使用截图方式作为备选

## 批量生成技巧

### 动态获取下载按钮 Ref

每次生成图片后，从 snapshot 中查找：
```
button "下载完整尺寸的图片" [ref=XXX]:
```

然后用找到的 ref 替换下面的 XXX：
```
browser act: click, ref: XXX
```

### 批量生成循环

对于批量生成，建议：
1. 每生成一张就手动点击下载（或截图）
2. 记录生成进度
3. 可以在 Gemini 的对话历史中回顾所有生成的图片

## 故障排除

### 问题：下载按钮 ref 找不到
**解决方法**：
1. 运行 `browser action: snapshot` 获取最新页面状态
2. 在输出中搜索 "下载完整尺寸的图片"
3. 使用找到的 ref

### 问题：点击下载按钮不工作
**解决方法**：
1. 点击"复制图片"按钮
2. 用 osascript 读取剪贴板 PNG 数据：
```bash
osascript -e 'set pngData to the clipboard as «class PNGf»
do shell script "cat > /tmp/gemini_copy.png"
set f to open for access POSIX file "/tmp/gemini_copy.png" with write permission
write pngData to f
close access f'
mv /tmp/gemini_copy.png ~/.openclaw/workspace/agents/视觉Agent/output/
```

### 问题：生成失败
**解决方法**：
1. 简化提示词
2. 移除可能违规的词汇
3. 检查网络连接

## 示例：完整生成流程

```python
# 1. 打开 Gemini
browser action: open, url: https://gemini.google.com

# 2. 点击制作图片按钮 (需要先获取页面snapshot找ref)

# 3. 输入提示词
browser action: act, request: {"kind": "type", "ref": "e344", "text": "Ancient Chinese palace gate, worn and dilapidated, cinematic lighting, 8k"}
browser action: act, request: {"key": "Enter", "kind": "press"}

# 4. 等待生成
exec command: "sleep 35"

# 5. 截图记录
browser action: screenshot

# 6. 点击下载按钮 (需要从snapshot获取ref)
# 假设 ref 是 e519
browser action: act, request: {"kind": "click", "ref": "e519"}

# 7. 等待下载完成
exec command: "sleep 5"

# 8. 移动文件
exec command: "mv ~/Downloads/*.png ~/.openclaw/workspace/agents/output/images/"
```

## 提示词技巧

### 角色生成
- 指定年龄、面部特征、服装风格
- 强调情绪表达
- 使用 "cinematic lighting, 8k" 提高质量

### 场景生成
- 指定时间（morning/night/dusk）
- 指定色调（warm/cold）
- 添加氛围词（desolate/mysterious/magical）

### 风格建议
| 风格 | 关键词 |
|------|--------|
| 电影感 | cinematic lighting, dramatic composition |
| 写实 | photorealistic, 8k |
| 古风 | ancient Chinese, traditional |
| 油画感 | oil painting style |
| 水墨风 | Chinese ink painting style |

## 输出管理

生成完成后整理：
```
~/.openclaw/workspace/agents/output/images/
├── 场景1_镜头1.png
├── 场景1_镜头2.png
├── 场景2_镜头1.png
└── metadata.json  # 记录提示词和生成参数
```

## 总结

**核心流程**：
1. 打开 Gemini → 2. 制作图片 → 3. 输入提示词 → 4. 等待生成 → 5. 截图 → 6. 点击"复制图片"按钮 → 7. 用 osascript 保存 PNG

**下载关键**：
- 如果点击"下载按钮"不工作 → 使用"复制图片"按钮 + osascript 读取剪贴板 PNG

**完整下载命令**：
```bash
osascript -e 'set pngData to the clipboard as «class PNGf»
do shell script "cat > /tmp/gemini.png"
set f to open for access POSIX file "/tmp/gemini.png" with write permission
write pngData to f
close access f'
mv /tmp/gemini.png ~/.openclaw/workspace/agents/视觉Agent/output/
```
