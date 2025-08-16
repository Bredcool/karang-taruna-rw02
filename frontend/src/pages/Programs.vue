<template>
    <div class="text-white min-vh-100 py-5">
        <section class="container py-5">
            <h2 class="text-center mb-4 text-warning">Kegiatan Karang Taruna</h2>
            <div class="row">
                <div v-for="program in programs" :key="program.id" class="col-md-4 mb-4">
                    <div class="card h-100 shadow-sm">
                        <div class="card-body">
                            <h5 class="card-title text-warning">{{ program.title }}</h5>
                            <p class="card-text">{{ program.description }}</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const programs = ref([
    { id: 1, title: 'Kerja Bakti', description: 'Membersihkan lingkungan setiap minggu.' },
    { id: 2, title: 'Pelatihan Komputer', description: 'Pelatihan dasar komputer untuk remaja.' },
    { id: 3, title: 'Bazar Ramadan', description: 'Kegiatan sosial dan ekonomi saat Ramadan.' }
])
</script>
