<template>
  <q-page class="flex flex-center">
    <div class="column items-center">
        <q-card>
            <q-card-section>
                <div class="text-h5">Brojac: {{ brojac }}</div>
            </q-card-section>
        </q-card>
      <q-btn
        class="q-mt-md"
        color="primary"
        label="Prikaži"
        @click="Prikazi()"
        no-caps
      />
    </div>
  </q-page>
</template>

<script setup>
import {ref} from 'vue'

const brojac= ref('')
function Prikazi () {
    brojac.value +=1
}
</script>