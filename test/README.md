# 赛博朋克风格个人主页

一个采用深邃赛博朋克风格的单页面应用，展示技术项目和个人技能。

## 特色功能

### 🎨 视觉设计
- **赛博朋克配色方案**：深海蓝色主背景 + 电光蓝和明亮橙色强调色
- **粒子背景效果**：动态漂浮的数据点营造数字空间感
- **发光效果**：所有元素都带有轻微的霓虹发光效果
- **几何装饰**：旋转的三角形、菱形和立方体装饰元素

### 🧭 导航系统
- **智能导航栏**：半透明磨砂玻璃效果，滚动时自动隐藏/显示
- **平滑滚动**：点击导航项目平滑滚动到对应区域
- **移动端适配**：响应式设计，支持移动设备

### 🖼️ 照片轮播
- **多张照片展示**：支持多张项目照片轮播
- **多种控制方式**：鼠标点击、键盘箭头键、触摸滑动
- **自动播放**：每5秒自动切换到下一张
- **指示器**：底部圆点显示当前照片位置

### 💼 项目展示
- **响应式网格**：桌面3列、平板2列、手机1列
- **项目卡片**：包含截图、标题、技术标签、描述和按钮
- **滚动动画**：卡片依次从下方滑入显示
- **悬停效果**：鼠标悬停时卡片上浮并发光

### 🔧 技能矩阵
- **六边形设计**：蜂窝状排列的技能展示
- **技术图标**：使用Font Awesome图标库
- **交互效果**：悬停时六边形放大并发光

### 📱 社交媒体
- **图标链接**：GitHub、LinkedIn、Email、Twitter等
- **悬停动画**：图标上浮并变色效果
- **可访问性**：包含aria-label属性

## 技术实现

### 纯前端技术栈
- **HTML5**：语义化标签和现代HTML结构
- **CSS3**：Flexbox、Grid、动画、渐变、滤镜效果
- **JavaScript**：原生ES6+，无框架依赖
- **CDN资源**：Google Fonts、Font Awesome图标

### 性能优化
- **节流滚动事件**：使用requestAnimationFrame优化滚动性能
- **懒加载动画**：元素进入视口时才触发动画
- **CSS变量**：统一管理颜色和尺寸变量
- **媒体查询**：完整的响应式设计

### 可访问性支持
- **键盘导航**：支持Tab键和方向键导航
- **焦点指示器**：清晰的焦点样式
- **减少动效选项**：支持prefers-reduced-motion
- **语义化标签**：良好的HTML语义结构
- **ARIA标签**：为屏幕阅读器提供支持

## 使用方法

1. **直接打开**：双击`index.html`文件在浏览器中打开
2. **本地服务器**：使用任何本地服务器（如Live Server）运行
3. **自定义内容**：
   - 修改照片：替换轮播区域的图片URL
   - 更新项目：编辑项目卡片的内容和链接
   - 调整技能：修改技能六边形的内容
   - 更改联系信息：更新社交媒体链接

## 浏览器兼容性

- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ 移动端浏览器

## 自定义指南

### 修改配色方案
在CSS的`:root`变量中修改颜色值：
```css
:root {
    --primary-bg: #003366;      /* 主背景色 */
    --accent-blue: #00BFFF;     /* 电光蓝 */
    --accent-orange: #FF8C00;   /* 明亮橙 */
}
```

### 添加新项目
在项目网格中添加新的`.project-card`元素：
```html
<div class="project-card fade-in">
    <img src="your-image.jpg" alt="项目名称" class="project-image">
    <div class="project-content">
        <h3 class="project-title">项目名称</h3>
        <div class="project-tags">
            <span class="tag">技术标签</span>
        </div>
        <p class="project-description">项目描述</p>
        <div class="project-buttons">
            <a href="#" class="btn btn-primary">查看演示</a>
            <a href="#" class="btn btn-secondary">源代码</a>
        </div>
    </div>
</div>
```

### 添加新技能
在技能网格中添加新的六边形：
```html
<div class="skill-hexagon">
    <i class="fab fa-your-icon skill-icon"></i>
    <span class="skill-name">技能名称</span>
</div>
```

## 许可证

MIT License - 可自由使用和修改
