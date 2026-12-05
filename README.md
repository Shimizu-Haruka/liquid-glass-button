# Liquid Glass Button

> A lightweight Liquid Glass UI experiment with interactive WebGL backgrounds.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-r160-black?style=flat-square&logo=three.js)
![WebGL](https://img.shields.io/badge/WebGL-990000?style=flat-square&logo=webgl)

## 项目简介 · Overview

Liquid Glass Button 是一个基于原生 Web 技术实现的液态玻璃风格 UI 实验项目。

项目结合 CSS 背景模糊、SVG 位移滤镜与 WebGL 实时渲染，模拟玻璃材质的透明、折射、高光与空间层次感，并通过弹性动画和动态粒子背景构建具有沉浸感的交互界面。

无需前端框架，无需复杂的构建流程，适用于现代 Web 界面设计、个人网站及交互视觉实验。

## 功能特性 · Features

- **Liquid Glass**：多层玻璃材质渲染，模拟透明、折射与边缘高光。
- **Elastic Animation**：基于 cubic-bezier 曲线的弹性悬停动画与点击反馈。
- **Segmented Control**：支持带有平滑滑块动画的双状态切换组件。
- **Glass Input**：具有半透明玻璃效果的多行文本输入框。
- **Particle System**：基于 Three.js 的 1800 个动态彩色粒子。
- **GLSL Shader**：自定义顶点着色器与片元着色器，实现柔和的粒子光效。
- **Interactive Background**：支持鼠标视差、三维几何体旋转及窗口尺寸适配。
- **Lightweight Architecture**：无需 npm 安装或打包构建，使用原生 HTML、CSS 和 JavaScript 实现。

## 技术栈 · Tech Stack

| 技术 | 用途 |
| --- | --- |
| HTML5 | 页面结构与组件组织 |
| CSS3 | 玻璃材质、布局及交互动画 |
| JavaScript | 交互逻辑与动画控制 |
| SVG Filter | 噪声生成与玻璃扭曲 |
| Three.js r160 | 三维场景及粒子系统 |
| WebGL / GLSL | GPU 实时渲染与自定义着色器 |

## 实现原理 · Implementation

### 1. 多层玻璃结构

液态玻璃组件采用四层叠加结构，将材质效果与内容显示分离。

```text
┌──────────────────────────────────┐
│  Layer 3 · Text                  │
│  文本与前景内容                   │
├──────────────────────────────────┤
│  Layer 2 · Shine                 │
│  边缘高光与内阴影                 │
├──────────────────────────────────┤
│  Layer 1 · Tint                  │
│  半透明色彩覆盖                   │
├──────────────────────────────────┤
│  Layer 0 · Effect                │
│  背景模糊与位移扭曲               │
└──────────────────────────────────┘
              Background
```

通过不同层级的透明度、滤镜与阴影组合，实现具有空间层次感的玻璃视觉效果。

### 2. SVG 光学扭曲

使用 SVG Filter 模拟玻璃材质产生的视觉变形。

主要滤镜包括：

- `feTurbulence`：生成程序化噪声。
- `feGaussianBlur`：平滑噪声位移图。
- `feDisplacementMap`：实现图像位移与扭曲效果。

结合 CSS `backdrop-filter`，使组件与动态背景形成视觉上的融合。

### 3. 动态粒子系统

使用 Three.js 构建独立的三维背景场景，包括：

- 1800 个随机分布的彩色粒子。
- 基于 BufferGeometry 的粒子数据管理。
- 基于 ShaderMaterial 的自定义粒子渲染。
- Additive Blending 加法混合光效。
- 持续旋转的 Torus Knot 三维线框模型。
- 基于鼠标位置的平滑摄像机视差效果。

通过 `requestAnimationFrame` 驱动实时动画，并限制设备像素比以控制渲染开销。

### 4. 交互动画

使用自定义贝塞尔曲线实现具有弹性感的组件过渡：

```css
transition: all 0.4s cubic-bezier(
    0.175, 0.885, 0.32, 2.2
);
```

结合悬停尺寸变化、点击缩放与透明度调整，增强界面的动态反馈。

## 快速开始 · Getting Started

### 克隆仓库

```bash
git clone https://github.com/Shimizu-Haruka/liquid-glass-button.git
cd liquid-glass-button
```

### 本地运行

直接使用现代浏览器打开 `buttons.html`。

也可以通过 Python 启动本地 HTTP 服务：

```bash
python -m http.server 8080
```

随后访问：

```text
http://localhost:8080/buttons.html
```

如果使用 VS Code，也可以通过 Live Server 扩展预览页面。

> Three.js 通过 CDN 加载，因此完整运行动态背景需要网络连接。

## 项目结构 · Project Structure

```text
liquid-glass-button/
├── buttons.html    # 完整演示页面、SVG 滤镜及 WebGL 渲染逻辑
├── styles.css      # 独立玻璃样式及扩展组件样式
└── README.md       # 项目说明文档
```

当前演示页面的样式与 JavaScript 直接集成在 `buttons.html` 中，`styles.css` 作为独立的样式参考。

## 组件复用 · Usage

可以通过以下 HTML 结构构建基础玻璃按钮：

```html
<div class="liquidGlass-wrapper action-btn">
    <div class="liquidGlass-effect"></div>
    <div class="liquidGlass-tint"></div>
    <div class="liquidGlass-shine"></div>
    <div class="liquidGlass-text">
        Button
    </div>
</div>
```

将对应 CSS 样式及 `glass-distortion` SVG 滤镜复制到目标页面，即可进一步修改和集成。

### 自定义参数

| 参数 | 作用 |
| --- | --- |
| `backdrop-filter` | 背景模糊程度 |
| `border-radius` | 组件圆角 |
| `background` | 玻璃色彩及透明度 |
| `box-shadow` | 边缘高光及阴影 |
| `feDisplacementMap.scale` | 扭曲效果强度 |
| `bgParticleCount` | 背景粒子数量 |
| `palette` | 粒子颜色配置 |

## 浏览器兼容性 · Compatibility

建议使用较新版本的 Chrome、Edge 或其他支持 WebGL 的现代浏览器。

由于不同浏览器对 SVG Filter 与 `backdrop-filter` 的组合支持存在差异，玻璃折射效果可能有所不同。

## 开发计划 · Roadmap

- [x] 基础液态玻璃按钮
- [x] 多层玻璃材质效果
- [x] 弹性悬停及点击动画
- [x] 滑动状态切换组件
- [x] 玻璃文本输入框
- [x] WebGL 动态粒子背景
- [ ] 组件模块化与样式解耦
- [ ] 移动端交互适配
- [ ] 无障碍访问与键盘交互
- [ ] 可视化材质参数调节
- [ ] 更多玻璃风格 UI 组件

## 项目说明 · Notes

本项目目前主要用于 UI 视觉效果与前端交互技术实验。

演示页面中的翻译、语音和示例按钮仅用于展示组件样式，尚未接入实际业务功能。联网与本地切换组件目前仅实现界面状态切换。

## 作者 · Author

**Shimizu Haruka**

GitHub: [@Shimizu-Haruka](https://github.com/Shimizu-Haruka)

---

*Exploring the intersection of light, motion and interface design.*

如果你喜欢这个项目，欢迎 Star。
