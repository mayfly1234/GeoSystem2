<template>
  <div class="fengwu-container">
    <h1 class="page-title">井陉风物卷</h1>
    <div class="content">
      <h2>这是一级标题</h2>
      <h3>这是二级标题</h3>
      <p class="paragraph">
        这是正文这是正文这是正文这是正文这是正文这是正文这是正文这是正文这是正文
      </p>
      <!-- 图片显示，路径基于 public 目录 -->
      <img src="/assets/geo/占位图片.jpg" alt="井陉风物" class="fengwu-image" />
    </div>
  </div>
</template>

<script setup name="Fengwu">
// 无需逻辑，纯展示
</script>

<style scoped lang="scss">
.fengwu-container {
  max-width: 800px;
  margin: 40px auto;
  padding: 20px;
  background-color: #f9f9f9;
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
  margin: 20px 0 10px;
}
h3 {
  color: #3498db;
  margin: 15px 0 10px;
}
.paragraph {
  line-height: 1.8;
  color: #34495e;
  margin-bottom: 30px;
}
.fengwu-image {
  max-width: 100%;
  height: auto;
  border-radius: 8px;
  display: block;
  margin: 20px auto;
}
</style>