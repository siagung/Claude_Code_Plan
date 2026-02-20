# Rencana: Format serialno di timbangan1_list.php

## Context
User ingin menampilkan `serialid` dengan format 8 digit (zero-padded) jika `serialno` bernilai null di tabel tb_rawm_timbang.

Contoh:
- serialid 1 → 00000001
- serialid 193 → 00000193

---

## File yang Akan Dimodifikasi

**`app/Views/admin/timbang/timbangan1_list.php`**

### Lokasi Perubahan
Line 141:
```php
<a href="<?php echo url('timbang/timbangan1/view/' . $row->id); ?>"><?php echo $row->serialno; ?></a>
```

### Perubahan Menjadi:
```php
<a href="<?php echo url('timbang/timbangan1/view/' . $row->id); ?>"><?php echo $row->serialno ?? str_pad($row->serialid, 8, '0', STR_PAD_LEFT); ?></a>
```

---

## Penjelasan
- Gunakan null coalescing operator `??` untuk cek apakah `serialno` null
- Jika null, gunakan `str_pad()` untuk format `serialid` menjadi 8 digit dengan leading zeros
- `str_pad($row->serialid, 8, '0', STR_PAD_LEFT)` akan menambahkan angka 0 di sebelah kiri hingga mencapai 8 digit

---

## Verification
1. Buka halaman timbangan1_list di browser
2. Cek data yang memiliki `serialno` = null, harus tampil sebagai 8 digit (contoh: 00000001)
3. Cek data yang memiliki `serialno` tidak null, harus tampil seperti biasa
