<template>
  <ion-menu content-id="main-content">
    <ion-header>
      <ion-toolbar color="dark">
        <ion-title>DASHBOARD</ion-title>
        <ion-buttons slot="start">
          <ion-menu-button></ion-menu-button>
        </ion-buttons>
      </ion-toolbar>
    </ion-header>
    <ion-content class="ion-padding" color="medium" >
      <!-- <div class = "menu-links">
        <a href="#" style="text-decoration: none; color: #ffffff;" >ISU-ORANGE Learning Management System</a> <br><br>
        <a href="#" style="text-decoration: none; color: #ffffff;">Online Enlistment</a><br><br>
        <a href="#" style="text-decoration: none; color: #ffffff;">View My Grades</a><br><br>
        <a href="#" style="text-decoration: none; color: #ffffff;">Faculty Performance Evaluation (PSET)</a><br><br>
        <a href="#" style="text-decoration: none; color: #ffffff;">e-Library</a>
      </div> -->

      <div>
        <ion-item router-link="/home">Home</ion-item>
        <ion-item router-link="/notes">Notes</ion-item>
        <ion-item router-link="/settings">Settings</ion-item>
      </div>
    </ion-content>
  </ion-menu>

  <ion-page id="main-content">
    <ion-header>  
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-menu-button></ion-menu-button>
        </ion-buttons>
        <ion-title>My Calendar</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content class="ion-padding">
      <h1>22-1513 BALICO, REIGNROMAR CHRYZEL NA</h1>
      <h4><a href="#">reignchryzelbalico@gmail.com</a></h4>
      <h4>Bachelor of Science in Information Technology major in Web and Mobile Application Development</h4>
      <h4>College/Undergraduate Program</h4>
      <h4>College of Computing Studies, Information and Communication Technology, Echague Main Campus</h4>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import {
  IonContent, IonHeader, IonPage, IonTitle, IonToolbar, IonButtons, IonMenuButton,
  IonMenu, IonList, IonItem, IonLabel, IonButton, IonIcon, IonImg
} from '@ionic/vue';
</script>

<style scoped>
ion-item {
  --background: none;
  --color: white;
  --ion-item-border-color: none;
}
</style>
