<script setup>
import { computed, reactive, ref, watch } from 'vue'
import { useRoute, RouterLink } from 'vue-router'
import { useProjectStore } from '@/stores/project'
import {
  connectGoogleCalendar,
  createTaskCalendarEvent,
  deleteTaskCalendarEvent,
  hasValidGoogleCalendarConnection,
  preloadCalendar,
  selectedGoogleCalendarId,
  updateTaskCalendarEvent,
} from '@/services/googleCalendar'
import {
  Plus,
  CheckCircle2,
  Circle,
  Clock,
  ArrowLeft,
  Archive,
  Flag,
  X,
  ListTodo,
  Loader2,
  CheckCheck,
  Trash2,
  Sparkles,
  Timer,
  Play,
  RotateCcw,
  Check,
  GripVertical,
  CalendarDays,
  Pencil,
  FileText,
} from 'lucide-vue-next'

const route = useRoute()
const store = useProjectStore()
const projectId = route.params.id

const project = computed(() => store.projects.find((p) => p.id === projectId))
const projectTasks = computed(() => store.tasks.filter((t) => t.projectId === projectId))
const progress = computed(() => store.getProjectProgress(projectId))

const tasksByColumn = computed(() => {
  const groups = { todo: [], 'in-progress': [], done: [] }
  for (const task of projectTasks.value) {
    if (groups[task.status]) groups[task.status].push(task)
  }
  return groups
})

const isTaskModalOpen = ref(false)
const newTask = ref({ title: '', notes: '', priority: 'medium' })
const draggingTaskId = ref(null)
const dragOverColumn = ref(null)
const progressDrafts = reactive({})
const taskSyncNotice = ref('')
const isAddingTask = ref(false)
const activeNoteTaskId = ref(null)
const noteDraft = ref('')
const isSavingNote = ref(false)
const dueDateEditorId = ref(null)
const dueDateDraft = ref('')
const isSyncingDueDate = ref(false)

async function handleAddTask() {
  if (!newTask.value.title.trim() || isAddingTask.value) return
  taskSyncNotice.value = ''
  isAddingTask.value = true
  try {
    const taskId = await store.addTask({ ...newTask.value, projectId })
    if (!taskId) {
      taskSyncNotice.value = store.error
        ? `Task was not saved: ${store.error}`
        : 'Task was not saved. Check your connection and try again.'
      return
    }

    isTaskModalOpen.value = false
    newTask.value = { title: '', notes: '', priority: 'medium' }
  } catch (error) {
    taskSyncNotice.value = `Task was not saved: ${error.message}`
  } finally {
    isAddingTask.value = false
  }
}

function startDueDateEdit(task) {
  taskSyncNotice.value = ''
  dueDateEditorId.value = task.id
  dueDateDraft.value = task.dueDate || ''
  preloadCalendar()
}

function cancelDueDateEdit() {
  dueDateEditorId.value = null
  dueDateDraft.value = ''
}

async function saveDueDate(task) {
  const date = dueDateDraft.value
  if (!date) {
    taskSyncNotice.value = 'Pick a due date before saving.'
    return
  }
  if (isSyncingDueDate.value) return

  isSyncingDueDate.value = true
  taskSyncNotice.value = ''

  let calendarReady = hasValidGoogleCalendarConnection()
  if (!calendarReady) {
    try {
      await connectGoogleCalendar()
      calendarReady = true
    } catch {
      calendarReady = false
    }
  }

  const saved = await store.updateTask(task.id, { dueDate: date })
  if (!saved) {
    taskSyncNotice.value = `Due date was not saved: ${store.error}`
    isSyncingDueDate.value = false
    return
  }

  dueDateEditorId.value = null
  dueDateDraft.value = ''

  if (!calendarReady) {
    taskSyncNotice.value =
      'Due date saved. Connect Google Calendar when prompted to sync it to your calendar.'
    isSyncingDueDate.value = false
    return
  }

  try {
    const updatedTask = { ...task, dueDate: date }
    const event = task.googleCalendarEventId
      ? await updateTaskCalendarEvent(updatedTask, date)
      : await createTaskCalendarEvent(updatedTask)

    if (!event?.id) throw new Error('Google Calendar did not return an event.')

    const linked = await store.updateTask(task.id, {
      googleCalendarEventId: event.id,
      googleCalendarId: event.calendarId || selectedGoogleCalendarId(),
    })
    taskSyncNotice.value = linked
      ? 'Due date saved and synced to Google Calendar.'
      : 'Due date saved, but its Google Calendar link could not be stored. Use Sync tasks in Calendar to repair it.'
  } catch (error) {
    taskSyncNotice.value = `Due date saved, but Google Calendar sync failed: ${error.message}.`
  } finally {
    isSyncingDueDate.value = false
  }
}

