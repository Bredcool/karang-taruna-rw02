<template>
    <div class="text-white min-vh-100 py-5">
        <section class="text-center py-5">
            <div class="container">
                <h1 class="display-4 fw-bold mb-4 text-warning">Karang Taruna RW.02</h1>
                <p class="lead text-light mb-6">"Golden Memory"</p>

                <!-- Embed Video YouTube -->
                <div class="ratio ratio-16x9 rounded shadow">
                    <iframe :src="videoUrl" title="Video Kegiatan Karang Taruna" frameborder="0"
                        allow="autoplay; encrypted-media; fullscreen; picture-in-picture" allowfullscreen
                        loading="lazy"></iframe>
                </div>
            </div>
        </section>
    </div>
</template>

<script setup lang="ts">
const videoId = 'EhSdqY8Mav0'
const videoUrl = `https://www.youtube.com/embed/${videoId}?autoplay=1&mute=1&rel=0&controls=1`
</script>

<style scoped>
.ratio {
    max-width: 800px;
    margin: 0 auto;
}
</style>
