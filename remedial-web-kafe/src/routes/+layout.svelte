<script lang="ts">
 import type { Snippet } from "svelte";
 import { sesi } from "#lib/auth.svelte.ts";

 let { children }: { children: Snippet } = $props();
</script>

<header class="navbar">
 <div class="nav-inner">
 <a href="/" class="brand">
 <span class="dot"></span>
 Kafe Kampus
 </a>
 <nav class="nav-links">
 <a href="/">Beranda</a>
 <a href="/menu">Katalog Menu</a>
 <a href="/admin/menu">Admin</a>
 {#if !sesi.token}
 <a href="/login" class="nav-cta">Masuk</a>
 {/if}
 </nav>
 </div>
</header>

<main class="container">
 {@render children()}
</main>

<style>
:root { --bg:#f8f6f1; --ink:#1c1814; --cokelat:#8a5a3b; --garis:#e8e3da; --serif:"Playfair Display", Georgia, serif; --sans:"Inter", system-ui, sans-serif; }
:global(*) { box-sizing:border-box; }
:global(body) { margin:0; background:var(--bg); color:var(--ink); font-family:var(--sans); line-height:1.5; }
:global(a) { color:inherit; text-decoration:none; }
:global(h1), :global(h2) { font-family:var(--serif); margin:0 0 6px; }
:global(.container) { max-width:1000px; margin:0 auto; padding:28px 20px 60px; }
:global(.navbar) { border-bottom:1px solid var(--garis); background:#fcfbf8; }
:global(.nav-inner) { max-width:1000px; margin:0 auto; padding:14px 20px; display:flex; justify-content:space-between; align-items:center; }
:global(.brand) { font-family:var(--serif); font-weight:700; display:flex; align-items:center; gap:8px; }
:global(.dot) { width:9px; height:9px; border-radius:50%; background:var(--cokelat); }
:global(.nav-links) { display:flex; gap:18px; align-items:center; font-size:.85rem; }
:global(.nav-cta) { background:var(--ink); color:#fff; padding:5px 14px; border-radius:999px; }
:global(.hero) { padding:60px 0; max-width:640px; }
:global(.eyebrow) { color:var(--cokelat); font-size:.85rem; font-weight:600; }
:global(.hero h1) { font-size:2.6rem; line-height:1.15; margin:10px 0 14px; }
:global(.lead) { color:#5b544c; }
:global(.hero-actions) { display:flex; gap:10px; margin-top:22px; }
:global(.btn-primary), :global(.btn-secondary), :global(.btn-ghost), :global(.btn-submit), :global(.btn-sm), :global(.btn-logout) { font:inherit; cursor:pointer; border-radius:8px; padding:9px 16px; border:1px solid var(--ink); }
:global(.btn-primary), :global(.btn-submit) { background:var(--ink); color:#fff; }
:global(.btn-secondary), :global(.btn-ghost), :global(.btn-sm), :global(.btn-logout) { background:#fff; color:var(--ink); border-color:var(--garis); }
:global(.btn-sm) { padding:4px 10px; font-size:.78rem; }
:global(.btn-sm.danger) { color:#c0392b; }
:global(button:disabled) { opacity:.6; cursor:wait; }
:global(.page-head) { display:flex; justify-content:space-between; align-items:flex-start; gap:12px; margin-bottom:18px; }
:global(.subtitle), :global(.muted), :global(.meta) { color:#7b746b; font-size:.9rem; margin:0; }
:global(.status-pill) { font-size:.75rem; padding:5px 12px; border-radius:999px; }
:global(.status-pill.online) { background:#e6f5ec; color:#1e7a45; }
:global(.status-pill.offline) { background:#fff3d6; color:#9a6a00; }
:global(.filter-bar) { display:flex; gap:10px; margin-bottom:10px; }
:global(.filter-bar input) { flex:1; }
:global(input), :global(select) { font:inherit; padding:9px 12px; border:1px solid var(--garis); border-radius:8px; background:#fff; width:100%; }
:global(.grid-menu) { display:grid; grid-template-columns:repeat(auto-fill,minmax(250px,1fr)); gap:14px; margin-top:12px; }
:global(.empty-state) { padding:40px; text-align:center; color:#7b746b; background:#fff; border-radius:12px; }
:global(.auth-wrap) { display:flex; justify-content:center; padding-top:40px; }
:global(.auth-card) { background:#fff; border:1px solid var(--garis); border-radius:14px; padding:26px; width:100%; max-width:380px; }
:global(.auth-head p) { color:#7b746b; font-size:.85rem; margin:0 0 16px; }
:global(.form-login), :global(.form-menu) { display:flex; flex-direction:column; gap:12px; }
:global(label) { display:flex; flex-direction:column; gap:5px; font-size:.82rem; font-weight:600; }
:global(.galat), :global(.pesan) { font-size:.85rem; margin-top:12px; }
:global(.galat) { color:#c0392b; background:#fdecec; padding:10px 14px; border-radius:8px; list-style:none; }
:global(.pesan) { background:#e6f5ec; color:#1e7a45; padding:10px 14px; border-radius:8px; }
:global(.pesan.is-error) { background:#fdecec; color:#c0392b; }
:global(.admin-bar) { display:flex; justify-content:space-between; align-items:center; background:#fff; border:1px solid var(--garis); border-radius:12px; padding:10px 16px; margin-bottom:16px; }
:global(.admin-info) { display:flex; gap:10px; align-items:center; }
:global(.admin-title) { font-family:var(--serif); font-weight:700; }
:global(.user-pill) { background:#f0ece4; font-size:.75rem; padding:3px 10px; border-radius:999px; }
:global(.admin-grid) { display:grid; grid-template-columns:300px 1fr; gap:16px; align-items:start; }
:global(.panel) { background:#fff; border:1px solid var(--garis); border-radius:12px; padding:18px; }
:global(.panel-head) { display:flex; justify-content:space-between; align-items:center; }
:global(.count) { background:#f0ece4; font-size:.75rem; padding:3px 10px; border-radius:999px; }
:global(.row-2) { display:grid; grid-template-columns:1fr 1fr; gap:10px; }
:global(.aksi-form) { display:flex; gap:8px; }
:global(.aksi-form .btn-primary) { flex:1; }
:global(.tabel-menu) { width:100%; border-collapse:collapse; font-size:.88rem; }
:global(.tabel-menu th) { text-align:left; font-size:.72rem; color:#8a837a; padding:8px; }
:global(.tabel-menu td) { padding:10px 8px; border-top:1px solid var(--garis); }
:global(.right) { text-align:right; }
:global(.aksi-kolom) { text-align:right; white-space:nowrap; }
:global(.item-cat) { font-size:.72rem; color:#8a837a; }
:global(.nowrap) { white-space:nowrap; }
:global(.stok-tag) { background:#e6f5ec; color:#1e7a45; padding:2px 10px; border-radius:999px; font-size:.8rem; }
:global(.stok-tag.habis) { background:#fde8e8; color:#c0392b; }
:global(tr.editing) { background:#faf6ee; }
:global(.table-wrap) { overflow-x:auto; }
@media (max-width:760px) { :global(.admin-grid) { grid-template-columns:1fr; } :global(.hero h1) { font-size:2rem; } }
</style>
