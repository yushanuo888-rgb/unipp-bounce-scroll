<template>
    <scroll-view class="bounce-container" scroll-y :data-content-height="contentHeight"
        :data-scroll-height="scrollHeight" :data-scroll-top="scrollTop" @scroll="bounce.onScroll"
        @touchstart="bounce.touchStart" @touchmove="bounce.touchMove" @touchend="bounce.touchEnd"
        :style="{ height: height, width: width, background: background }">
        <view class="bounce-content">
            <slot></slot>
        </view>
    </scroll-view>
</template>

<script module="bounce" lang="wxs">
var startY = 0
var moveY = 0
var scrollTop = 0
var scrollHeight = 0
var contentHeight = 0

function touchStart(e, ins) {
    var touch = e.changedTouches[0]
    startY = touch.clientY
    moveY = 0
    
    // 从 dataset 获取初始值，并确保转为 Number
    var dataset = e.instance.getDataset()
    var dsContentHeight = dataset.contentHeight || dataset.contentheight
    var dsScrollHeight = dataset.scrollHeight || dataset.scrollheight
    var dsScrollTop = dataset.scrollTop || dataset.scrolltop

    if (dsContentHeight) contentHeight = parseFloat(dsContentHeight)
    // 如果 scrollHeight 为 0 或者存在有效值，都尝试更新
    if (dsScrollHeight) scrollHeight = parseFloat(dsScrollHeight)
    // 同样尝试更新 scrollTop
    if (typeof dsScrollTop !== 'undefined') scrollTop = parseFloat(dsScrollTop)
    
    // 强制重置动画
    var owner = ins.selectComponent('.bounce-content')
    if (owner) {
        owner.setStyle({
            'transition': 'none',
            'transform': 'translateY(0px)'
        })
    }
    
    // 触发逻辑层更新布局，确保下一次操作数据是最新的
    ins.callMethod('getQuery')
}

function touchMove(e, ins) {
    var touch = e.changedTouches[0]
    var currentY = touch.clientY
    
    // 每次移动时尝试获取最新的布局数据，并转为 Number
    var dataset = e.instance.getDataset()
    var dsContentHeight = dataset.contentHeight || dataset.contentheight
    var dsScrollHeight = dataset.scrollHeight || dataset.scrollheight
    var dsScrollTop = dataset.scrollTop || dataset.scrolltop

    if (dsContentHeight) contentHeight = parseFloat(dsContentHeight)
    if (dsScrollHeight) scrollHeight = parseFloat(dsScrollHeight)
    if (typeof dsScrollTop !== 'undefined') scrollTop = parseFloat(dsScrollTop)
    
    // 顶部下拉判断
    var isTop = scrollTop <= 0
    // 底部上拉判断 (阈值保持 10)
    var isBottom = scrollHeight > 0 && contentHeight > 0 && (scrollTop + contentHeight + 10 >= scrollHeight)
    
    if (isTop && currentY > startY) {
        moveY = (currentY - startY) * 0.4
    } else if (isBottom && currentY < startY) {
        // 阻尼系数保持 0.8
        moveY = (currentY - startY) * 0.4
    } else {
        // 非回弹状态，实时更新 startY
        startY = currentY
        moveY = 0
    }
    
    var owner = ins.selectComponent('.bounce-content')
    if (owner) {
        owner.setStyle({
            'transform': 'translateY(' + moveY + 'px)'
        })
    }
}

function touchEnd(e, ins) {
    moveY = 0
    var owner = ins.selectComponent('.bounce-content')
    if (owner) {
        owner.setStyle({
            'transition': 'transform 0.3s cubic-bezier(0.25, 1, 0.5, 1)',
            'transform': 'translateY(0px)'
        })
    }
}

function onScroll(e, ins) {
    scrollTop = e.detail.scrollTop
    scrollHeight = e.detail.scrollHeight
}

module.exports = {
    touchStart: touchStart,
    touchMove: touchMove,
    touchEnd: touchEnd,
    onScroll: onScroll
}
</script>

<script>
export default {
    name: "bounce-container",
    props: {
        height: {
            type: String,
            default: '100%'
        },
        width: {
            type: String,
            default: '100%'
        },
        background: {
            type: String,
            default: 'transparent'
        }
    },
    data() {
        return {
            contentHeight: 0, // Viewport height
            scrollHeight: 0,
            scrollTop: 0
        };
    },
    mounted() {
        this.getQuery()
    },
    methods: {
        getQuery() {
            // 获取初始布局信息，传递给 WXS
            const query = uni.createSelectorQuery().in(this);
            query.select('.bounce-container').fields({
                size: true,
                scrollOffset: true,
                scrollSize: true
            }, data => {
                if (data) {
                    this.contentHeight = data.height
                    this.scrollHeight = data.scrollHeight
                    this.scrollTop = data.scrollTop
                }
            }).exec();
        }
    }
}
</script>
