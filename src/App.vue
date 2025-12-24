<script setup lang="ts">
import AppHeading from './components/AppHeading.vue'
import { GraduationCap } from 'lucide-vue-next'
</script>

<template>
  <div class="grid h-fit place-items-center p-6">
    <div class="flex items-center gap-4 mb-6 border">
      <GraduationCap class="h-20 w-20" />
      <AppHeading title="STI | GWA Calculator" subtitle="Calculate your Grade Weighted Average" />
    </div>

    <div>
      <table>
        <thead>
          <tr>
            <th class="px-4 py-2">Grade Range</th>
            <th class="px-4 py-2">GWA</th>
            <th class="px-4 py-2">Remarks</th>
          </tr>
        </thead>
        <tbody>
          <tr></tr>
        </tbody>
      </table>
    </div>
  </div>
</template>
