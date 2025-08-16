<template>
    <div class="text-white min-vh-100 py-5">
        <section class="gallery-section py-5 text-light">
            <div class="container">
                <h2 class="text-warning text-center fw-bold mb-5">Galeri Kegiatan</h2>
                <div class="row g-4">
                    <div v-for="(img, index) in galleryImages" :key="index" class="col-6 col-md-4 col-lg-3">
                        <div class="gallery-item rounded overflow-hidden shadow-sm">
                            <img :src="img.src" :alt="img.caption" class="img-fluid" />
                            <div class="caption text-center mt-2 small" v-if="img.caption">
                                {{ img.caption }}
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>
</template>

<script setup lang="ts">
const galleryImages = [
    { src: '/images/hormat.jpg', caption: 'Bakti Sosial' },
    { src: '/images/hormat.jpg', caption: 'Lomba 17an' },
    { src: '/images/hormat.jpg', caption: 'Pelatihan Wirausaha' },
    { src: '/images/hormat.jpg', caption: 'Turnamen Futsal' },
    { src: '/images/hormat.jpg', caption: 'Senam Sehat' },
    { src: '/images/hormat.jpg', caption: 'Kegiatan Bersih-Bersih' },
    { src: '/images/hormat.jpg', caption: 'Tadarus Bersama' },
    { src: '/images/hormat.jpg', caption: 'Pentas Seni' },
]
</script>
