<template>
    <div class="text-white min-vh-100 py-5">
        <section class="container py-5">
            <h2 class="text-center mb-4 text-warning">Hubungi Kami</h2>
            <div class="row">
                <div class="col-md-6">
                    <form @submit.prevent="handleSubmit">
                        <div class="mb-3">
                            <label class="form-label">Nama</label>
                            <input v-model="form.name" type="text" class="form-control bg-dark text-light border-0"
                                required>
                        </div>
                        <div class="mb-3">
                            <label class="form-label">Email</label>
                            <input v-model="form.email" type="email" class="form-control bg-dark text-light border-0"
                                required>
                        </div>
                        <div class="mb-3">
                            <label class="form-label">Pesan</label>
                            <textarea v-model="form.message" class="form-control bg-dark text-light border-0" rows="4"
                                required></textarea>
                        </div>
                        <button class="btn btn-primary" type="submit">Kirim</button>
                    </form>
                </div>

                <div class="col-md-6 text-light">
                    <h5>Email:</h5>
                    <p>karangtaruna@example.com</p>
                    <h5>Alamat:</h5>
                    <p>Jl. Pemuda No. 10, Desa Maju Bersama</p>
                    <h5>Google Maps:</h5>
                    <iframe class="w-100" height="200" style="border:0;" loading="lazy"
                        src="https://maps.google.com/maps?q=desa+maju+bersama&t=&z=13&ie=UTF8&iwloc=&output=embed">
                    </iframe>
                </div>
            </div>
        </section>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'

const form = ref({ name: '', email: '', message: '' })

const handleSubmit = () => {
    alert('Pesan dikirim! (simulasi)')
    form.value = { name: '', email: '', message: '' }
}
</script>
