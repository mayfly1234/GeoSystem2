<template>
  <div class="detail-container">
    <h1 class="page-title">生物遗迹</h1>
    <div class="content">
      <h2>长城系赵家庄组生物遗迹</h2>
      <p class="paragraph">
        约20亿年前的后生动物潜穴化石，全球同期地层罕见，为生命演化研究提供直接证据。
        这里可以添加更详细的介绍、图片、地质意义等。
      </p>
      <!-- 占位图片 -->
      <img src="/assets/geo/占位图片.jpg" alt="生物遗迹" class="detail-image" />
    </div>
  </div>
</template>

<script setup name="BioRemains">
</script>

<style scoped lang="scss">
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