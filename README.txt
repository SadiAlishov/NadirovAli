GUNDEM CMS — PROFESSIONAL V5
================================

LAYIHE FAYLLARI
- index.html   : Xebər portalı, admin paneli və redaktor interfeysi
- style.css    : Responsive dizayn, typografiya və animasiyalar
- script.js    : Xəbərlər, CMS əməliyyatları, qeydiyyat və redaktor funksiyaları

ISƏ SALMA
1. ZIP arxivini çıxarın.
2. Layihə qovluğunu terminalda açın.
3. Bu əmri icra edin: python -m http.server 8000
4. Brauzerdə http://localhost:8000 ünvanına daxil olun.

DEMO ADMIN
İstifadəçi adı: admin
Şifrə: admin123

REDAKTOR FUNKSIYALARI
- Xəbər yaratmaq, redaktə etmək və silmək
- Yayımla və qaralama statusu
- Başlıq, xülasə, tam mətn, kateqoriya və müəllif
- Mətn formatlama: qalın, maili, H2/H3, sitat, siyahı və ayırıcı
- Canlı məqalə önizləməsi
- Şəkil URL-i, alternativ mətn və önizləmə
- SEO slug, SEO başlığı və SEO təsviri sahələri
- Simvol, söz və təxmini oxu vaxtı sayğacları
- Köhnə V4/V3/V2 brauzer yaddaşından məqalələrin köçürülməsi

QEYDLƏR
- Xəbərlər və bəzi hesab məlumatları cari brauzerin localStorage/sessionStorage yaddaşında saxlanılır.
- Sayt front-end prototipidir. Real ictimai xidmət üçün server, verilənlər bazası,
  təhlükəsiz server tərəfli autentifikasiya, rol icazələri, CSRF/XSS qorunması,
  media yükləmə sistemi və audit jurnalı tələb olunur.
- Nümunə xəbərlər demo məzmundur, aktual xəbər kimi qəbul edilməməlidir.
- SEO sahələri məlumat kimi saxlanır; server tərəfli marşrutlaşdırma və dinamik
  meta tag sistemi bu prototipə daxil deyil.
