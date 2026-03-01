<template>
  <div class="detail-container">
    <h1 class="page-title">嶂石岩地貌</h1>
    <div class="content">
      <h2>丹崖长墙、Ω形套谷</h2>
      <p class="paragraph">
        历经18亿年沉积与构造运动塑造，形态独特，气势恢宏。此处可补充具体地质特征、分布、科研价值等。
      </p>
      <img src="/assets/geo/占位图片.jpg" alt="嶂石岩地貌" class="detail-image" />
    </div>
  </div>
</template>

<script setup name="Zhangshiyan">
</script>

<style scoped lang="scss">
/* 样式复用 BioRemains 即可，也可单独调整 */
.detail-container {
  max-width: 800px;
  margin: 40px auto;
  padding: 20px;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 12px rgba(0,0,0,0.1);
}
.page-title {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 30px;
}
h2 {
  color: #2ecc71;
  border-left: 6px solid #2ecc71;
  padding-left: 15px;
}
.paragraph {
  line-height: 1.8;
  color: #34495e;
  margin: 20px 0;
}
.detail-image {
  max-width: 100%;
  height: auto;
  border-radius: 8px;
  display: block;
  margin: 20px auto;
}
</style>