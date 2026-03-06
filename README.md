# LegendaryHub v2

Windows icin guvenli, menu tabanli bir PowerShell kontrol merkezi.

## Ozellikler

- Sistem ozeti (OS, CPU, RAM, uptime, admin durumu)
- Ag testi (Cloudflare, Google DNS, GitHub, Microsoft)
- Temp temizligi (onayli)
- Buyuk dosya analizi (Top 20)
- Hizli yedek (robocopy ile)
- Sistem raporu uretimi
- RAM kullanimina gore process listesi
- Onayli process kapatma
- Gunluk rapor icin Windows Task Scheduler gorevi
- Log, rapor ve yedek klasorleri otomatik olusturma

## Proje Yapisi

```text
LegendaryHub/
  LegendaryHub.ps1
  README.md
  Run-LegendaryHub.bat
  logs/
  reports/
  backups/
```

## Kurulum ve Calistirma

```powershell
cd C:\Users\pc\LegendaryHub
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\LegendaryHub.ps1
```

Alternatif: `Run-LegendaryHub.bat` dosyasina cift tiklayarak da acabilirsin.

## Otomatik Rapor Modu

```powershell
.\LegendaryHub.ps1 -AutoReport
```

## GitHub'a Yukleme

```powershell
cd C:\Users\pc\LegendaryHub
git init
git add .
git commit -m "feat: add LegendaryHub v2"
git branch -M main
git remote add origin https://github.com/<kullanici>/<repo>.git
git push -u origin main
```

## Guvenlik Notu

- Script, riskli islemlerde (temizlik, process kapatma) onay ister.
- Yonetici isteyen gorevler admin hakki olmadan calismaz.
- Kritik islemler `logs/` altina yazilir.
