<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="dark" style="padding: 15px 0;">
          <ion-title>
            <div style="display: flex; align-items: center; justify-content: center; gap: 10px;">
              <img :src="logo" style="height: 45px;"></img>
              Netflicks and Chill
            </div>
          </ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content :fullscreen="true" color="dark">
      <ion-list :inset="true" color="dark">
        <ion-item color="light">
          <ion-input v-model="searchQuery" @ionInput="onSearch" placeholder="Search" style="border-radius: 15px;"></ion-input>
        </ion-item>
      </ion-list>

      <ion-list :inset="true" color="dark">
        <ion-item :button="true" v-for="movie in movies" :key="movie.id" style="padding: 15px 0;">
          <ion-thumbnail slot="start">
            <ion-img :src="movie.image?.medium || defaultImage"></ion-img>
          </ion-thumbnail>
          <ion-label>
            <h1>{{ movie.name }}</h1>
            <p style="margin-bottom: 10px;">{{ movie.genres?.join(', ') }}</p>
            <small><strong> ⭐ Ratings: {{ movie.rating.average }} / 10</strong></small>
          </ion-label>
        </ion-item>
      </ion-list>

      <ion-infinite-scroll
        v-if="!isSearching"
        threshold="80px"
        @ionInfinite="loadMore"
        :disabled="disableInfiniteScroll"
      >
        <ion-infinite-scroll-content
          loading-spinner="bubbles"
          loading-text="Loading more shows..."
        ></ion-infinite-scroll-content>
      </ion-infinite-scroll>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonItem,
  IonInput,
  IonList,
  IonLabel,
  IonImg,
  IonThumbnail,
  IonInfiniteScroll,
  IonInfiniteScrollContent,
} from '@ionic/vue';
import { ref, onMounted } from 'vue';

interface Movie {
  id: number;
  name: string;
  genres: string[];
  image: {
    medium: string;
    original: string;
  };
  rating: {
    average: number;
  };
}

const logo = "data:image/png;base64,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"
const searchQuery = ref("");
const movies = ref<Movie[]>([]);
const page = ref(0);
const isSearching = ref(false);
const disableInfiniteScroll = ref(false);
const defaultImage = "https://mint.fiu.edu/wp-content/uploads/2021/10/image-not-available.jpg";

async function fetchMovies(pageNum: number) {
  try {
    const response = await fetch(`https://api.tvmaze.com/shows?page=${pageNum}`);
    const data = await response.json();

    if (data.length === 0) {
      disableInfiniteScroll.value = true;
      return;
    }

    movies.value.push(...data);
  } catch (error) {
    console.error("Fetch error:", error);
  }
}

async function loadMore(event: CustomEvent<void>) {
  page.value += 1;
  await fetchMovies(page.value);
  (event.target as HTMLIonInfiniteScrollElement).complete();
}

async function onSearch() {
  if (searchQuery.value.trim() === "") {
    // Reset search
    isSearching.value = false;
    movies.value = [];
    page.value = 0;
    disableInfiniteScroll.value = false;
    fetchMovies(page.value);
    return;
  }

  isSearching.value = true;
  try {
    const response = await fetch(`https://api.tvmaze.com/search/shows?q=${encodeURIComponent(searchQuery.value)}`);
    const data = await response.json();
    movies.value = data.map((entry: any) => entry.show);
    disableInfiniteScroll.value = true;
  } catch (error) {
    console.error("Search error:", error);
  }
}

onMounted(() => {
  fetchMovies(page.value);
});
</script>

<style scoped>
ion-thumbnail {
  width: 80px;
  height: 120px;
  border-radius: 8px;
  overflow: hidden;
}
ion-label h2 {
  margin: 0;
  font-size: 1.1rem;
  font-weight: bold;
}
ion-label p {
  margin: 4px 0 0;
  font-size: 0.85rem;
  color: gray;
}
</style>
