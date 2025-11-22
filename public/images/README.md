# Folder Images

Letakkan foto-foto Tunjungan Street di folder ini.

## Format yang didukung
- JPG/JPEG
- PNG
- WebP

## Naming Convention
Disarankan menggunakan nama file yang deskriptif, contoh:
- `tunjungan-heritage-1.jpg`
- `tunjungan-architecture-1.jpg`
- `tunjungan-street-1.jpg`

## Update Data Foto

Setelah menambahkan foto, update array `photos` di `src/App.vue` dengan path yang sesuai:

```javascript
{
  id: 1,
  src: '/images/nama-file-foto.jpg',
  title: 'Judul Foto',
  category: 'heritage', // atau 'architecture' atau 'street'
  description: 'Deskripsi foto'
}
```

