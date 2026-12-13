---
name: srt-blog
description: Verilen .srt altyazı dosyasını analiz eder ve references/sablon.md yapısına birebir sadık kalarak blog/ klasörüne standart blog yazısı üretir.
---

# SRT'den Standart Blog Yazısı Üretme

1. Kullanıcı tarafından belirtilen `.srt` dosyasını oku.
2. `.agents/skills/srt-blog/references/sablon.md` dosyasındaki yapıyı, başlık hiyerarşisini ve YAML frontmatter alanlarını şablon olarak al.
3. Altyazı içeriğini bu şablona göre yapılandır; anlatıcıya sadık kal ancak konuşma dilini okunabilir bir blog makalesine dönüştür.
4. Çıktıyı `posts/<kaynak-dosya-adi-ile-slug>/index.qmd` yoluna kaydet ve işlem bitince yalnızca oluşturulan dosya yolunu bildir.