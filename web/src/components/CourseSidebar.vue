<script setup lang="ts">
import { computed, nextTick, useTemplateRef, watch } from 'vue';
import type { CourseView } from '@shared/api.ts';
import { pct } from '@shared/progress.ts';
import SidebarModule from './SidebarModule.vue';
import SidebarSection from './SidebarSection.vue';
import { formatHours } from '@/lib/format.ts';
import { useCourseStore } from '@/stores/course.ts';

defineProps<{ course: CourseView }>();
const store = useCourseStore();
const list = useTemplateRef<HTMLElement>('list');

const overall = computed(() => pct(store.summary.completed, store.summary.total));

// Ao trocar de aula, rola a lista até ela se estiver fora de vista.
watch(
  () => store.current?.path,
  async () => {
    await nextTick();
    const active = list.value?.querySelector('.lesson.active');
    if (!list.value || !active) return;
    const a = active.getBoundingClientRect();
    const b = list.value.getBoundingClientRect();
    if (a.top < b.top || a.bottom > b.bottom) active.scrollIntoView({ block: 'center' });
  },
  { immediate: true, flush: 'post' },
);
</script>

<template>
  <aside class="sidebar glass" aria-label="Conteúdo do curso">
    <div class="overview">
      <p class="overview-label">Curso</p>
      <h1>{{ course.title }}</h1>
      <div class="overview-row">
        <div class="ring" :style="{ '--p': overall }"><span>{{ overall }}%</span></div>
        <div>
          <p><strong>{{ store.summary.completed }}</strong> de {{ store.summary.total }} aulas concluídas</p>
          <p class="muted">
            {{ formatHours(store.summary.watchedSeconds) }} de {{ formatHours(store.summary.totalSeconds) }} assistidas
          </p>
        </div>
      </div>
    </div>
    <div ref="list" class="module-list">
      <template v-for="group in store.groups" :key="group.section?.id ?? group.modules[0]!.id">
        <SidebarSection v-if="group.section" :section="group.section" :modules="group.modules" :course-id="course.id" />
        <SidebarModule v-for="m in group.modules" v-else :key="m.id" :module="m" :course-id="course.id" />
      </template>
    </div>
  </aside>
</template>
