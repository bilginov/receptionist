# Telefon resepsiyonisti çekirdeği

> **English summary**
>
> An open-source, self-hostable core for an AI phone receptionist that answers calls and books appointments, aimed first at small businesses in Türkiye. Each business runs it with its own provider accounts. Nothing is resold or locked in.
>
> - **Booking engine:** idempotent inbox/outbox, durable reservations, lookup-based reconciliation when a provider result is unknown, and an optional CRM webhook.
> - **Integrations:** a [Retell AI](https://www.retellai.com/) conversation flow and webhook gateway, plus a Google Calendar adapter (OAuth, free/busy, event booking).
> - **Storage:** SQLite by default, PostgreSQL optional.
> - **Local dashboard:** a Turkish admin dashboard for businesses, hours and keys (`npm run dashboard:demo`).
> - **Offline demos and tests:** use synthetic data, need no provider accounts and send no network traffic. Node 22: `npm ci --ignore-scripts && npm test && npm run demo:autonomous`.
>
> **Status:** early (v0.1). The core and its offline tests are complete, but **live phone calls and live calendar access have not been validated yet**. Docs are currently in Turkish. Issues and PRs in English are welcome. Licensed under Apache-2.0.

Kendi hesaplarıyla kurulabilen telefon/randevu otomasyonu adayı. **Proje Apache-2.0 lisanslıdır; canlı telefon kabulü henüz yapılmadı. Retell ve canlı doğrulama yeni talimata kadar beklemededir.** Yerel demolar ücretsiz, sentetik ve sağlayıcı hesabı gerektirmez. Gerçek telefon, ses/model, hosting ve aktarım ücretleri ayrıca kullanıcıya aittir.

Bu inceleme dalında [yerel Türkçe dashboard](docs/dashboard.md) eklendi: `npm run dashboard:demo`. Canlı bağlantı ve deployment yapmaz; işletme/anahtar kayıtları etkinleştirme bekleyen taslaklardır.

Node >=22.13 <23 ile:

```sh
npm ci --ignore-scripts
npm run check:source
npm test
npm run demo:autonomous
```

Demo geçici veritabanında örnek saat/slot yükler; DTMF ve takvim yanıtını simüle eder, dosyalarını temizler. Sesli arama yapmaz. Kalıcı `start:local` örnek randevu yüklemez. Kaynak paketindeki manifest kontrolü dosya değişikliğini bulur; yayıncının kimliğini veya güvenilirliğini doğrulamaz.

- [İlk kurulum ve örnek veriler](docs/quickstart.md)
- [Google / Retell kurulumu](docs/provider-setup.md)
- [HTTPS ingress, sağlık ve işletim](docs/deployment-runbook.md)
- [Yedekleme ve geri yükleme](docs/backup-restore.md)
- [Güvenli yükseltme ve eski veriler](docs/upgrade-guide.md)
- [PostgreSQL](docs/postgres.md), [API](docs/api.md), [tehdit modeli](docs/threat-model.md)
- [Saklama](docs/retention-policy.md), [maliyet](docs/cost-retention.md), [kalan kabul işleri](docs/readiness-backlog.md)
- [Katkı](CONTRIBUTING.md), [Apache-2.0 lisansı](LICENSE) ve [kapsamı](LICENSE-OPTIONS.md), [bağımlılık bildirimleri](THIRD-PARTY-NOTICES.md)

Çekirdek idempotent inbox/outbox, kalıcı rezervasyon, bilinmeyen sonuçta lookup, Google OAuth/freeBusy sözleşmesi, Retell flow/monitor lease ve isteğe bağlı CRM webhook içerir. İnsan aktarım node'u gerçek kişinin yanıt verdiğini kanıtlamaz. Production purge, genel müşteri DB migration aracı ve operatör replay UI yoktur. n8n gerekli değildir.
