<template>
  <view class="page">
    <view class="hero">
      <text class="eyebrow">Exam Application Guide</text>
      <text class="title">微信小程序基础工程已就绪</text>
      <text class="subtitle">
        当前项目基于 uni-app + Vue3 + Vite，并已完成 uview-plus 接入。
      </text>
    </view>

    <u-notice-bar
      text="首页已经可以直接使用 uview-plus 组件，后续可继续开发院校、专业、报名流程等业务页面。"
      bgColor="#ecfeff"
      color="#155e75"
    />

    <view class="section">
      <u-cell-group inset>
        <u-cell title="技术栈" value="uni-app + uview-plus" icon="grid" />
        <u-cell title="目标平台" value="微信小程序" icon="weixin-fill" />
        <u-cell title="当前状态" value="可继续开发" icon="checkmark-circle-fill" />
      </u-cell-group>
    </view>

    <view class="section">
      <u-button type="primary" shape="circle" text="开始搭建首页"></u-button>
    </view>
  </view>
</template>

<script>
export default {
  name: 'IndexPage',
}
</script>

<style lang="scss" scoped>
.page {
  min-height: 100vh;
  padding: 32rpx;
  background:
    radial-gradient(circle at top left, rgba(15, 118, 110, 0.16), transparent 34%),
    linear-gradient(180deg, #f0fdfa 0%, #f8fafc 58%, #eef2ff 100%);
  box-sizing: border-box;
}

.hero {
  padding: 48rpx 36rpx;
  margin-bottom: 24rpx;
  border-radius: 32rpx;
  background: linear-gradient(135deg, #115e59 0%, #0f766e 52%, #14b8a6 100%);
  box-shadow: 0 24rpx 60rpx rgba(15, 118, 110, 0.18);
}

.eyebrow,
.title,
.subtitle {
  display: block;
}

.eyebrow {
  margin-bottom: 18rpx;
  font-size: 22rpx;
  letter-spacing: 4rpx;
  color: rgba(240, 253, 250, 0.78);
}

.title {
  margin-bottom: 20rpx;
  font-size: 52rpx;
  line-height: 1.25;
  font-weight: 600;
  color: #ffffff;
}

.subtitle {
  font-size: 28rpx;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.86);
}

.section {
  margin-top: 24rpx;
}
</style>
