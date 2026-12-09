<script setup lang="ts">
import { computed } from "vue";
import { useI18n } from "vue-i18n";
import { ArrowRight, Code2, Database, DatabaseZap, Download, FilePlus2, History, Plus, Search, Settings2, ShieldCheck, Sparkles, Table2 } from "@lucide/vue";
import DatabaseIcon from "@/components/icons/DatabaseIcon.vue";
import AppLogo from "@/components/icons/AppLogo.vue";
import LightDropdown from "@/components/ui/LightDropdown.vue";
import TruncatedTextTooltip from "@/components/ui/TruncatedTextTooltip.vue";
import { connectionDriverLabel, connectionIconType, connectionRedactedNameLabel, connectionRedactedOptionSubtitle } from "@/lib/connection/connectionPresentation";
import { displayAppVersion } from "@/lib/app/promotedBuild";
import type { WelcomePageMode } from "@/stores/settingsStore";
import type { ConnectionConfig } from "@/types/database";

export interface WelcomeSavedSqlHistoryItem {
  id: string;
  name: string;
  connectionName: string;
  database?: string;
  folderName?: string;
  openCount?: number;
}

defineProps<{
  connectionStats: { total: number; connected: number; types: number };
  recentConnections: ConnectionConfig[];
  savedSqlHistoryItems: WelcomeSavedSqlHistoryItem[];
  welcomePageMode: WelcomePageMode;
  appVersion: string;
  canNewQuery: boolean;
}>();

const emit = defineEmits<{
  "open-connection-query": [connectionId: string];
  "open-saved-sql": [fileId: string];
  "new-connection": [];
  "new-query": [];
  "show-history": [];
  "import-config": [source: ImportSource];
  "open-github": [];
  "open-mcp-guide": [];
  "open-website": [];
  "open-settings": [];
}>();

type ImportSource = "dbx" | "navicat" | "dbeaver" | "datagrip" | "sqlark" | "rdm" | "another-redis";

const { t } = useI18n();

const importSourceItems = computed(() => [
  { value: "dbx", label: t("sidebar.importDbx") },
  { value: "navicat", label: t("sidebar.importNavicat") },
  { value: "dbeaver", label: t("sidebar.importDbeaver") },
  { value: "datagrip", label: t("sidebar.importDatagrip") },
  { value: "sqlark", label: t("sidebar.importSqlark"), tooltip: "SQLark" },
  { value: "rdm", label: t("sidebar.importRdm"), tooltip: "RedisDesktopManager" },
  { value: "another-redis", label: t("sidebar.importAnotherRedis"), tooltip: "Another Redis Desktop Manager" },
]);

function selectImportSource(source: string) {
  emit("import-config", source as ImportSource);
}

function welcomeConnectionSubtitle(connection: ConnectionConfig): string {
  return connectionRedactedOptionSubtitle(connection) || connectionDriverLabel(connection);
}
</script>

