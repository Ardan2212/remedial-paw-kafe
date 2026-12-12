<script lang="ts">
 import type { Menu } from "#lib/api.ts";

 let { menu }: { menu: Menu } = $props();
 const tersedia = $derived(menu.stok > 0);
</script>

<article class="kartu-menu" class:tersedia class:habis={!tersedia}>
 <div class="atas">
 <span class="kategori">{menu.kategori}</span>
 <span class="badge">
 <span class="indikator"></span>
 {tersedia ? `Stok ${menu.stok}` : "Habis"}
 </span>
 </div>
 <h3>{menu.nama}</h3>
 <div class="bawah">
 <p class="harga">Rp {menu.harga.toLocaleString("id-ID")}</p>
 <span class="ket">{tersedia ? "Tersedia" : "Kosong"}</span>
 </div>
</article>

<style>
 .kartu-menu { background:#fff; border:1px solid var(--garis); border-radius:12px; padding:16px; display:flex; flex-direction:column; gap:10px; }
 .atas, .bawah { display:flex; justify-content:space-between; align-items:center; }
 .kategori { font-size:.72rem; letter-spacing:.04em; color:var(--cokelat); font-weight:600; }
 .badge { display:inline-flex; align-items:center; gap:6px; font-size:.75rem; padding:3px 10px; border-radius:999px; }
 .indikator { width:6px; height:6px; border-radius:50%; background:currentColor; }
 h3 { margin:0; font-family:var(--serif); font-size:1.1rem; }
 .harga { margin:0; font-weight:700; }
 .ket { font-size:.75rem; color:#888; }
 .tersedia .badge { background:#e6f5ec; color:#1e7a45; }
 .habis .badge { background:#fde8e8; color:#c0392b; }
 .habis h3, .habis .harga { color:#999; }
 .habis { background:#faf9f7; }
</style>
