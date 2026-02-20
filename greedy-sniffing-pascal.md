# Plan: Fix Ticket Number Generation untuk TimbangBinGeneral

## Context

**Problem:** Ticket number `G260000001` sudah ada di `weighing_general` (ID: 413884663933833217), tapi saat 2nd weighing untuk transaksi baru (ID: 413892340487426049), system generate ticket number yang sama `G260000001` lagi, bukan `G260000002`.

**Root Cause:** Method `getMaxSequenceWithoutBinGeneral()` di `WeighingTransactionMapper.java:660-664` query tabel yang SALAH:

```java
@Select("SELECT COALESCE(MAX(CAST(SUBSTRING(ticket_number, 4, 8) AS UNSIGNED)), 0) "
    + "FROM weighing_transactions "  // <-- SALAH! Harusnya weighing_general
    + "WHERE ticket_number LIKE CONCAT(#{datePart}, '_______%')")
Integer getMaxSequenceWithoutBinGeneral(@Param("datePart") String datePart);
```

Query mencari max sequence di `weighing_transactions`, padahal ticket untuk General ada di `weighing_general`.

## Solution

### Files to Modify
1. `src/main/java/com/mkl/wbs/mapper/WeighingGeneralMapper.java` - Tambah method query max sequence
2. `src/main/java/com/mkl/wbs/service/WeighingTransactionService.java` - Update `generateTicketNumberByDateGeneral()` untuk pakai mapper yang benar

### Changes Required

**1. Tambah method di `WeighingGeneralMapper.java`:**

```java
@Select("SELECT COALESCE(MAX(CAST(SUBSTRING(ticket_number, 4, 7) AS UNSIGNED)), 0) "
    + "FROM weighing_general "
    + "WHERE ticket_number LIKE CONCAT('G', #{datePart}, '______%')")
Integer getMaxSequenceGeneral(@Param("datePart") String datePart);
```

**2. Update `WeighingTransactionService.java` di method `generateTicketNumberByDateGeneral()`:**

Ganti:
```java
Integer maxSequence = mapper.getMaxSequenceWithoutBinGeneral(yearPart);
```

Menjadi:
```java
Integer maxSequence = weighingGeneralMapper.getMaxSequenceGeneral(yearPart);
```

Perlu inject `WeighingGeneralMapper` ke service jika belum ada.

## Verification

1. Build project: `mvn clean compile`
2. Test:
   - Buka `TimbangBinGeneral`
   - Lakukan 1st weighing → ticket number NULL
   - Lakukan 2nd weighing → ticket number harus `G260000002` (bukan `G260000001`)
   - Save & Print → harus berhasil tanpa duplicate error
