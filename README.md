# Formula Culinae

GitHub Pages: ZIP içindeki dosya ve klasörleri repository köküne yükleyin. index.html kökte olmalıdır.

## Yeni tarif
1. recipes/_template klasörünü kopyalayın, ör. recipes/mercimek.
2. recipe.js içindeki id, tarih, fotoğraf yolu ve üç dilde içeriği düzenleyin.
3. Fotoğrafı photo.jpg olarak tarif klasörüne koyun.
4. index.html içinde app.js satırından önce `<script src="recipes/mercimek/recipe.js"></script>` ekleyin.
5. Commit changes.

Karnabahar fotoğrafı: kaynak görsel indirilemediği için uzaktaki sayfa görselinin fotoğraf bölümü CSS ile kırpılır. Yerel photo.jpg varsa öncelikle o kullanılır. Kaynak bağlantısı FOTO.txt içindedir. PDF klasörü isteğe bağlıdır; PDF bağlantıları otomatik eklenmez.
