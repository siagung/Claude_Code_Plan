# Rencana: Menampilkan URL Backup Service di DashboardForm

## Context
User ingin menampilkan URL `http://localhost:8085/backup-service` di dalam `DashboardForm` menggunakan JavaFX WebView. Saat ini, aplikasi menggunakan Java 11 dengan Swing UI framework (FlatLaf) dan belum memiliki integrasi JavaFX.

## File yang Akan Dimodifikasi

### 1. `pom.xml`
**Path:** `D:\Projects\MKL\WBSDUMAI\MKL.WBS\pom.xml`

Menambahkan dependensi JavaFX:
- `javafx-controls` - untuk kontrol JavaFX
- `javafx-web` - untuk WebView
- `javafx-swing` - untuk integrasi JFXPanel dengan Swing

### 2. `DashboardForm.java` (dimodifikasi)
**Path:** `D:\Projects\MKL\WBSDUMAI\MKL.WBS\src\main\java\com\mkl\wbs\ui\child\DashboardForm.java`

Menambahkan tab baru "Backup Service" yang menampilkan WebView dengan URL `http://localhost:8085/backup-service`.

## Implementasi Detail

### Langkah 1: Tambahkan JavaFX Dependencies ke pom.xml
```xml
<!-- JavaFX Dependencies -->
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-controls</artifactId>
    <version>17.0.13</version>
</dependency>
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-web</artifactId>
    <version>17.0.13</version>
</dependency>
<dependency>
    <groupId>org.openjfx</groupId>
    <artifactId>javafx-swing</artifactId>
    <version>17.0.13</version>
</dependency>
```

### Langkah 2: Modifikasi DashboardForm.java

Tambahkan:
1. Import statements untuk JavaFX
2. Method untuk membuat panel WebView
3. Tab baru "Backup Service" di JTabbedPane

**Struktur kode yang akan ditambahkan:**

```java
// Import JavaFX
import javafx.application.Platform;
import javafx.embed.swing.JFXPanel;
import javafx.scene.Scene;
import javafx.scene.web.WebView;
import javafx.scene.web.WebEngine;

// Di dalam constructor dengan MainFrame:
// Tambahkan tab Backup Service
JPanel backupServicePanel = createBackupServicePanel();
dashboardTabs.addTab("Backup Service", backupServicePanel);

// Method baru:
private JPanel createBackupServicePanel() {
    JPanel panel = new JPanel(new BorderLayout());
    JFXPanel jfxPanel = new JFXPanel();

    Platform.runLater(() -> {
        WebView webView = new WebView();
        WebEngine webEngine = webView.getEngine();
        webEngine.load("http://localhost:8085/backup-service");

        Scene scene = new Scene(webView);
        jfxPanel.setScene(scene);
    });

    panel.add(jfxPanel, BorderLayout.CENTER);
    return panel;
}
```

## Catatan Penting

1. **JavaFX Threading**: JavaFX harus dijalankan di JavaFX Application Thread menggunakan `Platform.runLater()`
2. **JFXPanel**: Komponen ini menjembatani antara Swing dan JavaFX
3. **Kompatibilitas Java 11**: JavaFX 17 compatible dengan Java 11+

## Verifikasi

1. Build project dengan `mvn clean package`
2. Jalankan aplikasi
3. Buka DashboardForm
4. Pastikan tab "Backup Service" muncul dan menampilkan halaman dari URL yang ditentukan
5. Verifikasi bahwa service di `http://localhost:8085/backup-service` sedang berjalan
