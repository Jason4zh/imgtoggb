# imgtoggb
imgtoggb 是一款基于浏览器的工具，能够通过上传包含数学几何题目的图片，自动识别题目内容并生成对应的 GeoGebra（GGB）文件，同时提供预设的几何示例快速生成功能，帮助用户高效创建几何图形可视化文件。

## 功能特性
### 核心功能
- **图片识别生成GGB**：上传包含数学几何题目的图片，自动识别题目文本并生成对应的 GGB 文件
- **多示例快速生成**：内置4类预设几何示例，一键生成对应 GGB 文件：
  - 示例1：基础滑块 + 二次函数
  - 示例2：函数 + 交点 + 点
  - 示例3：多边形 + 角度 + 文本
  - 示例4：全功能复杂综合示例

### 技术特性
- 基于 XML 构建标准 GeoGebra 文件结构
- 集成 OCR 识别（PaddleOCR）提取图片中的数学题目文本
- 结合大模型（DeepSeek-R1-Distill-Qwen-7B）生成几何图形构建逻辑
- 支持多种几何元素定义：点、线、圆、多边形、角度、向量、切线、角平分线等
- 自动验证生成代码的合法性，确保 GGB 文件格式正确
- 生成的 GGB 文件支持 GeoGebra 软件/网页端直接打开

## 快速开始
### 环境要求
- 现代浏览器（Chrome、Firefox、Edge 等）
- 网络连接（需加载外部 CDN 资源和调用 API）

### 使用步骤
1. 将项目文件（index.html）放入本地目录
2. 用浏览器打开 index.html 文件
3. 使用方式一：点击预设示例按钮（如“示例1：基础滑块+二次函数”），直接下载对应的 GGB 文件
4. 使用方式二：
   - 点击“选择文件”按钮，上传包含数学几何题目的图片
   - 点击“上传图片并生成GGB”按钮
   - 等待识别和生成完成，自动下载生成的 GGB 文件

## 技术架构
### 核心依赖
| 依赖项 | 用途 | 来源 |
|--------|------|------|
| JSZip | 压缩 XML 生成 GGB 文件 | jsDelivr CDN |
| FileSaver.js | 浏览器端文件下载 | jsDelivr CDN |
| PaddleOCR-VL-1.5 | 图片文字识别 | Silicon Flow API |
| DeepSeek-R1-Distill-Qwen-7B | 生成几何图形构建代码 | Silicon Flow API |

### 核心流程
1. **图片处理**：将上传的图片转换为 Base64 编码
2. **OCR 识别**：调用 PaddleOCR API 提取图片中的数学题目文本
3. **代码生成**：调用大模型 API，根据题目文本生成几何图形构建的 JS 函数调用代码
4. **代码验证**：验证生成的代码格式、参数合法性
5. **XML 构建**：执行代码生成标准的 GeoGebra XML 结构
6. **文件生成**：将 XML 压缩为 GGB 格式并触发浏览器下载

### 主要函数说明
| 函数名 | 功能 |
|--------|------|
| `start()`/`end()` | 构建 GGB XML 文件的头部和尾部结构 |
| `point()` | 定义几何点（支持自定义坐标、颜色） |
| `slider()` | 定义滑块控件（用于参数化图形） |
| `line()`/`line_elem()` | 定义直线（命令+元素属性） |
| `circle()`/`circle_elem()` | 定义圆形（命令+元素属性） |
| `polygon_cmd()`/`polygon()` | 定义多边形（命令+元素属性） |
| `angle_cmd()`/`angle()` | 定义角度（命令+元素属性） |
| `intersect()` | 计算几何图形交点 |
| `generateAndDownloadGGB()` | 将 XML 转换为 GGB 文件并下载 |
| `callPaddleOCR()` | 调用 OCR API 识别图片文本 |
| `callQwenLLM()` | 调用大模型 API 生成构建代码 |
| `validateCode()` | 验证生成代码的合法性 |

## 自定义扩展
### 新增几何示例
1. 在 HTML 中添加新的按钮：
   ```html
   <button onclick="generateExample5()">示例5：自定义几何图形</button>
   ```
2. 实现对应的生成函数：
   ```javascript
   function generateExample5() {
       const xmlStr = start() +
           // 自定义几何元素（如点、线、圆等）
           point("A", 0, 0) +
           point("B", 5, 0) +
           line("A", "B", "AB") +
           line_elem("AB") +
           end();
       generateAndDownloadGGB(xmlStr, "示例5_自定义几何图形");
   }
   ```

### 调整 API 配置
1. 修改 `SILICON_FLOW_API_KEY` 为自己的 API 密钥
2. 调整 API 请求参数（如 `temperature`、`max_tokens`）以优化生成效果：
   ```javascript
   const requestBody = {
       model: "deepseek-ai/DeepSeek-R1-Distill-Qwen-7B",
       messages: [...],
       temperature: 0.2, // 降低随机性，提高生成稳定性
       max_tokens: 4096
   };
   ```

### 扩展几何元素
可通过新增函数支持更多几何元素，例如：
```javascript
// 定义椭圆
function ellipse(label, cx, cy, rx, ry, r = 0, g = 103, b = 88) {
    return `<element type="conic" label="${label}">
        <show object="true" label="true"/>
        <objColor r="${r}" g="${g}" b="${b}" alpha="0"/>
        <layer val="0"/>
        <labelMode val="0"/>
        <fixed val="true"/>
        <lineStyle thickness="5" type="0" typeHidden="1" opacity="204"/>
        <eqnStyle style="user"/>
        <coords x="${cx}" y="${cy}" z="1"/>
        <ellipse rx="${rx}" ry="${ry}"/>
    </element>`;
}
```

## 注意事项
1. API 密钥：默认使用的 API 密钥仅用于示例，生产环境需替换为自己的 Silicon Flow API 密钥
2. 图片要求：建议上传清晰、无遮挡的数学几何题目图片，提高 OCR 识别准确率
3. 生成限制：复杂几何题目可能生成不完整，需根据实际需求调整生成的代码
4. 浏览器兼容性：部分老旧浏览器可能不支持 FileSaver.js 或 JSZip 的部分功能

## 常见问题
### Q1：生成的 GGB 文件无法打开？
A1：可能是生成的 XML 格式错误，可查看浏览器控制台的错误信息，检查代码验证环节的提示。

### Q2：图片识别结果不准确？
A2：确保图片清晰，题目文本无模糊/遮挡；可尝试调整 OCR API 的请求参数，或手动修改识别后的题目文本。

### Q3：生成的几何图形不符合题目要求？
A3：大模型生成的代码可能存在偏差，可手动调整生成的 JS 函数调用代码，或扩展预设示例覆盖更多场景。

## 许可证
本项目基于 MIT 许可证开源（注：使用时需遵守第三方 API 和 CDN 资源的使用条款）。