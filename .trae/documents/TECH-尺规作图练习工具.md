## 1. 架构设计

```mermaid
flowchart TD
    subgraph "单文件应用 (index.html)"
        A["HTML结构层"] --> B["DOM元素：画布、工具栏、题目栏、状态栏"]
        C["CSS样式层"] --> D["内联样式：布局、主题、动画"]
        E["JavaScript逻辑层"] --> F["状态管理：点、线、圆、历史记录"]
        E --> G["工具逻辑：点/直尺/圆规操作"]
        E --> H["验证逻辑：几何图形验证算法"]
        E --> I["导出逻辑：Canvas转PNG"]
    end
    
    J["Canvas API"] <--> E
    K["浏览器本地存储（可选）"] <--> E
```

## 2. 技术说明
- **前端技术栈**：纯原生 HTML5 + CSS3 + JavaScript (ES6+)，无任何外部库
- **图形渲染**：HTML5 Canvas 2D API
- **状态管理**：纯内存对象存储，支持撤销操作的历史栈
- **构建工具**：无需构建工具，直接打开 `index.html` 即可运行
- **包管理**：无

## 3. 文件结构

| 文件 | 说明 |
|------|------|
| `index.html` | 唯一入口文件，包含 HTML 结构、内联 CSS、内联 JavaScript |

**内部结构划分**：
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>尺规作图练习工具</title>
    <style>
        /* 所有样式 */
    </style>
</head>
<body>
    <!-- 所有DOM元素 -->
    <div id="app">
        <div id="toolbar">...</div>
        <div id="sidebar">...</div>
        <canvas id="canvas"></canvas>
        <div id="statusbar">...</div>
    </div>
    <script>
        // 所有JavaScript逻辑
    </script>
</body>
</html>
```

## 4. 核心数据模型

### 4.1 几何元素类型定义
```javascript
// 点
{
    id: string,      // 唯一标识
    type: 'point',
    x: number,       // x坐标
    y: number,       // y坐标
    label: string    // A/B/C/...
}

// 直线（由两点确定，可无限延伸）
{
    id: string,
    type: 'line',
    point1Id: string,  // 起点ID
    point2Id: string   // 终点ID
}

// 圆（由圆心和半径确定）
{
    id: string,
    type: 'circle',
    centerId: string,     // 圆心ID
    radiusPoint1Id: string,  // 半径点1
    radiusPoint2Id: string   // 半径点2
}
```

### 4.2 状态管理
```javascript
const state = {
    points: [],           // 所有点
    lines: [],            // 所有直线
    circles: [],          // 所有圆
    history: [],          // 操作历史（用于撤销）
    currentTool: 'point', // 当前工具：point/ruler/compass
    selectedPoints: [],   // 当前选中的点（用于连线/画圆）
    currentProblem: null, // 当前题目
    pointCounter: 0       // 点字母计数器
};
```

## 5. 核心算法

### 5.1 几何计算函数
```javascript
// 计算两点距离
function distance(p1, p2) {
    return Math.sqrt((p2.x - p1.x) ** 2 + (p2.y - p1.y) ** 2);
}

// 判断点是否在直线上（容差范围内）
function isPointOnLine(point, line, tolerance = 5) { ... }

// 判断点是否在圆上（容差范围内）
function isPointOnCircle(point, circle, tolerance = 5) { ... }

// 计算直线斜率
function lineSlope(line) { ... }

// 判断两线是否垂直
function areLinesPerpendicular(line1, line2) { ... }

// 判断两线是否平行
function areLinesParallel(line1, line2) { ... }

// 计算点到直线距离
function pointToLineDistance(point, line) { ... }

// 计算两点中点
function midpoint(p1, p2) { ... }
```

### 5.2 验证算法（每题对应一个验证函数）
```javascript
// 1. 验证垂直平分线
function validatePerpendicularBisector(problem, state) { ... }

// 2. 验证角平分线
function validateAngleBisector(problem, state) { ... }

// 3. 验证垂线
function validatePerpendicular(problem, state) { ... }

// 4. 验证平行线
function validateParallel(problem, state) { ... }

// 5. 验证正三角形
function validateEquilateralTriangle(problem, state) { ... }
```

## 6. 工具交互流程

### 6.1 点工具
- 点击画布空白处 → 添加新点 → 自动分配字母标签 → 存入历史栈

### 6.2 直尺工具
- 第一次点击 → 选中第一个点（高亮显示）
- 第二次点击 → 选中第二个点 → 绘制直线 → 存入历史栈 → 清除选中状态

### 6.3 圆规工具
- 第一次点击 → 选中圆心（高亮显示）
- 第二次点击 → 选中半径起点
- 第三次点击 → 选中半径终点 → 绘制圆 → 存入历史栈 → 清除选中状态

### 6.4 撤销操作
- 从 history 栈弹出最后一步 → 恢复到操作前的状态 → 重绘画布

## 7. 题目数据

```javascript
const problems = [
    {
        id: 1,
        name: '平分线段',
        description: '作线段AB的垂直平分线',
        initialPoints: [
            { x: 200, y: 300, label: 'A' },
            { x: 600, y: 300, label: 'B' }
        ],
        initialLines: [...],
        validate: validatePerpendicularBisector
    },
    // ... 其他4道题
];
```

## 8. 导出功能
```javascript
function exportPNG() {
    const link = document.createElement('a');
    link.download = 'geometry-construction.png';
    link.href = canvas.toDataURL('image/png');
    link.click();
}
```
