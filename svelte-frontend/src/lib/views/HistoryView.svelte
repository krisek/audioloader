<script>
  import { onMount } from 'svelte'
  import { fetchSpec, loadFavourites } from '../stores/content.js'
  import { historyQuery, setView } from '../stores/nav.js'
  import { setSetting } from '../stores/config.js'
  import LibrarySearchResults from '../components/ui/LibrarySearchResults.svelte'
  import ViewToggle from '../components/ui/ViewToggle.svelte'
  import MediaCollection from '../components/ui/MediaCollection.svelte'
  import EmptyState from '../components/ui/EmptyState.svelte'
  import LoadingSkeleton from '../components/ui/LoadingSkeleton.svelte'

  let items = $state([])
  let loading = $state(true)
  let error = $state('')
  let searchActive = $derived($historyQuery.trim().length >= 3)

  // Opening a result jumps to Folders in that directory and leaves search mode.
  function openFound(name) {
    setSetting('last_directory', name)
    historyQuery.set('')
    setView('folders')
  }

  // Load history; on failure keep retrying with backoff 1,2,4,8,8... s (reset on success).
  onMount(() => {
    let stopped = false
    let timer
    async function load(attempt = 0) {
      try {
        // Favourites first so the heart flags are right (fixes the legacy race).
        await loadFavourites().catch(() => {})
        const list = await fetchSpec('history') // server already sends newest first
        if (stopped) return
        items = list
        error = ''
        loading = false
      } catch (e) {
        if (stopped) return
        error = `Could not load history: ${e.message || e}`
        loading = false
        timer = setTimeout(() => load(attempt + 1), Math.min(1000 * 2 ** attempt, 8000))
      }
    }
    load()
    return () => {
      stopped = true
      clearTimeout(timer)
    }
  })
</script>

<div class="p-4">
  <div class="mb-4 flex items-center justify-between gap-3">
    <input
      type="search"
      bind:value={$historyQuery}
      placeholder="Search the library (3+ characters)"
      aria-label="Search the music library"
      class="h-touch min-h-touch min-w-0 flex-1 rounded-lg border border-surface-600 bg-surface-800 px-4 text-ink placeholder:text-ink-faint focus:border-accent-500 focus:outline-none"
    />
    <ViewToggle />
  </div>

  {#if searchActive}
    <LibrarySearchResults query={$historyQuery} onopen={openFound} />
  {:else if error}
    <EmptyState tone="error" title="Couldn't load history" message={error} actionLabel="Try again" onaction={() => location.reload()} />
  {:else if loading}
    <LoadingSkeleton label="Loading history" />
  {:else if !items.length}
    <EmptyState icon="clock" title="History is empty" message="Albums you play will show up here." />
  {:else}
    <MediaCollection {items} grouped={false} />
  {/if}
</div>
