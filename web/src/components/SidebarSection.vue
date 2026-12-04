<script setup lang="ts">
import { computed } from 'vue';
import { pct, summarize } from '@shared/progress.ts';
import AppIcon from './AppIcon.vue';
import SidebarModule from './SidebarModule.vue';
import { formatHours } from '@/lib/format.ts';
import type { ModuleView, SectionInfo } from '@shared/api.ts';
import { useCourseStore } from '@/stores/course.ts';

const props = defineProps<{ section: SectionInfo; modules: ModuleView[]; courseId: string }>();
const store = useCourseStore();

const summary = computed(() => summarize(props.modules.flatMap((m) => m.lessons)));
const percent = computed(() => pct(summary.value.completed, summary.value.total));
const done = computed(() => summary.value.total > 0 && summary.value.completed === summary.value.total);
const open = computed(() => store.openSections.has(props.section.id));
const isCurrent = computed(() => store.currentModule?.section?.id === props.section.id);
</script>

<template>
  <section class="section" :class="{ open, current: isCurrent, complete: done }">
    <button class="section-head" :aria-expanded="open" @click="store.toggleSection(section.id)">
      <AppIcon name="chevron" class="chevron" />
      <span class="section-info">
        <span class="section-title">{{ section.title }}</span>
        <span class="section-meta">
          {{ modules.length }} módulo(s) · {{ summary.completed }}/{{ summary.total }} aulas ·
          {{ formatHours(summary.totalSeconds) }}
        </span>
      </span>
      <span class="section-pct">
        <AppIcon v-if="done" name="check" class="icon-xs" />
        <template v-else>{{ percent }}%</template>
      </span>
    </button>
    <div class="section-modules" :hidden="!open">
      <SidebarModule v-for="m in modules" :key="m.id" :module="m" :course-id="courseId" />
    </div>
  </section>
</template>
