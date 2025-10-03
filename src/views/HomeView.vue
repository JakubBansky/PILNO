<script setup>
import { Icon } from '@iconify/vue'; 

const benefits = [
    {
        icon: 'mdi:head-lightbulb',
        title: 'Skúsenosti',
        text: 'Viac ako 5 rokov v odbore, s množstvom spokojných zákazníkov a referencií.',
    },
    {
        icon: 'mdi:truck-fast-outline',
        title: 'Doprava',
        text: 'Cenu za dopravu si neúčtujeme. Platíte len za prácu.',
    },
    {
        icon: 'mdi:bandage',
        title: 'Starostlivosť',
        text: 'Väčšie rany vždy ošetrujeme balzamom.',
    },
    {
        icon: 'mdi:tree-outline',
        title: 'Arboristická Kvalita',
        text: 'Špecializovaný rez s ohľadom na druh a vek stromu.',
    },
    {
        icon: 'mdi:shuffle',
        title: 'Flexibilita',
        text: 'Prispôsobíme sa vašim potrebám a požiadavkám.',
    },
    {
        icon: 'mdi:shuffle',
        title: 'Doplnkové služby',
        text: 'Pri reze to nekončíme. Ponúkame aj vývoz a mulčovanie.',
    },
];


const scrollToContact = () => {
    const kontaktSection = document.getElementById('kontakt')
    if (kontaktSection) {
        kontaktSection.scrollIntoView({ behavior: 'smooth' })
    } else {
        window.location.href = '/kontakt'
    }
}
</script>

<template>
  <div class="cover-container">
    <div class="cover-photo-wrapper">
      <img class="cover-photo" src="/Images/cover.jpg" alt="Profesionálna arboristika a rezanie stromov" />
      <div class="cover-content">
        <div class="text-container">
          <h1 class="cover-title">Profesionálna starostlivosť o stromy</h1>
          <p class="cover-subtitle">
            Strihanie, rezanie a údržba pre zdravšie a produktívnejšie ovocné stromy
          </p>
          <button class="cta-button" @click="scrollToContact">Získaj kontakt</button>
        </div>
      </div>
    </div>
  </div>

  <div class="ponuka">
    <div class="home-item">
      <div class="info-container">
        <h2 class="benefits-title">Komplexná starostlivosť o stromy a záhrady</h2>
        <p>
          Zameriavame sa na zdravie, bezpečnosť a produktivitu vašej zelene. Naša ponuka zahŕňa
          kompletné arboristické služby od prvotného a zdravotného rezu až po špecializované rezy
          ako znižovanie koruny, udržiavací, letný a omladzovací rez. Tvarujeme stromy do rôznych
          foriem a nezaostávame ani v starostlivosti o ovocné kry.
        </p>
      </div>
    </div>

    <div class="home-item">
      <div class="info-container">      
        <h2 class="benefits-title">Prečo si vybrať PILNO</h2>

        <div class="benefits-grid">
          <div v-for="benefit in benefits" :key="benefit.title" class="benefit-card">
            <Icon :icon="benefit.icon" class="icon-lg" />
            <h3>{{ benefit.title }}</h3>
            <p>{{ benefit.text }}</p>
          </div>
        </div>
        
      </div>
    </div>
  </div>
</template>

<style scoped>


.home-item {
    background: var(--surface);
    border-radius: 8px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
    padding: 2rem;
    margin-bottom: 2rem;
}
.info-container {
    max-width: 900px;
    margin: 0 auto;
}

.cover-photo-wrapper {
    position: relative;
    width: 100%;
    height: 70vh;
    min-height: 500px;
    overflow: hidden;
}

.cover-photo {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

.cover-content {
    position: absolute;
    top: 50%;
    left: 10%;
    transform: translateY(-50%);
    color: white;
    max-width: 500px;
}

.text-container {
    padding: 2.5rem;
    background: rgba(0, 0, 0, 0.7);
    border-radius: 12px;
    backdrop-filter: blur(8px);
    box-shadow: 0 8px 32px rgba(0, 0, 0, 0.3);
}

.cover-subtitle {
    font-size: 1.3rem;
    margin-bottom: 2rem;
    line-height: 1.5;
    color: var(--light-gray);
}

.cta-button {
    background: var(--primary-green);
    color: white;
    border: none;
    padding: 1rem 2.5rem;
    font-size: 1.2rem;
    font-weight: 600;
    border-radius: 8px;
    cursor: pointer;
    transition: all 0.3s ease;
}

.cta-button:hover {
    background: var(--primary-green-hover);
    transform: translateY(-2px);
}

.header-icon {
    font-size: 1.5rem; 
    color: var(--primary-green, #38761d); 
    margin-right: 12px;
}

.header-title {
    font-weight: 600; 
}

.benefits-title {
    margin-top: 3rem;
    margin-bottom: 1.5rem;
    text-align: center;
}

.benefits-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
    margin-top: 2rem;
}

.benefit-card {
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    padding: 1.5rem;
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    transition: transform 0.3s ease;
}

.benefit-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

.icon-lg {
    font-size: 3.5rem;
    color: var(--primary-green, #38761d);
    margin-bottom: 0.5rem;
}

@media (max-width: 768px) {
    .cover-photo-wrapper { height: 60vh; min-height: 400px; }
    .cover-content { left: 5%; right: 5%; text-align: center; }
    .text-container { padding: 2rem; }
    .cover-title { font-size: 2.2rem; }
    .cover-subtitle { font-size: 1.1rem; }
    .info-container { width: 100%; margin: 0; padding: 0 1rem; }
    .home-item { padding: 1rem; }
}

@media (max-width: 480px) {
    .cover-photo-wrapper { height: 50vh; min-height: 300px; }
    .cover-title { font-size: 1.8rem; }
    .cover-subtitle { font-size: 1rem; }
}
</style>