async function handleDeleteTask(task) {
  taskSyncNotice.value = ''
  if (task.googleCalendarEventId) {
    try {
      if (!hasValidGoogleCalendarConnection()) await connectGoogleCalendar()
      await deleteTaskCalendarEvent(task)
    } catch (error) {
      taskSyncNotice.value = `Task kept. Could not remove its Google Calendar event: ${error.message}`
      return
    }
  }
  const deleted = await store.deleteTask(task.id)
  if (!deleted) taskSyncNotice.value = `Google Calendar event removed, but Firestore could not delete the task: ${store.error}`
}

function openTaskModal() {
  newTask.value = { title: '', notes: '', priority: 'medium' }
  isTaskModalOpen.value = true
}

function startNoteEdit(task) {
  taskSyncNotice.value = ''
  activeNoteTaskId.value = task.id
  noteDraft.value = task.notes || ''
}

function cancelNoteEdit() {
  activeNoteTaskId.value = null
  noteDraft.value = ''
}

async function saveTaskNote(task) {
  if (isSavingNote.value) return
  isSavingNote.value = true
  taskSyncNotice.value = ''
  const saved = await store.updateTask(task.id, { notes: noteDraft.value.trim() })
  if (saved) {
    cancelNoteEdit()
  } else {
    taskSyncNotice.value = `Note was not saved: ${store.error}`
  }
  isSavingNote.value = false
}

