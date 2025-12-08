<template>
  <div class="container">
    <div class="section links">
      <Nav />
    </div>
    <div class="section details">
      <!-- CONTENT START -->
      <h1 class="title">Funeral Service Recording</h1>
      <p>Watch the recording of Hunter's funeral service below.</p>

      <div class="video-wrapper">
        <iframe
          src="https://www.youtube.com/embed/dEKNqQiMLFY"
          title="Hunter's Funeral Service"
          frameborder="0"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen
        ></iframe>
      </div>
      <!-- CONTENT END -->
    </div>
  </div>
</template>

<script>
export default {}
</script>

<style lang="scss" scoped>
.video-wrapper {
  margin: 2rem 0;
  width: 100%;
  max-width: 100%;
}

.video-wrapper iframe {
  width: 100%;
  height: 450px;
  border: none;
}

@media screen and (max-width: 800px) {
  .video-wrapper iframe {
    height: 300px;
  }
}

@media screen and (min-width: 1200px) {
  .video-wrapper iframe {
    height: 600px;
  }
}
</style>
