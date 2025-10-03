<template>
    <footer class="footer">
        <div class="footer-content">
            &copy; {{ currentYear }} Matej Stránka. All rights reserved.
        </div>
        <div>
            <a href=""></a>
        </div>
    </footer>
</template>

<script setup>
const currentYear = new Date().getFullYear();
</script>

<style scoped>
.footer {
    background: var(--light-gray);
    color: var(--text);
    text-align: center;
    padding: 1rem 0;
    width: 100%;
    margin-top: auto;
}

.footer-content {
    font-size: 1rem;
    font-weight: 500;
}
</style>