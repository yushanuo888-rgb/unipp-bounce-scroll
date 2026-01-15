# amlx-bounce-container
# 
## 📋 插件简介
这是一个基于 uni-app 内置组件 scroll-view 开发，实现上拉下拉弹簧动画效果。


## 🎯 组件参数说明

#### Props 参数
| 参数名 | 类型 | 默认值 | 必填 | 说明 |
|------- |------|--------|------|------|
| width | String | '100%' | 否 | 宽度 |
| height | String | '100%' | 否 | 高度 |
| background | String | 'transparent' | 否 | 背景颜色 |


> ⚠️ **重要提示：**
> - 安卓app端请在pages.json中关闭自带的回弹动画
```javascript
"globalStyle": {
	"navigationBarTextStyle": "black",
	"navigationBarBackgroundColor": "#F8F8F8",
	"backgroundColor": "#F8F8F8",
	"navigationStyle": "custom",
	"app-plus": {
		"titleNView": true,
		"bounce": "none", // 关闭安卓自带的回弹动画
	}
}
```