<script setup>
import logoUrl from "@/assets/logo-myswitzerland.png";

const items = [
  { label: "Destinations", to: "/" },
  { label: "Découvrir", to: "/discover" },
  { label: "Planification", to: "/planification" },
  { label: "Hébergement", to: "/accomodation" },
];
</script>

<template>
  <nav>
    <RouterLink to="/" class="logo">
      <img
        :src="logoUrl"
        alt="MySwitzerland - Accueil"
        width="240"
        height="33"
        loading="eager"
      />
    </RouterLink>

    <div class="links">
      <ul>
        <li v-for="item in items" :key="item.to">
          <RouterLink :to="item.to" class="nav-link">
            {{ item.label }}
            <span class="nav-arrow icon-arrow small" aria-hidden="true"></span>
          </RouterLink>
        </li>
      </ul>
    </div>
  </nav>
</template>