function parseNoteLinks(text) {
  const parts = []
  const urlPattern = /(https?:\/\/|www\.)[^\s<>"']+/gi
  let cursor = 0
  let match

  while ((match = urlPattern.exec(text)) !== null) {
    let displayUrl = match[0].replace(/[.,!?;:]+$/, '')
    while (
      displayUrl.endsWith(')') &&
      (displayUrl.match(/\(/g) || []).length < (displayUrl.match(/\)/g) || []).length
    ) {
      displayUrl = displayUrl.slice(0, -1)
    }

    if (!displayUrl) continue
    if (match.index > cursor) parts.push({ text: text.slice(cursor, match.index) })

    const url = /^www\./i.test(displayUrl) ? `https://${displayUrl}` : displayUrl
    try {
      const parsedUrl = new URL(url)
      parts.push({
        text: displayUrl,
        href: ['http:', 'https:'].includes(parsedUrl.protocol) ? parsedUrl.href : null,
      })
    } catch {
      parts.push({ text: displayUrl })
    }

    cursor = match.index + displayUrl.length
  }

  if (cursor < text.length) parts.push({ text: text.slice(cursor) })
  return parts.length ? parts : [{ text }]
}

function formatTaskNote(note) {
  const blocks = []
  let listBlock = null

  String(note || '')
    .split(/\r?\n/)
    .forEach((rawLine, index) => {
      const line = rawLine.trim()
      if (!line) {
        listBlock = null
        return
      }

      const bullet = line.match(/^[-*]\s+(.+)$/)
      if (bullet) {
        if (!listBlock) {
          listBlock = { id: `list-${index}`, type: 'list', items: [] }
          blocks.push(listBlock)
        }
        listBlock.items.push({ id: index, parts: parseNoteLinks(bullet[1]) })
        return
      }

      listBlock = null
      blocks.push({ id: `paragraph-${index}`, type: 'paragraph', parts: parseNoteLinks(line) })
    })

  return blocks
}

function displayProgress(task) {
  return progressDrafts[task.id] ?? task.progress ?? 0
}

function sliderStyle(task) {
  const value = displayProgress(task)
  return { background: `linear-gradient(to right, #0ea5e9 ${value}%, #e0f2fe ${value}%)` }
}

function onProgressInput(task, event) {
  progressDrafts[task.id] = Number(event.target.value)
}

async function commitProgress(task, event) {
  if (!task.dueDate) {
    delete progressDrafts[task.id]
    taskSyncNotice.value = 'Set a due date before changing progress on this task.'
    startDueDateEdit(task)
    return
  }
  const value = Number(event.target.value)
  progressDrafts[task.id] = value
  if (value >= 100) {
    await store.updateTask(task.id, { status: 'done', progress: 100 })
  } else {
    await store.updateTask(task.id, { progress: value })
  }
}

// Clear local drafts once Firestore confirms the new value.
watch(projectTasks, (list) => {
  for (const task of list) {
    if (progressDrafts[task.id] !== undefined && (task.progress ?? 0) === progressDrafts[task.id]) {
      delete progressDrafts[task.id]
    }
  }
})

async function moveTaskTo(task, status) {
  if (task.status === status) return
  if (status !== 'todo' && !task.dueDate) {
    taskSyncNotice.value = 'Set a due date before starting or completing this task.'
    startDueDateEdit(task)
    return
  }
  const current = task.progress ?? 0

  if (status === 'todo') {
    await store.updateTask(task.id, { status: 'todo', progress: 0 })
  } else if (status === 'done') {
    await store.updateTask(task.id, { status: 'done', progress: 100 })
  } else {
    const nextProgress = current >= 100 ? 95 : current
    await store.updateTask(task.id, { status: 'in-progress', progress: nextProgress })
  }
}

function onDragStart(task, event) {
  draggingTaskId.value = task.id
  event.dataTransfer.effectAllowed = 'move'
  event.dataTransfer.setData('text/plain', task.id)
}

function onDragOver(columnId, event) {
  event.preventDefault()
  event.dataTransfer.dropEffect = 'move'
  dragOverColumn.value = columnId
}

function onDrop(columnId, event) {
  event.preventDefault()
  const taskId = event.dataTransfer.getData('text/plain') || draggingTaskId.value
  const task = projectTasks.value.find((t) => t.id === taskId)
  dragOverColumn.value = null
  draggingTaskId.value = null
  if (task) moveTaskTo(task, columnId)
}

function onDragEnd() {
  dragOverColumn.value = null
  draggingTaskId.value = null
}

const columns = [
  {
    id: 'todo',
    label: 'To Do',
    hint: 'Add a task, then set a due date to start it',
    icon: ListTodo,
    iconWrap: 'bg-slate-100 text-slate-500',
    count: 'bg-slate-100 text-slate-600',
  },
  {
    id: 'in-progress',
    label: 'In Progress',
    hint: 'Drop a task here, then set its progress',
    icon: Loader2,
    iconWrap: 'bg-sky-50 text-sky-500',
    count: 'bg-sky-100 text-sky-600',
  },
  {
    id: 'done',
    label: 'Done',
    hint: 'Tasks land here automatically at 100%',
    icon: CheckCheck,
    iconWrap: 'bg-emerald-50 text-emerald-500',
    count: 'bg-emerald-100 text-emerald-600',
  },
]

const priorityMeta = {
  low: { label: 'Low', dot: 'bg-slate-400', pill: 'bg-slate-100 text-slate-600' },
  medium: { label: 'Medium', dot: 'bg-amber-400', pill: 'bg-amber-100 text-amber-700' },
  high: { label: 'High', dot: 'bg-red-500', pill: 'bg-red-100 text-red-700' },
}

const priorityOptions = [
  { value: 'low', label: 'Low', dot: 'bg-slate-400' },
  { value: 'medium', label: 'Medium', dot: 'bg-amber-400' },
  { value: 'high', label: 'High', dot: 'bg-red-500' },
]

function isOverdue(task) {
  const today = new Date().toLocaleDateString('en-CA')
  return task.dueDate && task.dueDate < today && task.status !== 'done'
}
</script>

<template>
  <div v-if="!project" class="mx-auto max-w-7xl text-center py-16">
    <p class="text-lg font-semibold text-gray-700">Project not found.</p>
    <RouterLink
      to="/projects"
      class="mt-3 inline-flex items-center gap-1 text-sm font-medium text-brand"
    >
      <ArrowLeft class="h-4 w-4" /> Back to projects
    </RouterLink>
  </div>

  <div v-else class="mx-auto w-full max-w-7xl space-y-6">
    <!-- Project Header -->
    <div
      class="animate-fade-up overflow-hidden rounded-2xl border border-gray-100 bg-white shadow-sm"
    >
      <div
        class="h-1.5 w-full"
        :style="{ background: `linear-gradient(90deg, ${project.color}, ${project.color}66)` }"
      ></div>
      <div class="flex flex-col justify-between gap-5 p-5 sm:p-6 lg:flex-row lg:items-center">
        <div class="min-w-0">
          <RouterLink
            to="/projects"
            class="group mb-2 inline-flex items-center gap-1 text-xs font-medium text-gray-400 transition hover:text-brand"
          >
            <ArrowLeft class="h-3.5 w-3.5 transition-transform group-hover:-translate-x-0.5" />
            All projects
          </RouterLink>
          <div class="flex items-center gap-3">
            <div
              class="flex h-11 w-11 flex-shrink-0 items-center justify-center rounded-xl text-white shadow-sm"
              :style="{ backgroundColor: project.color }"
            >
              <ListTodo class="h-5 w-5" />
            </div>
            <div class="min-w-0">
              <h2 class="truncate text-2xl font-bold tracking-tight text-gray-900">
                {{ project.name }}
              </h2>
              <p class="mt-0.5 line-clamp-1 text-sm text-gray-500">
                {{ project.description || 'No description' }}
              </p>
            </div>
          </div>
        </div>

        <div class="flex flex-wrap items-center gap-3">
          <div class="min-w-[140px] flex-1 rounded-xl bg-gray-50 p-3 sm:flex-none">
            <div class="flex items-center justify-between text-xs">
              <span class="font-medium text-gray-500">Progress</span>
              <span class="font-bold text-brand">{{ progress }}%</span>
            </div>
            <div class="mt-1.5 h-2 overflow-hidden rounded-full bg-gray-200">
              <div
                class="progress-shimmer h-full rounded-full bg-linear-to-r from-cyan-400 to-blue-600 transition-all duration-700"
                :style="{ width: `${progress}%` }"
              ></div>
            </div>
          </div>
          <button
            @click="store.toggleArchive(projectId)"
            class="inline-flex items-center gap-2 rounded-xl border border-gray-200 px-3.5 py-2 text-sm font-medium text-gray-600 transition hover:bg-gray-50 active:scale-95"
          >
            <Archive class="h-4 w-4" />
            {{ project.archived ? 'Unarchive' : 'Archive' }}
          </button>
          <button
            @click="openTaskModal"
            class="group inline-flex items-center gap-2 rounded-xl bg-brand px-3.5 py-2 text-sm font-semibold text-white shadow-sm transition hover:bg-brand-hover active:scale-95"
          >
            <Plus class="h-4 w-4 transition-transform group-hover:rotate-90" />
            Add Task
          </button>
        </div>
      </div>
    </div>

    <div v-if="taskSyncNotice" class="rounded-xl border border-blue-100 bg-blue-50 px-4 py-3 text-sm text-blue-800">
      <span>{{ taskSyncNotice }}</span>
    </div>

    <!-- Flow hint -->
    <div
      class="animate-fade-up flex items-start gap-2.5 rounded-xl border border-brand/15 bg-brand-soft/70 px-4 py-2.5 text-xs leading-relaxed text-brand"
      style="animation-delay: 60ms"
    >
      <GripVertical class="mt-0.5 h-4 w-4 flex-shrink-0" />
      <span>
        New tasks start in <strong>To Do</strong> without a due date. Set one on the card to unlock
        starting or dragging it to <strong>In Progress</strong>. Due dates sync an all-day event to
        <strong>Google Calendar</strong>, and reaching <strong>100%</strong> moves the task to
        <strong>Done</strong>.
      </span>
    </div>

    <!-- Kanban Board -->
    <div class="grid grid-cols-1 gap-5 lg:grid-cols-3">
      <div
        v-for="(col, idx) in columns"
        :key="col.id"
        class="animate-fade-up flex flex-col overflow-hidden rounded-2xl border bg-white shadow-sm transition-all duration-200 lg:h-[600px]"
        :class="
          dragOverColumn === col.id ? 'border-brand/50 ring-2 ring-brand/20' : 'border-gray-100'
        "
        :style="{ animationDelay: `${100 + idx * 80}ms` }"
        @dragover="onDragOver(col.id, $event)"
        @drop="onDrop(col.id, $event)"
      >
        <div class="flex items-center justify-between border-b border-gray-100 p-4">
          <div class="flex items-center gap-2.5">
            <div class="flex h-8 w-8 items-center justify-center rounded-lg" :class="col.iconWrap">
              <component :is="col.icon" class="h-4 w-4" />
            </div>
            <h3 class="font-semibold text-gray-700">{{ col.label }}</h3>
          </div>
          <span class="rounded-full px-2.5 py-0.5 text-xs font-semibold" :class="col.count">
            {{ tasksByColumn[col.id].length }}
          </span>
        </div>

        <div class="flex-1 space-y-3 overflow-y-auto p-3">
          <TransitionGroup name="task" tag="div" class="relative space-y-3">
            <div
              v-for="task in tasksByColumn[col.id]"
              :key="task.id"
              class="group rounded-xl border border-gray-200 bg-white shadow-sm transition-all duration-200 hover:border-brand/30 hover:shadow-md"
              :class="{
                'opacity-40': draggingTaskId === task.id,
                'bg-emerald-50/30': task.status === 'done',
              }"
            >
              <!-- Draggable area -->
              <div
                draggable="true"
                class="flex cursor-grab items-start gap-2.5 p-3.5 pb-2 active:cursor-grabbing"
                title="Drag to move"
                @dragstart="onDragStart(task, $event)"
                @dragend="onDragEnd"
              >
                <div class="mt-0.5 flex-shrink-0">
                  <CheckCircle2 v-if="task.status === 'done'" class="h-5 w-5 text-emerald-500" />
                  <Timer v-else-if="task.status === 'in-progress'" class="h-5 w-5 text-sky-500" />
                  <Circle v-else class="h-5 w-5 text-gray-300" />
                </div>

                <div class="min-w-0 flex-1">
                  <p
                    class="text-sm font-medium text-gray-800 transition-colors"
                    :class="{ 'line-through text-gray-400': task.status === 'done' }"
                  >
                    {{ task.title }}
                  </p>
                  <div class="mt-2 flex flex-wrap items-center gap-1.5">
                    <span
                      class="inline-flex items-center gap-1 rounded-full px-2 py-0.5 text-[11px] font-semibold"
                      :class="priorityMeta[task.priority]?.pill || priorityMeta.medium.pill"
                    >
                      <span
                        class="h-1.5 w-1.5 rounded-full"
                        :class="priorityMeta[task.priority]?.dot || priorityMeta.medium.dot"
                      ></span>
                      {{ priorityMeta[task.priority]?.label || 'Medium' }}
                    </span>
                    <button
                      v-if="task.dueDate"
                      type="button"
                      @click="startDueDateEdit(task)"
                      class="inline-flex items-center gap-1 rounded-full px-2 py-0.5 text-[11px] font-medium transition hover:ring-2 hover:ring-brand/20"
                      :class="
                        isOverdue(task) ? 'bg-red-50 text-red-600' : 'bg-gray-50 text-gray-500'
                      "
                      title="Edit due date"
                    >
                      <Clock class="h-3 w-3" />
                      {{ task.dueDate }}
                      <Pencil class="h-2.5 w-2.5 opacity-60" />
                    </button>
                    <button
                      v-else
                      type="button"
                      @click="startDueDateEdit(task)"
                      class="inline-flex items-center gap-1 rounded-full border border-dashed border-amber-300 bg-amber-50 px-2 py-0.5 text-[11px] font-semibold text-amber-700 transition hover:bg-amber-100"
                      title="A due date is required before starting this task"
                    >
                      <CalendarDays class="h-3 w-3" />
                      Set due date
                    </button>
                  </div>
                </div>

              </div>

              <!-- Task notes -->
              <section
                class="mx-3.5 mb-3 rounded-xl border p-3.5"
                :class="
                  task.notes
                    ? 'border-amber-200 bg-amber-50'
                    : 'border-gray-200 bg-gray-50/60'
                "
              >
                <div class="flex items-start gap-3">
                  <div
                    class="mt-0.5 flex h-8 w-8 flex-shrink-0 items-center justify-center rounded-lg"
                    :class="
                      task.notes ? 'bg-amber-100 text-amber-700' : 'bg-white text-gray-500'
                    "
                  >
                    <FileText class="h-4 w-4" />
                  </div>
                  <div class="min-w-0 flex-1">
                    <p class="text-xs font-semibold uppercase tracking-wide text-amber-700">
                      Task note
                    </p>
                    <div
                      v-if="task.notes && activeNoteTaskId !== task.id"
                      class="mt-2 space-y-2.5 break-words text-sm leading-6 text-gray-700"
                    >
                      <template v-for="block in formatTaskNote(task.notes)" :key="block.id">
                        <ul
                          v-if="block.type === 'list'"
                          class="list-disc space-y-1 pl-5 marker:text-amber-600"
                        >
                          <li
                            v-for="item in block.items"
                            :key="item.id"
                            class="whitespace-pre-wrap break-words pl-1"
                          >
                            <template v-for="(part, index) in item.parts" :key="index">
                              <a
                                v-if="part.href"
                                :href="part.href"
                                target="_blank"
                                rel="noopener noreferrer"
                                class="break-all font-medium text-brand underline decoration-brand/40 underline-offset-2 hover:decoration-brand"
                              >{{ part.text }}</a>
                              <span v-else>{{ part.text }}</span>
                            </template>
                          </li>
                        </ul>
                        <p
                          v-else
                          class="whitespace-pre-wrap break-words"
                        >
                          <template v-for="(part, index) in block.parts" :key="index">
                            <a
                              v-if="part.href"
                              :href="part.href"
                              target="_blank"
                              rel="noopener noreferrer"
                              class="break-all font-medium text-brand underline decoration-brand/40 underline-offset-2 hover:decoration-brand"
                            >{{ part.text }}</a>
                            <span v-else>{{ part.text }}</span>
                          </template>
                        </p>
                      </template>
                    </div>
                    <p
                      v-else-if="activeNoteTaskId !== task.id"
                      class="mt-1 text-xs leading-5 text-gray-500"
                    >
                      Keep reminders and useful details with this task.
                    </p>
                  </div>
                  <button
                    v-if="activeNoteTaskId !== task.id"
                    type="button"
                    @click="startNoteEdit(task)"
                    :aria-label="
                      task.notes ? `Edit note for ${task.title}` : `Add note to ${task.title}`
                    "
                    class="inline-flex min-h-8 flex-shrink-0 items-center gap-1.5 rounded-lg border border-gray-200 bg-white px-2.5 text-xs font-semibold text-gray-700 shadow-sm transition hover:border-brand/30 hover:text-brand focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-brand/30"
                  >
                    <Pencil v-if="task.notes" class="h-3.5 w-3.5" />
                    <Plus v-else class="h-3.5 w-3.5" />
                    {{ task.notes ? 'Edit' : 'Add note' }}
                  </button>
                </div>

                <div
                  v-if="activeNoteTaskId === task.id"
                  class="mt-3 border-t border-amber-200 pt-3"
                >
                  <label
                    class="mb-1.5 block text-xs font-semibold text-gray-700"
                    :for="`task-note-${task.id}`"
                  >
                    Edit task note
                  </label>
                  <textarea
                    :id="`task-note-${task.id}`"
                    v-model="noteDraft"
                    maxlength="2000"
                    rows="4"
                    placeholder="Add reminders, context, or follow-up details..."
                    class="min-h-28 w-full resize-y rounded-lg border border-gray-200 bg-white px-3 py-2.5 text-sm leading-6 text-gray-700 outline-none transition placeholder:text-gray-400 focus:border-brand/50 focus:ring-4 focus:ring-brand/10"
                  ></textarea>
                  <div class="mt-2 flex flex-wrap items-center justify-between gap-2">
                    <p class="text-xs leading-5 text-gray-500">
                      Start a line with “- ” for a bullet. URLs become clickable.
                    </p>
                    <p class="text-xs text-gray-500" aria-live="polite">
                      {{ noteDraft.length }}/2000
                    </p>
                  </div>
                  <div class="mt-3 flex justify-end gap-2">
                    <button
                      type="button"
                      @click="cancelNoteEdit"
                      :disabled="isSavingNote"
                      class="min-h-9 rounded-lg px-3 text-xs font-medium text-gray-600 transition hover:bg-white disabled:opacity-50"
                    >
                      Cancel
                    </button>
                    <button
                      type="button"
                      @click="saveTaskNote(task)"
                      :disabled="isSavingNote || noteDraft.length > 2000"
                      class="min-h-9 rounded-lg bg-brand px-3.5 text-xs font-semibold text-white shadow-sm transition hover:bg-brand-hover focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-brand/40 focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50"
                    >
                      {{ isSavingNote ? 'Saving…' : 'Save note' }}
                    </button>
                  </div>
                </div>
              </section>

              <!-- Due date editor -->
              <div
                v-if="dueDateEditorId === task.id"
                class="mx-3.5 mb-2 rounded-lg border border-brand/20 bg-brand-soft/50 p-2.5"
              >
                <label
                  class="text-[10px] font-semibold uppercase tracking-wide text-brand"
                  :for="`due-date-${task.id}`"
                >
                  Due date
                </label>
                <div class="mt-1.5 flex items-center gap-1.5">
                  <input
                    :id="`due-date-${task.id}`"
                    v-model="dueDateDraft"
                    type="date"
                    :disabled="isSyncingDueDate"
                    class="min-w-0 flex-1 rounded-lg border border-brand/20 bg-white px-2 py-1.5 text-xs text-gray-700 outline-none focus:border-brand/50"
                  />
                  <button
                    type="button"
                    @click="saveDueDate(task)"
                    :disabled="!dueDateDraft || isSyncingDueDate"
                    class="inline-flex items-center gap-1 rounded-lg bg-brand px-2 py-1.5 text-[11px] font-semibold text-white transition hover:bg-brand-hover disabled:cursor-not-allowed disabled:opacity-50"
                  >
                    <Loader2 v-if="isSyncingDueDate" class="h-3 w-3 animate-spin" />
                    <Check v-else class="h-3 w-3" />
                    {{ isSyncingDueDate ? 'Saving…' : 'Save' }}
                  </button>
                  <button
                    type="button"
                    @click="cancelDueDateEdit"
                    :disabled="isSyncingDueDate"
                    class="rounded-lg px-1.5 py-1 text-[11px] font-medium text-gray-500 transition hover:bg-white disabled:opacity-50"
                  >
                    Cancel
                  </button>
                </div>
                <p class="mt-1 text-[10px] font-medium text-brand/70">
                  Saved to Firestore and synced to Google Calendar when connected.
                </p>
              </div>

              <!-- Progress control (In Progress only) -->
              <div v-if="task.status === 'in-progress'" class="px-3.5 pb-2">
                <div class="rounded-lg bg-sky-50/70 p-2.5">
                  <div
                    class="flex items-center justify-between text-[11px] font-semibold text-sky-700"
                  >
                    <span>Progress</span>
                    <span class="tabular-nums">{{ displayProgress(task) }}%</span>
                  </div>
                  <input
                    type="range"
                    min="0"
                    max="100"
                    step="5"
                    :value="displayProgress(task)"
                    class="progress-slider mt-2 w-full"
                    aria-label="Task progress"
                    :style="sliderStyle(task)"
                    :disabled="!task.dueDate"
                    @input="onProgressInput(task, $event)"
                    @change="commitProgress(task, $event)"
                  />
                  <p class="mt-1.5 text-[10px] font-medium text-sky-600/70">
                    {{
                      task.dueDate
                        ? 'Reaches 100% → moves to Done'
                        : 'Set a due date to enable progress'
                    }}
                  </p>
                </div>
              </div>

              <!-- Actions -->
              <div
                class="flex items-center justify-between gap-2 border-t border-gray-100 px-3.5 py-2"
              >
                <span class="text-[10px] font-semibold uppercase tracking-wide text-gray-400">
                  {{ col.label }}
                </span>
                <div class="flex items-center gap-1.5">
                  <button
                    @click="handleDeleteTask(task)"
                    class="rounded-md p-1 text-gray-300 transition hover:bg-red-50 hover:text-red-500"
                    title="Delete task"
                  >
                    <Trash2 class="h-3.5 w-3.5" />
                  </button>
                  <button
                    v-if="task.status === 'todo'"
                    @click="moveTaskTo(task, 'in-progress')"
                    class="inline-flex items-center gap-1 rounded-md bg-sky-50 px-2 py-1 text-[11px] font-semibold text-sky-600 transition hover:bg-sky-100 active:scale-95 disabled:cursor-not-allowed disabled:opacity-50 disabled:hover:bg-sky-50"
                    :disabled="!task.dueDate"
                    :title="task.dueDate ? 'Start working on this task' : 'Set a due date first'"
                  >
                    <Play class="h-3 w-3" /> Start
                  </button>
                  <button
                    v-else-if="task.status === 'in-progress'"
                    @click="moveTaskTo(task, 'done')"
                    class="inline-flex items-center gap-1 rounded-md bg-emerald-50 px-2 py-1 text-[11px] font-semibold text-emerald-600 transition hover:bg-emerald-100 active:scale-95 disabled:cursor-not-allowed disabled:opacity-50 disabled:hover:bg-emerald-50"
                    :disabled="!task.dueDate"
                    :title="task.dueDate ? 'Mark as done' : 'Set a due date first'"
                  >
                    <Check class="h-3 w-3" /> Complete
                  </button>
                  <button
                    v-else
                    @click="moveTaskTo(task, 'todo')"
                    class="inline-flex items-center gap-1 rounded-md bg-gray-100 px-2 py-1 text-[11px] font-semibold text-gray-600 transition hover:bg-gray-200 active:scale-95"
                    title="Move back to To Do"
                  >
                    <RotateCcw class="h-3 w-3" /> Reopen
                  </button>
                </div>
              </div>
            </div>
          </TransitionGroup>

          <div
            v-if="tasksByColumn[col.id].length === 0"
            class="flex flex-col items-center justify-center rounded-xl border border-dashed border-gray-200 px-4 py-10 text-center"
          >
            <Sparkles class="h-6 w-6 text-gray-300" />
            <p class="mt-2 text-xs font-medium text-gray-400">{{ col.hint }}</p>
          </div>
        </div>

        <div class="border-t border-gray-100 p-3">
          <button
            v-if="col.id === 'todo'"
            @click="openTaskModal"
            class="flex w-full items-center justify-center gap-1.5 rounded-lg py-2 text-sm font-medium text-gray-500 transition hover:bg-brand-soft hover:text-brand"
          >
            <Plus class="h-4 w-4" /> Add Task
          </button>
          <p v-else class="py-1.5 text-center text-[11px] font-medium text-gray-400">
            {{
              col.id === 'in-progress'
                ? 'Drag a card here · set progress to advance'
                : 'Completed tasks appear here at 100%'
            }}
          </p>
        </div>
      </div>
    </div>

    <!-- Add Task Modal -->
    <Transition name="modal">
      <div
        v-if="isTaskModalOpen"
        class="fixed inset-0 z-50 flex items-center justify-center bg-slate-900/40 p-4 backdrop-blur-sm"
        @click.self="isTaskModalOpen = false"
      >
        <div class="modal-panel w-full max-w-md rounded-2xl bg-white p-6 shadow-2xl">
          <div class="flex items-start justify-between">
            <div>
              <h3 class="text-lg font-bold text-gray-900">Add Task</h3>
              <p class="mt-0.5 text-sm text-gray-500">
                New tasks start in To Do. Set a due date on the card when you're ready to begin.
              </p>
            </div>
            <button
              @click="isTaskModalOpen = false"
              class="rounded-lg p-1.5 text-gray-400 transition hover:bg-gray-100 hover:text-gray-600"
            >
              <X class="h-5 w-5" />
            </button>
          </div>

          <div class="mt-5 space-y-4">
            <div>
              <label
                class="mb-1.5 block text-xs font-semibold uppercase tracking-wide text-gray-500"
              >
                Task Title
              </label>
              <input
                v-model="newTask.title"
                placeholder="e.g. Design the landing page"
                class="w-full rounded-xl border border-gray-200 px-3.5 py-2.5 text-sm outline-none transition-all focus:border-brand/40 focus:ring-4 focus:ring-brand/10"
              />
            </div>
            <div>
              <label
                class="mb-1.5 block text-xs font-semibold uppercase tracking-wide text-gray-500"
                for="new-task-notes"
              >
                Notes <span class="font-normal normal-case">(optional)</span>
              </label>
              <textarea
                id="new-task-notes"
                v-model="newTask.notes"
                maxlength="2000"
                rows="3"
                placeholder="Add details or reminders for this task..."
                class="w-full resize-y rounded-xl border border-gray-200 px-3.5 py-2.5 text-sm outline-none transition-all focus:border-brand/40 focus:ring-4 focus:ring-brand/10"
              ></textarea>
            </div>
            <div>
              <label
                class="mb-2 flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wide text-gray-500"
              >
                <Flag class="h-3.5 w-3.5" /> Priority
              </label>
              <div class="grid grid-cols-3 gap-2">
                <button
                  v-for="opt in priorityOptions"
                  :key="opt.value"
                  type="button"
                  @click="newTask.priority = opt.value"
                  class="flex items-center justify-center gap-1.5 rounded-xl border px-3 py-2 text-sm font-medium transition"
                  :class="
                    newTask.priority === opt.value
                      ? 'border-brand/40 bg-brand-soft text-brand'
                      : 'border-gray-200 text-gray-600 hover:bg-gray-50'
                  "
                >
                  <span class="h-1.5 w-1.5 rounded-full" :class="opt.dot"></span>
                  {{ opt.label }}
                </button>
              </div>
            </div>
          </div>

          <div class="mt-6 flex justify-end gap-3">
            <button
              @click="isTaskModalOpen = false"
              class="rounded-xl px-4 py-2 text-sm font-medium text-gray-600 transition hover:bg-gray-100"
            >
              Cancel
            </button>
            <button
              @click="handleAddTask"
              class="inline-flex items-center gap-2 rounded-xl bg-brand px-4 py-2 text-sm font-semibold text-white shadow-sm transition hover:bg-brand-hover active:scale-95 disabled:opacity-50"
              :disabled="!newTask.title.trim() || isAddingTask"
            >
              <Loader2 v-if="isAddingTask" class="h-4 w-4 animate-spin" />
              <Plus v-else class="h-4 w-4" />
              {{ isAddingTask ? 'Saving…' : 'Add Task' }}
            </button>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>
