<script lang="ts">
  /**
   * EngineVNode - Wallpaper Engine 工坊管理节点
   * 功能：扫描、过滤、预览、批量重命名
   * 
   * 使用 Container Query 自动响应尺寸
   */
  import { Handle, Position, NodeResizer } from '@xyflow/svelte';
  import { Button } from '$lib/components/ui/button';
  import { Checkbox } from '$lib/components/ui/checkbox';
  import { Input } from '$lib/components/ui/input';

  import { InteractiveHover } from '$lib/components/ui/interactive-hover';
  import { NodeLayoutRenderer } from '$lib/components/blocks';
  import { ENGINEV_DEFAULT_GRID_LAYOUT } from '$lib/components/blocks/blockRegistry';
  import { api } from '$lib/services/api';
  import { getNodeState } from '$lib/stores/nodeState.svelte';
  import NodeWrapper from '../NodeWrapper.svelte';
  import { 
    LoaderCircle, FolderOpen, Clipboard, Download,
    Filter, Pencil, Grid3X3, List, Copy, Check,
    Image, RefreshCw, Trash2, RotateCcw, ArrowUpDown
  } from '@lucide/svelte';
  import {
    type WallpaperItem, type FilterOptions, type EngineVStats, type RenameConfig, type Phase, type EngineVState, type SortConfig,
    getPhaseBorderClass, getRatingInfo, formatSize, calculateStats, filterWallpapers, sortWallpapers, getPreviewUrl,
    DEFAULT_STATS, DEFAULT_FILTERS, DEFAULT_RENAME_CONFIG, DEFAULT_SORT
  } from './utils';
  import { getApiV1Url } from '$lib/stores/backend';
  
  interface Props {
    id: string;
    data?: { config?: { path?: string }; logs?: string[] };
    isFullscreenRender?: boolean;
  }
  
  let { id, data = {}, isFullscreenRender = false }: Props = $props();
  
  // 使用 $derived 确保响应式
  const nodeId = $derived(id);
  const DEFAULT_WORKSHOP_PATH = 'E:\\SteamLibrary\\steamapps\\workshop\\content\\431960';
  const apiBase = getApiV1Url();
  const configPath = $derived(data?.config?.path ?? DEFAULT_WORKSHOP_PATH);
  const dataLogs = $derived(data?.logs ?? []);
  
  // 共享状态接口
  interface EngineVNodeState {
    phase: Phase;
    logs: string[];
    workshopPath: string;
    wallpapers: WallpaperItem[];
    filteredWallpapers: WallpaperItem[];
    stats: EngineVStats;
    filters: FilterOptions;
    sort: SortConfig;
    renameConfig: RenameConfig;
    selectedIds: string[];
    viewMode: 'grid' | 'list';
    gridColumns: number; // 0 = 自适应
  }
  
  // 初始状态
  const defaultState: EngineVNodeState = {
    phase: 'idle',
    logs: [...dataLogs],
    workshopPath: configPath,
    wallpapers: [],
    filteredWallpapers: [],
    stats: { ...DEFAULT_STATS },
    filters: { ...DEFAULT_FILTERS },
    sort: { ...DEFAULT_SORT },
    renameConfig: { ...DEFAULT_RENAME_CONFIG },
    selectedIds: [],
    viewMode: 'grid',
    gridColumns: 0 // 默认自适应
  };
  
  const ns = getNodeState<EngineVNodeState>(nodeId, defaultState);
  
  let copied = $state(false);
  let layoutRenderer = $state<any>(undefined);
  let visibleCount = $state(50); // 当前可见数量（无限滚动）
  
  // 派生状态 - 使用 Set 便于操作
  let selectedIdsSet = $derived(new Set(ns.selectedIds));
  
  let isRunning = $derived(ns.phase === 'scanning' || ns.phase === 'renaming');
  let borderClass = $derived(getPhaseBorderClass(ns.phase));
  
  function log(msg: string) { ns.logs = [...ns.logs.slice(-30), msg]; }

  async function selectFolder() {
    try { const { platform } = await import('$lib/api/platform'); const s = await platform.openFolderDialog('选择 Wallpaper Engine 工坊目录'); if (s) ns.workshopPath = s; }
    catch (e) { log(`选择失败: ${e}`); }
  }

  async function pastePath() { try { ns.workshopPath = (await navigator.clipboard.readText()).trim(); } catch (e) { log(`粘贴失败: ${e}`); } }

  async function openInExplorer(path: string) {
    try {
      const resp = await fetch(`${apiBase}/open-path?path=${encodeURIComponent(path)}`, { method: 'POST' });
      const data = await resp.json();
      if (data.success) log(`📂 已打开: ${path}`);
      else log(`❌ 打开失败: ${data.detail || '未知错误'}`);
    } catch (e) { log(`❌ 打开失败: ${e}`); }
  }

  async function handleScan() {
    if (!ns.workshopPath.trim()) { log('❌ 请输入工坊路径'); return; }
    ns.phase = 'scanning'; log(`🔍 扫描: ${ns.workshopPath}`);
    try {
      const r = await api.executeNode('enginev', { action: 'scan', workshop_path: ns.workshopPath }) as any;
      if (r.success && r.data) {
        ns.wallpapers = r.data.wallpapers || [];
        ns.filteredWallpapers = sortWallpapers([...ns.wallpapers], ns.sort);
        ns.stats = calculateStats(ns.wallpapers, ns.filteredWallpapers);
        ns.phase = 'ready';
        visibleCount = 50;
        log(`✅ 扫描完成: ${ns.wallpapers.length} 个壁纸`);
      } else { ns.phase = 'error'; log(`❌ ${r.message}`); }
    } catch (e) { ns.phase = 'error'; log(`❌ ${e}`); }
  }

  function applyFilters() { ns.filteredWallpapers = sortWallpapers(filterWallpapers(ns.wallpapers, ns.filters), ns.sort); ns.stats = calculateStats(ns.wallpapers, ns.filteredWallpapers); visibleCount = 50; log(`🔍 过滤: ${ns.filteredWallpapers.length}/${ns.wallpapers.length}`); }
  function clearFilters() { ns.filters = { ...DEFAULT_FILTERS }; ns.filteredWallpapers = sortWallpapers([...ns.wallpapers], ns.sort); ns.stats = calculateStats(ns.wallpapers, ns.filteredWallpapers); visibleCount = 50; log('🗑️ 已清空过滤条件'); }
  function applySort() { ns.filteredWallpapers = sortWallpapers(filterWallpapers(ns.wallpapers, ns.filters), ns.sort); visibleCount = 50; }
  function toggleSortOrder() { ns.sort.order = ns.sort.order === 'asc' ? 'desc' : 'asc'; applySort(); }

  async function handleRename() {
    const targets = selectedIdsSet.size > 0 ? ns.filteredWallpapers.filter(w => selectedIdsSet.has(w.workshop_id)) : ns.filteredWallpapers;
    if (targets.length === 0) { log('❌ 无可重命名项'); return; }
    
    ns.phase = 'renaming'; 
    log(`${ns.renameConfig.dryRun ? '🔍 模拟' : '▶️ 执行'}重命名 ${targets.length} 项...`);
    try {
      const r = await api.executeNode('enginev', { action: 'rename', workshop_ids: targets.map(w => w.workshop_id), template: ns.renameConfig.template, desc_max_length: ns.renameConfig.descMaxLength, name_max_length: ns.renameConfig.nameMaxLength, dry_run: ns.renameConfig.dryRun, copy_mode: ns.renameConfig.copyMode, target_path: ns.renameConfig.targetPath }) as any;
      if (r.success) { ns.phase = 'completed'; log(`✅ 成功 ${r.data?.success_count || 0} 失败 ${r.data?.failed_count || 0}`); }
      else { ns.phase = 'error'; log(`❌ ${r.message}`); }
    } catch (e) { ns.phase = 'error'; log(`❌ ${e}`); }
  }

  async function handleDelete() {
    const targets = selectedIdsSet.size > 0 ? ns.filteredWallpapers.filter(w => selectedIdsSet.has(w.workshop_id)) : ns.filteredWallpapers;
    if (targets.length === 0) { log('❌ 无可删除项，请先选中壁纸'); return; }
    if (!confirm(`确定要删除 ${targets.length} 个壁纸文件夹吗？${ns.renameConfig.dryRun ? '\n（当前为模拟模式，不会实际删除）' : '\n⚠️ 此操作不可恢复！'}`)) return;
    
    ns.phase = 'renaming';
    log(`${ns.renameConfig.dryRun ? '🔍 模拟' : '⚠️ 执行'}删除 ${targets.length} 项...`);
    try {
      const r = await api.executeNode('enginev', { action: 'delete', workshop_ids: targets.map(w => w.workshop_id), dry_run: ns.renameConfig.dryRun }) as any;
      if (r.success) {
        ns.phase = 'completed';
        log(`✅ 删除完成: 成功 ${r.data?.success_count || 0}, 失败 ${r.data?.failed_count || 0}`);
        // 如果实际删除了，从列表中移除已删除项
        if (!ns.renameConfig.dryRun && r.data?.results) {
          const deletedIds = new Set(r.data.results.filter((item: any) => item.status === 'deleted').map((item: any) => item.workshop_id));
          if (deletedIds.size > 0) {
            ns.wallpapers = ns.wallpapers.filter(w => !deletedIds.has(w.workshop_id));
            ns.filteredWallpapers = ns.filteredWallpapers.filter(w => !deletedIds.has(w.workshop_id));
            ns.selectedIds = ns.selectedIds.filter(id => !deletedIds.has(id));
            ns.stats = calculateStats(ns.wallpapers, ns.filteredWallpapers);
          }
        }
      }
      else { ns.phase = 'error'; log(`❌ ${r.message}`); }
    } catch (e) { ns.phase = 'error'; log(`❌ ${e}`); }
  }

  async function exportData(format: 'json' | 'paths') {
    const targets = selectedIdsSet.size > 0 ? ns.filteredWallpapers.filter(w => selectedIdsSet.has(w.workshop_id)) : ns.filteredWallpapers;
    if (targets.length === 0) { log('❌ 无可导出项'); return; }
    try {
      const content = format === 'json' ? JSON.stringify(targets, null, 2) : targets.map(w => w.path).join('\n');
      const blob = new Blob([content], { type: format === 'json' ? 'application/json' : 'text/plain' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a'); a.href = url; a.download = `enginev_export_${Date.now()}.${format === 'json' ? 'json' : 'txt'}`;
      document.body.appendChild(a); a.click(); document.body.removeChild(a);
      URL.revokeObjectURL(url);
      log(`💾 已导出 ${targets.length} 项 (${format})`);
    } catch (e) { log(`导出失败: ${e}`); }
  }

  function toggleSelect(workshopId: string) { 
    const newSet = new Set(ns.selectedIds);
    if (newSet.has(workshopId)) newSet.delete(workshopId); else newSet.add(workshopId); 
    ns.selectedIds = [...newSet]; 
  }
  function selectAll() { ns.selectedIds = ns.filteredWallpapers.map(w => w.workshop_id); }
  function clearSelection() { ns.selectedIds = []; }
  function clear() { ns.wallpapers = []; ns.filteredWallpapers = []; ns.selectedIds = []; ns.stats = { ...DEFAULT_STATS }; ns.sort = { ...DEFAULT_SORT }; ns.phase = 'idle'; visibleCount = 50; log('🗑️ 已清空'); }
  async function copyLogs() { try { await navigator.clipboard.writeText(ns.logs.join('\n')); copied = true; setTimeout(() => copied = false, 2000); } catch {} }

  // 无限滚动：滚动到底部时加载更多
  function handleGalleryScroll(e: Event) {
    const el = e.target as HTMLElement;
    if (el.scrollTop + el.clientHeight >= el.scrollHeight - 100) {
      const total = ns.filteredWallpapers.length;
      if (visibleCount < total) {
        visibleCount = Math.min(visibleCount + 50, total);
      }
    }
  }
</script>

<!-- 路径输入区块 -->
{#snippet pathBlock()}
  <div class="flex cq-gap cq-mb">
    <Input bind:value={ns.workshopPath} placeholder="Wallpaper Engine 工坊路径..." disabled={isRunning} class="flex-1 cq-input" />
    <Button variant="outline" size="icon" class="cq-button-icon shrink-0" onclick={selectFolder} disabled={isRunning}>
      <FolderOpen class="cq-icon" />
    </Button>
    <Button variant="outline" size="icon" class="cq-button-icon shrink-0" onclick={pastePath} disabled={isRunning}>
      <Clipboard class="cq-icon" />
    </Button>
  </div>
  <Button variant="outline" class="w-full cq-button" onclick={handleScan} disabled={isRunning}>
    {#if isRunning && ns.phase === 'scanning'}<LoaderCircle class="cq-icon mr-2 animate-spin" />{:else}<RefreshCw class="cq-icon mr-2" />{/if}
    扫描工坊
  </Button>
{/snippet}

<!-- 过滤条件区块 -->
{#snippet filterBlock()}
  <div class="cq-space">
    <Input bind:value={ns.filters.title} placeholder="搜索标题..." class="cq-input" onchange={applyFilters} />
    <div class="grid grid-cols-2 cq-gap">
      <select bind:value={ns.filters.contentrating} onchange={applyFilters} class="cq-select rounded-md border bg-background px-2">
        <option value="">全部评级</option>
        <option value="Everyone">全年龄</option>
        <option value="Mature">成熟</option>
        <option value="Adult">成人</option>
      </select>
      <select bind:value={ns.filters.type} onchange={applyFilters} class="cq-select rounded-md border bg-background px-2">
        <option value="">全部类型</option>
        <option value="Video">视频</option>
        <option value="Scene">场景</option>
        <option value="Web">网页</option>
      </select>
    </div>
    <div class="flex cq-gap-sm">
      <Button variant="outline" size="sm" class="flex-1 cq-button-sm" onclick={applyFilters}>
        <Filter class="cq-icon-sm mr-1" />应用
      </Button>
      <Button variant="ghost" size="sm" class="cq-button-sm" onclick={clearFilters}>
        <Trash2 class="cq-icon-sm" />
      </Button>
    </div>
    <!-- 排序控件 -->
    <div class="flex items-center cq-gap-sm">
      <ArrowUpDown class="cq-icon-sm text-muted-foreground shrink-0" />
      <select bind:value={ns.sort.field} onchange={applySort} class="cq-select rounded-md border bg-background px-2 flex-1 cq-text-sm">
        <option value="none">默认排序</option>
        <option value="size">按大小</option>
        <option value="title">按标题</option>
        <option value="created_time">按创建时间</option>
        <option value="modified_time">按修改时间</option>
      </select>
      {#if ns.sort.field !== 'none'}
        <Button variant="ghost" size="sm" class="cq-button-sm px-1.5" onclick={toggleSortOrder} title={ns.sort.order === 'asc' ? '升序 ↑' : '降序 ↓'}>
          <span class="cq-text-sm">{ns.sort.order === 'asc' ? '↑' : '↓'}</span>
        </Button>
      {/if}
    </div>
  </div>
{/snippet}

<!-- 统计区块 -->
{#snippet statsBlock()}
  {@const filterPercent = ns.stats.total > 0 ? ((ns.stats.filtered / ns.stats.total) * 100).toFixed(0) : '0'}
  {@const selectPercent = ns.stats.filtered > 0 ? ((selectedIdsSet.size / ns.stats.filtered) * 100).toFixed(0) : '0'}
  <div class="grid grid-cols-3 cq-gap">
    <div class="cq-stat-card bg-muted/40">
      <div class="flex flex-col items-center">
        <span class="cq-stat-value tabular-nums">{ns.stats.total}</span>
        <span class="cq-stat-label text-muted-foreground">总计</span>
      </div>
    </div>
    <div class="cq-stat-card bg-blue-500/10">
      <div class="flex flex-col items-center">
        <span class="cq-stat-value text-blue-500 tabular-nums">{ns.stats.filtered}</span>
        <span class="cq-stat-label text-muted-foreground">{filterPercent}%</span>
      </div>
    </div>
    <div class="cq-stat-card bg-purple-500/10">
      <div class="flex flex-col items-center">
        <span class="cq-stat-value text-purple-500 tabular-nums">{selectedIdsSet.size}</span>
        <span class="cq-stat-label text-muted-foreground">{selectPercent}%</span>
      </div>
    </div>
  </div>
{/snippet}

<!-- 操作区块 -->
{#snippet operationBlock()}
  <div class="flex flex-col cq-gap h-full">
    <!-- 主按钮 -->
    <Button class="w-full cq-button flex-1" onclick={handleRename} disabled={isRunning || ns.stats.filtered === 0}>
      {#if ns.phase === 'renaming'}<LoaderCircle class="cq-icon mr-1 animate-spin" />{:else}<Pencil class="cq-icon mr-1" />{/if}
      <span>重命名</span>
    </Button>
    <!-- 删除按钮 -->
    <Button variant="destructive" class="w-full cq-button-sm" onclick={handleDelete} disabled={isRunning || selectedIdsSet.size === 0}>
      <Trash2 class="cq-icon mr-1" />
      <span>删除选中 ({selectedIdsSet.size})</span>
    </Button>
    <!-- 导出按钮 -->
    <div class="flex cq-gap">
      <Button variant="outline" class="flex-1 cq-button-sm" onclick={() => exportData('json')} disabled={ns.stats.filtered === 0}>
        <Download class="cq-icon mr-1" />JSON
      </Button>
      <Button variant="outline" class="flex-1 cq-button-sm" onclick={() => exportData('paths')} disabled={ns.stats.filtered === 0}>
        <Download class="cq-icon mr-1" />路径
      </Button>
    </div>
    <!-- 重置按钮 -->
    <Button variant="ghost" class="w-full cq-button-sm" onclick={clear} disabled={isRunning}>
      <RotateCcw class="cq-icon mr-1" />清空
    </Button>
  </div>
{/snippet}

<!-- 重命名配置区块 -->
{#snippet renameBlock()}
  {@const placeholderText = '[#{id}]{original_name}+{title}'}
  {@const helpText = '占位符: {id} {title} {original_name} {type} {rating} {desc}'}
  <div class="cq-space">
    <div>
      <span class="cq-text text-muted-foreground mb-1 block">命名模板</span>
      <Input bind:value={ns.renameConfig.template} placeholder={placeholderText} class="cq-input" />
    </div>
    <div class="flex flex-wrap cq-gap cq-text">
      <label class="flex items-center gap-1.5">
        <Checkbox bind:checked={ns.renameConfig.dryRun} />
        <span>模拟执行</span>
      </label>
      <label class="flex items-center gap-1.5">
        <Checkbox bind:checked={ns.renameConfig.copyMode} />
        <span>复制模式</span>
      </label>
    </div>
    {#if ns.renameConfig.copyMode}
      <Input bind:value={ns.renameConfig.targetPath} placeholder="目标路径..." class="cq-input" />
    {/if}
    <div class="cq-text-sm text-muted-foreground">{helpText}</div>
  </div>
{/snippet}

<!-- 壁纸列表区块 -->
{#snippet galleryBlock()}
  <!-- 自适应时：节点模式用更小的 minmax 以适应窄宽度 -->
  {@const gridStyle = ns.gridColumns === 0 
    ? `grid-template-columns: repeat(auto-fill, minmax(${isFullscreenRender ? '150px' : '80px'}, 1fr))` 
    : `grid-template-columns: repeat(${ns.gridColumns}, 1fr)`}
  {@const displayedWallpapers = ns.filteredWallpapers.slice(0, visibleCount)}
  <div class="h-full flex flex-col overflow-hidden">
    <div class="flex items-center justify-between cq-padding border-b bg-muted/30 shrink-0">
      <span class="font-semibold cq-text flex items-center gap-2"><Grid3X3 class="cq-icon text-purple-500" />壁纸列表</span>
      <div class="flex items-center gap-2">
        <!-- 列数调整滑块 -->
        {#if ns.viewMode === 'grid'}
          <div class="flex items-center gap-1.5">
            <span class="cq-text-sm text-muted-foreground">{ns.gridColumns === 0 ? '自适应' : `${ns.gridColumns}列`}</span>
            <input type="range" min="0" max="8" bind:value={ns.gridColumns} class="w-16 h-1 accent-primary cursor-pointer" title="0=自适应, 1-8=固定列数" />
          </div>
        {/if}
        <Button variant="ghost" size="sm" class="h-7 px-2 cq-text-sm" onclick={selectAll}>全选</Button>
        <Button variant="ghost" size="sm" class="h-7 px-2 cq-text-sm" onclick={clearSelection}>清除</Button>
        <Button variant="ghost" size="icon" class="h-7 w-7" onclick={() => ns.viewMode = ns.viewMode === 'grid' ? 'list' : 'grid'}>
          {#if ns.viewMode === 'grid'}<List class="cq-icon" />{:else}<Grid3X3 class="cq-icon" />{/if}
        </Button>
      </div>
    </div>
    <div class="flex-1 overflow-y-auto cq-padding" onscroll={handleGalleryScroll}>
      {#if ns.filteredWallpapers.length > 0}
        {#if ns.viewMode === 'grid'}
          <p class="cq-text-sm text-muted-foreground mb-2">💡 点击卡片可选中/取消选中</p>
          <div class="grid cq-gap" style={gridStyle}>
            {#each displayedWallpapers as wallpaper}
              {@const isSelected = selectedIdsSet.has(wallpaper.workshop_id)}
              {@const ratingInfo = getRatingInfo(wallpaper.content_rating)}
              {@const previewUrl = getPreviewUrl(wallpaper, apiBase)}
              <button class="cq-rounded border text-left transition-all hover:bg-muted/50 overflow-hidden {isSelected ? 'border-primary bg-primary/10 ring-2 ring-primary/30' : 'border-border'}" onclick={() => toggleSelect(wallpaper.workshop_id)} title="点击选中">
                <div class="aspect-video bg-muted/50 relative overflow-hidden">
                  {#if previewUrl}<img src={previewUrl} alt={wallpaper.title || wallpaper.folder_name} class="w-full h-full object-cover" loading="lazy" onerror={(e) => { (e.target as HTMLImageElement).style.display = 'none'; }} />{:else}<div class="w-full h-full flex items-center justify-center"><Image class="w-8 h-8 text-muted-foreground/30" /></div>{/if}
                  <div class="absolute top-1 right-1 px-1.5 py-0.5 rounded cq-text-sm bg-black/60 text-white">{wallpaper.wallpaper_type}</div>
                  <div class="absolute bottom-1 right-1 p-1 rounded bg-black/60 text-white hover:bg-black/80 transition-colors cursor-pointer" onclick={(e: MouseEvent) => { e.stopPropagation(); openInExplorer(wallpaper.path); }} onkeydown={(e: KeyboardEvent) => { if (e.key === 'Enter' || e.key === ' ') { e.stopPropagation(); openInExplorer(wallpaper.path); } }} title="在资源管理器中打开" role="button" tabindex="0">
                    <FolderOpen class="w-3 h-3" />
                  </div>
                  {#if isSelected}<div class="absolute top-1 left-1 w-5 h-5 rounded-full bg-primary flex items-center justify-center"><Check class="w-3 h-3 text-primary-foreground" /></div>{/if}
                </div>
                <div class="cq-padding">
                  <div class="cq-text font-medium truncate" title={wallpaper.title}>{wallpaper.title || wallpaper.folder_name}</div>
                  <div class="flex items-center gap-2 mt-1 cq-text-sm text-muted-foreground"><span class={ratingInfo.color}>{ratingInfo.name}</span><span class="truncate">{wallpaper.workshop_id}</span><span class="ml-auto">{formatSize(wallpaper.size)}</span></div>
                </div>
              </button>
            {/each}
          </div>
        {:else}
          <div class="cq-space-sm">
            {#each displayedWallpapers as wallpaper}
              {@const isSelected = selectedIdsSet.has(wallpaper.workshop_id)}
              {@const ratingInfo = getRatingInfo(wallpaper.content_rating)}
              {@const previewUrl = getPreviewUrl(wallpaper, apiBase)}
              <button class="w-full cq-padding cq-rounded border text-left flex items-center cq-gap transition-all hover:bg-muted/50 {isSelected ? 'border-primary bg-primary/10' : 'border-border'}" onclick={() => toggleSelect(wallpaper.workshop_id)}>
                <Checkbox checked={isSelected} class="shrink-0" />
                <div class="w-16 h-10 rounded bg-muted/50 overflow-hidden shrink-0">
                  {#if previewUrl}<img src={previewUrl} alt={wallpaper.title || wallpaper.folder_name} class="w-full h-full object-cover" loading="lazy" onerror={(e) => { (e.target as HTMLImageElement).style.display = 'none'; }} />{:else}<div class="w-full h-full flex items-center justify-center"><Image class="w-4 h-4 text-muted-foreground/30" /></div>{/if}
                </div>
                <div class="flex-1 min-w-0"><div class="cq-text font-medium truncate">{wallpaper.title || wallpaper.folder_name}</div><div class="cq-text-sm text-muted-foreground truncate">{wallpaper.path}</div></div>
                <div class="flex items-center gap-2 cq-text-sm shrink-0"><span class={ratingInfo.color}>{ratingInfo.name}</span><span class="text-muted-foreground">{wallpaper.wallpaper_type}</span><span class="text-muted-foreground">{formatSize(wallpaper.size)}</span><span class="p-0.5 rounded hover:bg-muted transition-colors cursor-pointer" onclick={(e: MouseEvent) => { e.stopPropagation(); openInExplorer(wallpaper.path); }} onkeydown={(e: KeyboardEvent) => { if (e.key === 'Enter' || e.key === ' ') { e.stopPropagation(); openInExplorer(wallpaper.path); } }} title="在资源管理器中打开" role="button" tabindex="0"><FolderOpen class="w-3.5 h-3.5 text-muted-foreground" /></span></div>
              </button>
            {/each}
          </div>
        {/if}
        {#if visibleCount < ns.filteredWallpapers.length}
          <div class="text-center cq-text text-muted-foreground py-4">已显示 {visibleCount} / {ns.filteredWallpapers.length} 项，向下滚动加载更多</div>
        {:else if ns.filteredWallpapers.length > 50}
          <div class="text-center cq-text text-muted-foreground py-4">已显示全部 {ns.filteredWallpapers.length} 项</div>
        {/if}
      {:else}<div class="text-center text-muted-foreground py-8 cq-text">扫描后显示壁纸列表</div>{/if}
    </div>
  </div>
{/snippet}

<!-- 日志区块 -->
{#snippet logBlock()}
  <div class="h-full flex flex-col">
    <div class="flex items-center justify-between mb-1 shrink-0">
      <span class="cq-text font-semibold">日志</span>
      <Button variant="ghost" size="icon" class="h-5 w-5" onclick={copyLogs}>
        {#if copied}<Check class="w-3 h-3 text-green-500" />{:else}<Copy class="w-3 h-3" />{/if}
      </Button>
    </div>
    <div class="flex-1 overflow-y-auto bg-muted/30 cq-rounded cq-padding font-mono cq-text-sm space-y-0.5">
      {#if ns.logs.length > 0}
        {#each ns.logs.slice(-10) as logItem}<div class="text-muted-foreground break-all">{logItem}</div>{/each}
      {:else}
        <div class="text-muted-foreground text-center py-2">暂无日志</div>
      {/if}
    </div>
  </div>
{/snippet}

<!-- 区块渲染器 -->
{#snippet renderBlockContent(blockId: string)}
  {#if blockId === 'path'}{@render pathBlock()}
  {:else if blockId === 'filter'}{@render filterBlock()}
  {:else if blockId === 'stats'}{@render statsBlock()}
  {:else if blockId === 'operation'}{@render operationBlock()}
  {:else if blockId === 'rename'}{@render renameBlock()}
  {:else if blockId === 'gallery'}{@render galleryBlock()}
  {:else if blockId === 'log'}{@render logBlock()}
  {/if}
{/snippet}

<!-- 主渲染 -->
<div class="h-full w-full flex flex-col overflow-hidden" style={!isFullscreenRender ? 'max-width: 400px;' : ''}>
  {#if !isFullscreenRender}
    <NodeResizer minWidth={280} minHeight={200} maxWidth={400} />
    <Handle type="target" position={Position.Left} class="bg-primary!" />
  {/if}
  
  <NodeWrapper 
    nodeId={nodeId} 
    title="enginev" 
    icon={Image} 
    status={ns.phase} 
    {borderClass} 
    isFullscreenRender={isFullscreenRender}
    onCompact={() => layoutRenderer?.compact()}
    onResetLayout={() => layoutRenderer?.resetLayout()}
    nodeType="enginev" 
    currentLayout={layoutRenderer?.getCurrentLayout()}
    currentTabGroups={layoutRenderer?.getCurrentTabGroups()}
    onApplyLayout={(layout, tabGroups) => layoutRenderer?.applyLayout(layout, tabGroups)}
    canCreateTab={true}
    onCreateTab={(blockIds) => layoutRenderer?.createTab(blockIds)}
    layoutMode={isFullscreenRender ? 'fullscreen' : 'normal'}
  >
    {#snippet children()}
      <NodeLayoutRenderer
        bind:this={layoutRenderer}
        nodeId={nodeId}
        nodeType="enginev"
        isFullscreen={isFullscreenRender}
        defaultFullscreenLayout={ENGINEV_DEFAULT_GRID_LAYOUT}
      >
        {#snippet renderBlock(blockId: string)}
          {@render renderBlockContent(blockId)}
        {/snippet}
      </NodeLayoutRenderer>
    {/snippet}
  </NodeWrapper>
  
  {#if !isFullscreenRender}
    <Handle type="source" position={Position.Right} class="bg-primary!" />
  {/if}
</div>
