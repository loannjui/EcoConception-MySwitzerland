<script setup>
import { ref, watch, onMounted, onBeforeUnmount } from "vue";
import { useRoute } from "vue-router";
import logoUrl from "@/assets/logo-myswitzerland.png";

// "children" = sous-liens du menu déroulant (contenu à adapter)
const items = [
  {
    label: "Destinations",
    children: [
      { label: "Villes", to: "/destinations/villes" },
      { label: "Montagnes", to: "/destinations/montagnes" },
      { label: "Lacs", to: "/destinations/lacs" },
    ],
  },
  {
    label: "Découvrir",
    children: [
      { label: "Été", to: "/discover/ete" },
      { label: "Hiver", to: "/discover/hiver" },
      { label: "Culture", to: "/discover/culture" },
    ],
  },
  {
    label: "Planification",
    children: [
      { label: "Transports", to: "/planification/transports" },
      { label: "Météo", to: "/planification/meteo" },
      { label: "Itinéraires", to: "/planification/itineraires" },
    ],
  },
  { label: "Hébergement", to: "/accomodation" },
];

// Only one menu 
const openIndex = ref(null);
const navEl = ref(null);

function toggle(index) {
  openIndex.value = openIndex.value === index ? null : index;
}

function close() {
  openIndex.value = null;
}

// Close on page change
const route = useRoute();
watch(() => route.fullPath, close);

// Close on click
function onClickOutside(e) {
  if (navEl.value && !navEl.value.contains(e.target)) close();
}
function onKeydown(e) {
  if (e.key === "Escape") close();
}

onMounted(() => {
  document.addEventListener("click", onClickOutside);
  document.addEventListener("keydown", onKeydown);
});
onBeforeUnmount(() => {
  document.removeEventListener("click", onClickOutside);
  document.removeEventListener("keydown", onKeydown);
});
</script>

<template>
  <nav ref="navEl">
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
        <li v-for="(item, index) in items" :key="item.label" class="nav-item">
          <template v-if="item.children">
            <button
              type="button"
              class="nav-link"
              :aria-expanded="openIndex === index"
              :aria-controls="`submenu-${index}`"
              @click="toggle(index)"
            >
              {{ item.label }}
              <span class="nav-arrow icon-arrow small" aria-hidden="true"></span>
            </button>

            <ul
              v-show="openIndex === index"
              :id="`submenu-${index}`"
              class="submenu"
            >
              <li v-for="child in item.children" :key="child.to">
                <RouterLink :to="child.to" class="submenu-link">
                  {{ child.label }}
                </RouterLink>
              </li>
            </ul>
          </template>

          <RouterLink v-else :to="item.to" class="nav-link">
            {{ item.label }}
          </RouterLink>
        </li>
      </ul>
    </div>
  </nav>
</template>

<style scoped>
.links > ul {
  display: flex;
  gap: 1.5rem;
  list-style: none;
  padding: 0;
}

.nav-item {
  position: relative;
}

.nav-link {
  font: inherit;
  font-weight: 500;
  color: inherit;
  background: none;
  border: 0;
  padding: 0;
  cursor: pointer;
  text-decoration: none;
}

.submenu {
  position: absolute;
  top: 100%;
  left: 0;
  z-index: 10;
  min-width: 12rem;
  margin-top: 0.5rem;
  padding: 0.5rem 0;
  list-style: none;
  background-color: var(--white);
  border: 1px solid var(--light-grey);
}

.submenu-link {
  display: block;
  padding: 0.5rem 1rem;
  color: inherit;
  text-decoration: none;
}

.submenu-link:hover,
.submenu-link:focus-visible {
  background-color: var(--light-grey);
}
</style>
