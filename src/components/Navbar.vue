<script setup></script>

<template>
    <nav class="navbar">
        <div class="nav-container">
         
            <div class="nav-brand">
                <router-link to="/" class="brand-link"><img src="/Images/LOGO2.svg"></img></router-link>
            </div>
            <div class="nav-links">
                <router-link to="/" class="nav-item">Domov</router-link>
                <router-link to="/blog" class="nav-item">Blog</router-link>
                <router-link to="/gallery" class="nav-item">Galéria</router-link>
                <router-link to="/kontakt" class="nav-item">Kontakt</router-link>
            </div>
        </div>
    </nav>
</template>

<style scoped>
img{
    height: 8rem;
    }
.navbar {
    background: var(--white);
    box-shadow: 0 2px 20px rgba(0, 0, 0, 0.08);
    position: sticky;
    top: 0;
    z-index: 1000;
    padding: 0;
}

.nav-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 2rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 70px;
}

.nav-brand {
    font-size: 1.5rem;
    font-weight: 700;
}

.brand-link {
    text-decoration: none;
    color: var(--primary);
    transition: color 0.3s ease;
}

.brand-link:hover {
    color: var(--primary-light);
}

.nav-links {
    display: flex;
    gap: 2rem;
    align-items: center;
}

.nav-item {
    text-decoration: none;
    color: var(--text);
    font-weight: 500;
    padding: 0.5rem 0;
    position: relative;
    transition: all 0.3s ease;
}

.nav-item:hover {
    color: var(--primary);
}

.nav-item.router-link-exact-active {
    color: var(--primary);
    font-weight: 600;
}

.nav-item.router-link-exact-active::after {
    content: '';
    position: absolute;
    bottom: -2px;
    left: 0;
    width: 100%;
    height: 2px;
    background: var(--primary);
    border-radius: 2px;
}

.contact-btn {
    background: var(--primary);
    color: white !important;
    padding: 0.5rem 1.5rem;
    border-radius: 6px;
    margin-left: 1rem;
    transition: all 0.3s ease;
}

.contact-btn:hover {
    background: var(--primary-light);
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(45, 90, 39, 0.2);
    color: white !important;
}

.contact-btn.router-link-exact-active {
    background: var(--primary-light);
}

.contact-btn.router-link-exact-active::after {
    display: none;
}

@media (max-width: 768px) {
    .nav-container {
        padding: 0 1rem;
    }
    
    .nav-links {
        gap: 1rem;
    }
    
    .nav-item {
        font-size: 0.9rem;
    }
    
    .contact-btn {
        padding: 0.4rem 1rem;
        margin-left: 0.5rem;
    }
}

@media (max-width: 480px) {
    .nav-container {
        flex-direction: column;
        height: auto;
        padding: 1rem;
    }
    
    .nav-brand {
        margin-bottom: 1rem;
    }
    
    .nav-links {
        gap: 0.75rem;
    }
}
</style>