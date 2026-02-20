# Rencana Implementasi: Sudut Dialog dengan Visual Panel

## Context
User ingin memodifikasi menu **Timbang -> Check Sudut** (`SudutTestingFrame`) untuk menampilkan dialog yang lebih baik ketika button Add atau Edit diklik. Dialog baru akan menggunakan visualisasi dari `LabelOverImageLayered` sebagai base, dengan tambahan input fields untuk `total_berat`, `catatan`, `toleransi_sudut`, dan button Save/Cancel.

## Temuan Penting

### Schema tb_sudut (7 posisi timbang):
| Field | Diff Field |
|-------|------------|
| front_left | front_left_diff |
| front_right | front_rigth_diff (typo in schema) |
| center_left | center_left_diff |
| center_middle | center_middle_diff |
| center_right | center_right_diff |
| back_left | back_left_diff |
| back_right | back_right_diff |

**Decision:** Gunakan 7 posisi saja (sesuai schema dan LabelOverImageLayered). Hapus `front_middle` dan `back_middle` dari dialog.

### LabelOverImageLayered (7 posisi):
Index mapping:
- 0: Front Right
- 1: Mid Right
- 2: Back Right
- 3: Mid Center
- 4: Front Left
- 5: Mid Left
- 6: Back Left

## File yang Akan Dibuat

### 1. SudutDialog.java
**Lokasi:** `src/main/java/com/mkl/wbs/ui/dialog/SudutDialog.java`

Dialog class dengan fitur:
- **Top Panel:** Visual panel (truck image dengan 7 posisi timbang)
- **Middle Panel:** Input fields
  - Total Berat (berat yang akan dicek)
  - Toleransi Sudut
  - 7 input fields untuk setiap posisi timbang (terhubung dengan visual)
  - Catatan (text area)
- **Bottom Panel:** Button Save dan Cancel
- **Status Display:** Menampilkan status NORMAL/WARNING/ERROR berdasarkan toleransi

### 2. SudutVisualPanel.java
**Lokasi:** `src/main/java/com/mkl/wbs/ui/component/SudutVisualPanel.java`

Enhanced visual component berdasarkan LabelOverImageLayered dengan fitur tambahan:
- Method untuk link text field ke visual
- Auto-update warna box berdasarkan status (hijau = normal, kuning = warning, merah = error)
- Click pada box akan focus ke text field yang sesuai

## File yang Akan Dimodifikasi

### SudutTestingFrame.java
**Lokasi:** `src/main/java/com/mkl/wbs/ui/child/SudutTestingFrame.java`

Perubahan:
1. Hapus inline dialog code (lines 324-577)
2. Update `addSudutTest()` untuk menggunakan SudutDialog
3. Update `editSudutTest()` untuk menggunakan SudutDialog
4. Remove unused form components (txtFrontMiddle, txtBackMiddle)

## Dialog Layout Design

```
+----------------------------------------------------------+
|  [Add/Edit Sudut Test]                                    |
+----------------------------------------------------------+
|  +----------------------------------------------------+  |
|  |          VISUAL PANEL (Truck Image)                |  |
|  |   Front Left    Mid Center    Front Right          |  |
|  |     [2010]        [2020]        [2020]             |  |
|  |                                                    |  |
|  |   Mid Left       [X]          Mid Right            |  |
|  |     [2010]                     [2020]              |  |
|  |                                                    |  |
|  |   Back Left                    Back Right          |  |
|  |     [2010]                      [2020]             |  |
|  +----------------------------------------------------+  |
|                                                          |
|  Total Berat:    [_______________]                       |
|  Toleransi:      [_______________]                       |
|                                                          |
|  Front Left: [___]   Front Right: [___]                  |
|  Mid Left:   [___]   Mid Center:  [___]   Mid Right: [___]|
|  Back Left:  [___]   Back Right:  [___]                  |
|                                                          |
|  Catatan:                                                |
|  [__________________________________________]             |
|  [__________________________________________]             |
|                                                          |
|  Status: [NORMAL/WARNING/ERROR]                          |
+----------------------------------------------------------+
|                    [Save]    [Cancel]                    |
+----------------------------------------------------------+
```

## Position Mapping (Visual Index <-> Model Field)

| Visual Index | Position Name  | Model Field    | TextField      |
|--------------|----------------|----------------|----------------|
| 0            | Front Right    | frontRight     | txtFrontRight  |
| 1            | Mid Right      | centerRight    | txtCenterRight |
| 2            | Back Right     | backRight      | txtBackRight   |
| 3            | Mid Center     | centerMiddle   | txtCenterMiddle|
| 4            | Front Left     | frontLeft      | txtFrontLeft   |
| 5            | Mid Left       | centerLeft     | txtCenterLeft  |
| 6            | Back Left      | backLeft       | txtBackLeft    |

## Status Calculation Logic

```java
String statusSudut = "NORMAL";
long maxDiff = 0;

for (int i = 0; i < 7; i++) {
    long diff = Math.abs(weight[i] - totalBerat);
    if (diff > maxDiff) maxDiff = diff;
}

if (maxDiff <= toleransi) {
    statusSudut = "NORMAL";
} else if (maxDiff <= toleransi * 2) {
    statusSudut = "WARNING";
} else {
    statusSudut = "ERROR";
}
```

## Implementation Steps

### Step 1: Create SudutVisualPanel.java
- Copy dari LabelOverImageLayered.java
- Tambahkan method:
  - `setTextField(int index, JTextField textField)` - link text field
  - `updateStatusColor(int index, String status)` - update warna box
  - `setWeight(int index, long weight)` - set weight value
- Modifikasi mouse click untuk focus ke text field

### Step 2: Create SudutDialog.java
- Constructor untuk Add mode dan Edit mode
- Layout: BorderLayout dengan visual panel di atas, form di tengah, buttons di bawah
- Implement real-time status calculation saat user mengetik
- Validasi input numerik
- Save logic: create atau update Sudut object

### Step 3: Modify SudutTestingFrame.java
- Import SudutDialog
- Replace `showSudutDialog()` dengan panggilan ke SudutDialog
- Remove inline dialog components
- Remove txtFrontMiddle dan txtBackMiddle (tidak ada di schema)

## Verification
1. Run aplikasi dan buka menu Timbang -> Check Sudut
2. Test Add button: dialog baru harus muncul dengan visual panel
3. Test input fields: ketik nilai dan lihat visual panel update
4. Test status calculation: masukkan nilai di luar toleransi dan verifikasi status berubah
5. Test Edit button: load data existing dan verifikasi semua field terisi
6. Test Save: simpan data dan verifikasi tersimpan di database
7. Test Cancel: dialog harus close tanpa menyimpan