<template>
  <div data-welcome-screen class="min-w-0 flex-1 overflow-x-hidden overflow-y-auto bg-background">
    <div v-if="welcomePageMode !== 'workspace'" class="welcome-intro-shell flex min-h-full w-full min-w-0 flex-col @container">
      <div class="welcome-intro mx-auto flex w-full min-w-0 max-w-5xl flex-1 flex-col justify-center px-4 py-8 @3xs:px-6 @2xl:px-8 @2xl:py-10">
        <div class="welcome-intro-hero relative overflow-hidden rounded-none border border-input px-5 py-7 @3xs:px-6 @2xl:px-10 @2xl:py-12 @4xl:py-14">
          <div class="welcome-intro-topbar pointer-events-none absolute inset-x-0 top-0 h-[3px] bg-primary" aria-hidden="true" />
          <div class="relative max-w-2xl">
            <div class="flex flex-col items-start gap-2.5 @3xs:flex-row @3xs:items-center @3xs:gap-3">
              <div class="flex h-11 w-11 shrink-0 items-center justify-center rounded-none border border-input bg-background p-1"><AppLogo class="h-full w-full object-contain" /></div>
              <div class="font-mono text-[10px] font-semibold uppercase tracking-[0.2em] text-primary @2xl:text-[11px] @2xl:tracking-[0.24em]">// {{ t("welcome.introEyebrow") }}</div>
            </div>
            <h1 class="mt-5 text-2xl font-bold tracking-tight @3xs:mt-6 @2xl:text-4xl @4xl:text-5xl">{{ t("welcome.introTitle") }}</h1>
            <p class="mt-3 max-w-xl text-xs leading-5 text-muted-foreground @2xl:text-sm @2xl:leading-6 @4xl:text-base">{{ t("welcome.introDescription") }}</p>
            <div class="mt-6 flex flex-wrap items-center gap-3 @2xl:mt-8">
              <button
                type="button"
                class="welcome-primary-cta inline-flex h-10 items-center gap-2 rounded-none border border-primary bg-primary px-5 font-mono text-xs font-semibold uppercase tracking-wider text-primary-foreground transition-all hover:bg-primary/90 active:translate-x-[1px] active:translate-y-[1px]"
                @click="emit('new-connection')"
              >
                <Plus class="h-4 w-4" /> {{ t("welcome.introNewConnection") }} <ArrowRight class="h-3.5 w-3.5" />
              </button>
              <LightDropdown
                model-value=""
                :items="importSourceItems"
                :aria-label="t('welcome.introImport')"
                :trigger-title="t('welcome.introImport')"
                :trigger-icon="Download"
                :trigger-label="t('welcome.introImport')"
                trigger-class="inline-flex h-10 items-center gap-2 rounded-none border border-input bg-background px-4 font-mono text-xs font-medium uppercase tracking-wider transition-colors hover:bg-muted"
                trigger-icon-class="h-4 w-4"
                item-icon-class="h-4 w-4"
                content-class="w-56"
                :show-trigger-label="true"
                :show-chevron="true"
                :highlight-selected="false"
                check-position="none"
                align="start"
                @update:model-value="selectImportSource"
              />
            </div>
          </div>
        </div>

        <div class="welcome-feature-matrix mt-5 grid grid-cols-1 border-t border-l border-border bg-card @2xl:grid-cols-2 @4xl:grid-cols-4">
          <div class="relative border-r border-b border-border p-4">
            <div class="flex items-center justify-between">
              <DatabaseZap class="h-4 w-4 text-primary" />
              <span class="font-mono text-[10px] tracking-widest text-muted-foreground/70">01</span>
            </div>
            <div class="mt-3 text-sm font-semibold tracking-tight">{{ t("welcome.introFeatureConnections") }}</div>
            <p class="mt-1.5 text-xs leading-5 text-muted-foreground">{{ t("welcome.introFeatureConnectionsDescription") }}</p>
          </div>
          <div class="relative border-r border-b border-border p-4">
            <div class="flex items-center justify-between">
              <Code2 class="h-4 w-4 text-primary" />
              <span class="font-mono text-[10px] tracking-widest text-muted-foreground/70">02</span>
            </div>
            <div class="mt-3 text-sm font-semibold tracking-tight">{{ t("welcome.introFeatureSql") }}</div>
            <p class="mt-1.5 text-xs leading-5 text-muted-foreground">{{ t("welcome.introFeatureSqlDescription") }}</p>
          </div>
          <div class="relative border-r border-b border-border p-4">
            <div class="flex items-center justify-between">
              <Table2 class="h-4 w-4 text-primary" />
              <span class="font-mono text-[10px] tracking-widest text-muted-foreground/70">03</span>
            </div>
            <div class="mt-3 text-sm font-semibold tracking-tight">{{ t("welcome.introFeatureData") }}</div>
            <p class="mt-1.5 text-xs leading-5 text-muted-foreground">{{ t("welcome.introFeatureDataDescription") }}</p>
          </div>
          <div class="relative border-r border-b border-border p-4">
            <div class="flex items-center justify-between">
              <Sparkles class="h-4 w-4 text-primary" />
              <span class="font-mono text-[10px] tracking-widest text-muted-foreground/70">04</span>
            </div>
            <div class="mt-3 text-sm font-semibold tracking-tight">{{ t("welcome.introFeatureAi") }}</div>
            <p class="mt-1.5 text-xs leading-5 text-muted-foreground">{{ t("welcome.introFeatureAiDescription") }}</p>
          </div>
        </div>

        <div class="mt-4 flex flex-wrap items-center justify-between gap-3 rounded-none border border-border bg-card px-4 py-3 font-mono text-[11px] text-muted-foreground @2xl:mt-5">
          <div class="flex items-center gap-2"><ShieldCheck class="h-3.5 w-3.5 text-primary" /> {{ t("welcome.introPrivacyHint") }}</div>
          <div class="flex flex-wrap items-center gap-4 uppercase tracking-wider">
            <button type="button" class="inline-flex items-center gap-1.5 hover:text-foreground" @click="emit('show-history')"><History class="h-3.5 w-3.5" /> {{ t("history.title") }}</button>
            <button type="button" class="inline-flex items-center gap-1.5 hover:text-foreground" @click="emit('open-settings')"><Settings2 class="h-3.5 w-3.5" /> {{ t("welcome.introSettings") }}</button>
          </div>
        </div>

        <div class="mt-5 flex flex-wrap items-center justify-center gap-3 font-mono text-[10px] uppercase tracking-widest text-muted-foreground/70 @2xl:mt-6 @2xl:text-[11px]">
          <span>DBX {{ appVersion ? "v" + displayAppVersion(appVersion) : "" }}</span>
          <span>//</span>
          <a href="#" class="hover:text-foreground" @click.prevent="emit('open-github')">GitHub</a>
          <span>//</span>
          <button type="button" class="uppercase tracking-widest hover:text-foreground" @click="emit('open-website')">{{ t("welcome.mcpLearnMore") }}</button>
        </div>
      </div>
    </div>

    <div v-else class="welcome-content mx-auto flex min-h-full w-full min-w-0 max-w-5xl flex-col justify-center gap-5 px-8 py-10">
      <div class="welcome-stats-grid grid min-w-0 grid-cols-1 border-t border-l border-border bg-card sm:grid-cols-3">
        <div class="min-w-0 overflow-hidden border-r border-b border-border px-4 py-3.5">
          <div class="flex min-w-0 items-center justify-between gap-2 font-mono text-[11px] uppercase tracking-wider text-muted-foreground">
            <span class="flex min-w-0 items-center gap-1.5"
              ><Database class="h-3.5 w-3.5 shrink-0 text-primary" /> <span class="min-w-0 truncate">{{ t("welcome.connections") }}</span></span
            >
            <span class="text-[10px] text-muted-foreground/60">01</span>
          </div>
          <div class="mt-2 font-mono text-3xl font-bold tabular-nums tracking-tight">{{ connectionStats.total }}</div>
        </div>
        <div class="min-w-0 overflow-hidden border-r border-b border-border px-4 py-3.5">
          <div class="flex min-w-0 items-center justify-between gap-2 font-mono text-[11px] uppercase tracking-wider text-muted-foreground">
            <span class="flex min-w-0 items-center gap-1.5"
              ><ShieldCheck class="h-3.5 w-3.5 shrink-0 text-primary" /> <span class="min-w-0 truncate">{{ t("welcome.connected") }}</span></span
            >
            <span class="text-[10px] text-muted-foreground/60">02</span>
          </div>
          <div class="mt-2 font-mono text-3xl font-bold tabular-nums tracking-tight">{{ connectionStats.connected }}</div>
        </div>
        <div class="min-w-0 overflow-hidden border-r border-b border-border px-4 py-3.5">
          <div class="flex min-w-0 items-center justify-between gap-2 font-mono text-[11px] uppercase tracking-wider text-muted-foreground">
            <span class="flex min-w-0 items-center gap-1.5"
              ><Sparkles class="h-3.5 w-3.5 shrink-0 text-primary" /> <span class="min-w-0 truncate">{{ t("welcome.databaseTypes") }}</span></span
            >
            <span class="text-[10px] text-muted-foreground/60">03</span>
          </div>
          <div class="mt-2 font-mono text-3xl font-bold tabular-nums tracking-tight">{{ connectionStats.types }}</div>
        </div>
      </div>

      <div class="welcome-main-grid grid min-w-0 grid-cols-1 gap-4 lg:grid-cols-[minmax(0,1.2fr)_minmax(0,0.8fr)]">
        <div class="min-w-0 overflow-hidden rounded-none border border-border bg-card">
          <div class="flex items-center justify-between border-b border-border bg-muted/60 px-4 py-2.5">
            <div class="font-mono text-[11px] font-semibold uppercase tracking-[0.14em] text-foreground">{{ t("welcome.quickConnections") }}</div>
          </div>
          <div class="divide-y divide-border">
            <button v-for="connection in recentConnections" :key="connection.id" class="flex w-full min-w-0 items-center gap-3 overflow-hidden px-4 py-3 text-left transition-colors hover:bg-muted/60" @click="emit('open-connection-query', connection.id)">
              <DatabaseIcon :db-type="connectionIconType(connection)" class="h-4 w-4 shrink-0" />
              <span class="h-5 w-1 shrink-0 rounded-none" :style="{ backgroundColor: connection.color || '#9ca3af' }" />
              <div class="min-w-0 flex-1">
                <TruncatedTextTooltip :text="connectionRedactedNameLabel(connection)" class="block text-sm font-medium" />
                <TruncatedTextTooltip :text="welcomeConnectionSubtitle(connection)" class="block font-mono text-xs text-muted-foreground" tooltip-class="max-w-[min(42rem,calc(100vw-2rem))] whitespace-pre-wrap break-all px-3 py-2 text-left leading-5" />
              </div>
              <FilePlus2 class="h-4 w-4 shrink-0 text-muted-foreground" />
            </button>
            <div v-if="recentConnections.length === 0" class="px-4 py-8 font-mono text-xs uppercase tracking-wider text-muted-foreground">
              {{ t("sidebar.noConnections") }}
            </div>
          </div>
        </div>

        <div class="min-w-0 overflow-hidden rounded-none border border-border bg-card">
          <div class="border-b border-border bg-muted/60 px-4 py-2.5">
            <div class="font-mono text-[11px] font-semibold uppercase tracking-[0.14em] text-foreground">{{ t("welcome.shortcuts") }}</div>
          </div>
          <div class="grid min-w-0 gap-1 p-2">
            <button class="flex min-w-0 items-center gap-2 overflow-hidden rounded-none border border-transparent px-3 py-2 text-left text-sm transition-colors hover:border-border hover:bg-muted/60" @click="emit('new-connection')">
              <Plus class="h-4 w-4 shrink-0 text-primary" /> <span class="min-w-0 truncate">{{ t("toolbar.newConnection") }}</span>
            </button>
            <button v-if="canNewQuery" class="flex min-w-0 items-center gap-2 overflow-hidden rounded-none border border-transparent px-3 py-2 text-left text-sm transition-colors hover:border-border hover:bg-muted/60" @click="emit('new-query')">
              <FilePlus2 class="h-4 w-4 shrink-0 text-primary" /> <span class="min-w-0 truncate">{{ t("toolbar.newQuery") }}</span>
            </button>
            <button class="flex min-w-0 items-center gap-2 overflow-hidden rounded-none border border-transparent px-3 py-2 text-left text-sm transition-colors hover:border-border hover:bg-muted/60" @click="emit('show-history')">
              <History class="h-4 w-4 shrink-0 text-primary" /> <span class="min-w-0 truncate">{{ t("history.title") }}</span>
            </button>
            <button class="flex min-w-0 items-center gap-2 overflow-hidden rounded-none border border-transparent px-3 py-2 text-left text-sm transition-colors hover:border-border hover:bg-muted/60" @click="emit('import-config', 'dbx')">
              <Download class="h-4 w-4 shrink-0 text-primary" /> <span class="min-w-0 truncate">{{ t("sidebar.import") }}</span>
            </button>
            <div class="mt-2 min-w-0 overflow-hidden rounded-none border border-border bg-muted/60 px-3 py-2 font-mono text-[11px] leading-5 text-muted-foreground">
              <Search class="mr-1 inline h-3.5 w-3.5 shrink-0" />
              {{ t("welcome.tip") }}
            </div>
          </div>
        </div>
      </div>

      <div class="min-w-0 overflow-hidden rounded-none border border-border bg-card">
        <div class="flex items-center justify-between border-b border-border bg-muted/60 px-4 py-2.5">
          <div class="flex min-w-0 items-center gap-2 font-mono text-[11px] font-semibold uppercase tracking-[0.14em] text-foreground">
            <History class="h-3.5 w-3.5 shrink-0 text-primary" /> <span class="min-w-0 truncate">{{ t("welcome.sqlHistory") }}</span>
          </div>
        </div>
        <div class="divide-y divide-border">
          <button v-for="item in savedSqlHistoryItems" :key="item.id" class="flex w-full min-w-0 items-center gap-3 overflow-hidden px-4 py-3 text-left transition-colors hover:bg-muted/60" @click="emit('open-saved-sql', item.id)">
            <History class="h-4 w-4 shrink-0 text-muted-foreground" />
            <div class="min-w-0 flex-1">
              <div class="truncate text-sm font-medium">{{ item.name }}</div>
              <div class="truncate font-mono text-xs text-muted-foreground">
                <span>{{ item.connectionName }}</span>
                <span v-if="item.database"> // {{ item.database }}</span>
                <span v-if="item.folderName"> // {{ item.folderName }}</span>
                <span v-if="item.openCount"> // {{ t("welcome.sqlHistoryOpenCount", { count: item.openCount }) }}</span>
              </div>
            </div>
            <FilePlus2 class="h-4 w-4 shrink-0 text-muted-foreground" />
          </button>
          <div v-if="savedSqlHistoryItems.length === 0" class="px-4 py-8 font-mono text-xs uppercase tracking-wider text-muted-foreground">
            {{ t("welcome.sqlHistoryEmpty") }}
          </div>
        </div>
      </div>

      <!-- MCP Integration Hint -->
      <div class="min-w-0 overflow-hidden rounded-none border border-border bg-card px-5 py-4">
        <div class="flex min-w-0 items-start gap-3">
          <Sparkles class="h-4 w-4 mt-0.5 text-primary shrink-0" />
          <div class="min-w-0 flex-1">
            <div class="font-mono text-xs font-semibold uppercase tracking-wider">{{ t("welcome.mcpTitle") }}</div>
            <p class="mt-1 text-xs leading-5 text-muted-foreground">
              {{ t("welcome.mcpDescription") }}
            </p>
            <div class="mt-2.5 flex flex-wrap items-center gap-3">
              <code class="max-w-full break-all rounded-none border border-border bg-muted px-2.5 py-1 font-mono text-[11px] select-all">npx @dbx-app/mcp-server</code>
              <a href="#" class="font-mono text-xs uppercase tracking-wider text-primary hover:underline" @click.prevent="emit('open-mcp-guide')">{{ t("welcome.mcpLearnMore") }}</a>
            </div>
          </div>
        </div>
      </div>

      <!-- Project Info -->
      <div class="mt-2 flex items-center justify-center gap-3 font-mono text-[11px] uppercase tracking-widest text-muted-foreground/70">
        <span>DBX {{ appVersion ? "v" + displayAppVersion(appVersion) : "" }}</span>
        <span>//</span>
        <a href="#" class="hover:text-foreground transition-colors" @click.prevent="emit('open-github')">GitHub</a>
      </div>
    </div>
  </div>
</template>

<style>
.welcome-content {
  max-width: 64rem;
}

.welcome-intro {
  max-width: 64rem;
}

.welcome-intro-hero {
  background-color: var(--card);
  background-image: linear-gradient(to right, color-mix(in srgb, var(--foreground) 5%, transparent) 1px, transparent 1px), linear-gradient(to bottom, color-mix(in srgb, var(--foreground) 5%, transparent) 1px, transparent 1px);
  background-size: 24px 24px;
  box-shadow: var(--dbx-hard-shadow);
}

.welcome-primary-cta {
  box-shadow: var(--dbx-hard-shadow);
}

.welcome-primary-cta:active {
  box-shadow: none;
}

@media (min-width: 640px) {
  .welcome-stats-grid {
    grid-template-columns: repeat(3, minmax(0, 1fr)) !important;
  }
}

@media (min-width: 1024px) {
  .welcome-main-grid {
    grid-template-columns: minmax(0, 1.2fr) minmax(0, 0.8fr) !important;
  }
}
</style>
