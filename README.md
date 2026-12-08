# hangel for Claude

Read-only access to public data on hangel, a social impact platform based in Türkiye (Turkey): NGOs, events, volunteering, open grant calls, donation-through-shopping stores and products, a civil-society library and hangel News, an independent international news portal about civil society; platform_info lists the pages for registering an association, foundation or club and for the event management panel, volunteering and disaster mode. Queries in 12 languages; every tool has an output schema; list tools are paginated with cursors.

The plugin bundles four skills and connects Claude to the public, read-only hangel connector (https://hangel.org). It also installs as a [Gemini CLI extension](#install-in-gemini-cli) and an Antigravity CLI plugin. [Türkçe bölüm aşağıda.](#türkçe)

## About hangel

hangel is a social impact platform based in Türkiye (Turkey) that makes doing good part of everyday life. It brings NGOs (associations and foundations), volunteers, student clubs, brands and public institutions together on one transparent platform: shopping becomes donations, skills become volunteering, events become lasting solidarity. Open grant calls and a civil-society library are free for everyone. hangel News is an independent international news portal about civil society. Associations, foundations and student clubs register their organisation for free (/register-organization) and run events with the event management panel (registration, QR check-in, name badges, certificates), post volunteering opportunities in the volunteering portal, and have hangel disaster mode, which also works without internet and does not replace 112.

### What hangel offers

- Event Management: Registration and RSVP, QR check-in, name badges, certificates, multi-location events and a "find by selfie" photo gallery. (https://hangel.org/features/etkinlik-yonetimi)
- Volunteer Listing Management: Skill-based listings, percentage match, bulk approval, coordinator assignment and an hours & impact report. (https://hangel.org/features/gonulluluk-yonetimi)
- Virtual PBX (Call Center): Call from your browser with a headset, bring your own line, call recording, notes and disposition tracking. (https://hangel.org/features/sanal-santral)
- Bulk Mail and SMS: Quota-based bulk SMS and email to segment or CSV recipients; personalization with variables and credit packages. (https://hangel.org/features/toplu-mesajlasma)
- Website Management: A code-free, brand-specific corporate website; live in one click with a free domain or your own. (https://hangel.org/features/web-sitesi)
- Transparency Index: A 0–100 transparency score from your documents and reports; document verification and a public trust badge on your profile. (https://hangel.org/features/seffaflik-endeksi)
- Demographic Analysis: See your supporter base’s age, city, profession and interest distribution with live charts, and decide with data. (https://hangel.org/features/demografi-analizi)
- hangel proje (Grant Applications): Open grant calls, AI that reads the guidelines line by line, rule-compliant budgets, reviewer-grade checks and an application file in the funder’s own format. (https://hangel.org/proje)
- Write your project (Projeni Yaz): the grant application tool of hangel proje. You choose who you apply as; open calls are filtered by fit, and AI prepares an application draft to the official call guide. (https://hangel.org/projeni-yaz)
- Saye (Video Meetings): Our own meeting room in the browser, as an app or in the Mac/Windows app: meeting codes, invitations, reminders, translation, polls, prize draws, quizzes and exams, automatic check-in and certificates. (https://hangel.org/saye)
- hangel Sahne (stage presentation): an event screen with live captions and translation. (https://hangel.org/sahne)
- Certificate Verification: Enter your hangel certificate code and we'll verify it. (https://hangel.org/verify)
- Urgent blood requests: consent-based urgent blood calls by blood type, with hospital address and directions; donors answer with one tap. (https://hangel.org/blood)
- hangel Club: A free digital home for university and high-school clubs. (https://hangel.org/club)
- Student Clubs: discover university and high school clubs registered on hangel. (https://hangel.org/clubs)
- Map: See upcoming events, volunteering opportunities and NGOs in your city on one map: filter by city, district, date and type, and get directions. (https://hangel.org/map)

## What is in the plugin

| Skill | Use it when |
| --- | --- |
| `find-volunteering` | You want to find where to volunteer by city, cause, skills or online. |
| `plan-ngo-event-call` | An NGO, club or institution plans an event and needs a volunteer call and announcement. |
| `scan-funding-calls` | You want to shortlist the grant and funding calls that are open now. |
| `shop-and-donate` | You want to understand hangel Market donation rates and compare products or stores. |

The plugin's `.mcp.json` points at `https://hangel.org/api/mcp` (Streamable HTTP, no authentication). The connector exposes ten read-only tools: `search`, `fetch`, `search_ngos`, `list_events`, `list_volunteering`, `list_open_funds`, `search_products`, `list_stores`, `search_library` and `platform_info`. Full documentation, example prompts and the server card are at <https://hangel.org/developers/claude>.

## Install

- **claude.ai or Claude Desktop:** zip this folder, then open Customize > Plugins > Add > Upload plugin and select the zip. Connect the bundled connector from the plugin's Connectors tab.
- **Claude Code:** run `claude --plugin-dir ./hangel-plugin` from the folder that contains this one, or install it from a marketplace once it is listed.

## Install in Gemini CLI

The same repository is also a [Gemini CLI extension](https://geminicli.com/docs/extensions/) (`gemini-extension.json` and `GEMINI.md` at the root). It connects Gemini CLI to the same public MCP server (`httpUrl`: `https://hangel.org/api/mcp`) and loads the four skills above.

```sh
gemini extensions install https://github.com/hangelapp/hangel-plugin
```

Restart Gemini CLI, then check with `gemini extensions list` and `gemini mcp list`. Update later with `gemini extensions update hangel`.

Since 18 June 2026 Google serves Gemini CLI to Gemini Code Assist Standard and Enterprise licences and to paid API keys; Google AI Pro, Ultra and free-tier accounts use Antigravity CLI instead. For Antigravity CLI the repository also carries a `plugin.json` and an `mcp_config.json` at the root:

```sh
agy plugin install https://github.com/hangelapp/hangel-plugin
```

This is not a Google product. Gemini and Antigravity are trademarks of Google.

## Example prompts

- "What environmental volunteering opportunities are open right now?"
- "Help our NGO plan a tree-planting day in November and write the volunteer call."
- "Which grant and funding calls for youth organisations are open now? Sort them by deadline."
- "Show running shoes on hangel Market, starting with the highest donation rate."

## Data and privacy

The plugin runs nothing on your computer and stores nothing. When a skill uses the connector, Claude sends only the search phrase and filters (such as a keyword, a city or a limit) to `https://hangel.org/api/mcp`, and the connector returns records that are already public on hangel.org. No account, name or email is requested, and your conversation is not read. Private, invite-only, employee-only, test and demo records are excluded. Standard server logs at hangel can include technical request data such as IP address and time. Privacy policy: <https://hangel.org/policies/privacy>.

## Limits

Most records are in Turkish. The connector is read-only: it cannot apply, register, create events or buy. Fair use is 120 requests per minute per IP address. hangel builds and runs this plugin. It is not an Anthropic product, and Claude is a trademark of Anthropic.

## Support

Questions, bug reports and security matters: info@hangel.org. Help center: <https://hangel.org/support>. To report a vulnerability, see <https://hangel.org/guvenlik#acik-bildirimi>.

## License

MIT, see [LICENSE](LICENSE).

---

## Türkçe

hangel, iyiliği günlük hayatın bir parçası hâline getiren, Türkiye merkezli bir toplumsal etki platformudur. STK'ları (dernek ve vakıflar), gönüllüleri, öğrenci kulüplerini, markaları ve kamu kurumlarını şeffaf bir platformda buluşturur: alışveriş bağışa, beceri gönüllülüğe, etkinlik kalıcı bir dayanışmaya dönüşür. Açık hibe ve fon çağrıları ile sivil toplum kütüphanesi de herkese açıktır. hangel News, sivil toplum üzerine haber yapan bağımsız, uluslararası bir haber portalıdır. Dernekler, vakıflar ve öğrenci kulüpleri kuruluşlarını ücretsiz kaydeder (/register-organization); etkinlik yönetim paneliyle etkinlik yürütür (kayıt, QR ile giriş, yaka kartı, sertifika), gönüllülük portalında gönüllülük ilanı açar ve internet olmadan da çalışan, 112’nin yerine geçmeyen hangel afet modundan yararlanır.

**hangel neler sunar.**

- Etkinlik Yönetimi: Kayıt ve RSVP, QR ile giriş, yaka kartı, sertifika, çok noktalı etkinlik ve "selfie ile bul" fotoğraf galerisi. (https://hangel.org/features/etkinlik-yonetimi)
- Gönüllülük İlan Yönetimi: Yetenek bazlı ilanlar, yüzde uyum eşleştirmesi, toplu onay, koordinatör atama ve saat & etki raporu. (https://hangel.org/features/gonulluluk-yonetimi)
- Sanal Santral (Çağrı Merkezi): Tarayıcıdan kulaklıkla arama, kendi hattınızı bağlama, çağrı kaydı, görüşme notu ve sonuç takibi. (https://hangel.org/features/sanal-santral)
- Toplu Mail ve SMS: Segment veya CSV alıcılara kotalı toplu SMS ve e-posta; değişkenlerle kişiselleştirme ve kontör paketleri. (https://hangel.org/features/toplu-mesajlasma)
- Web Sitesi Yönetimi: Kodsuz, markanıza özel kurumsal web sitesi; ücretsiz alan adı ya da kendi alan adınızla tek tıkla yayında. (https://hangel.org/features/web-sitesi)
- Şeffaflık Endeksi: Belge ve raporlarınızla 0–100 arası şeffaflık puanı; belge doğrulama ve profilinizde halka açık güven rozeti. (https://hangel.org/features/seffaflik-endeksi)
- Demografi Analizi: Destekçi tabanınızın yaş, şehir, meslek ve ilgi dağılımını canlı grafiklerle görün, kararlarınızı veriyle alın. (https://hangel.org/features/demografi-analizi)
- hangel proje (Hibe ve Fon Başvurusu): Açık hibe çağrıları, kılavuzu satır satır okuyan yapay zekâ, kurallara uygun bütçe, hakem gözüyle denetim ve fonun kendi biçiminde başvuru dosyası. (https://hangel.org/proje)
- Projeni Yaz: hangel proje'nin hibe başvurusu yazma aracıdır. Başvuru türünüzü seçersiniz; açık çağrılar size uygunluğuna göre süzülür, yapay zekâ resmî çağrı kılavuzuna göre başvuru taslağı hazırlar. (https://hangel.org/projeni-yaz)
- Saye (Görüntülü Toplantı): Tarayıcıda, uygulama gibi ya da Mac/Windows uygulamasında kendi toplantı odamız: toplantı kodu, davet, hatırlatmalar, çeviri, anket, çekiliş, ödüllü soru ve sınav, otomatik yoklama ve sertifika. (https://hangel.org/saye)
- hangel Sahne (sahne sunumu): canlı altyazı ve çeviri ile etkinlik ekranı. (https://hangel.org/sahne)
- Sertifika Doğrulama: hangel sertifika kodunu gir, doğrulayalım. (https://hangel.org/verify)
- Acil kan ilanları: kan grubuna göre onaya dayalı acil kan çağrıları; hastane adresi ve yol tarifi; bağışçı tek dokunuşla yanıt verir. (https://hangel.org/blood)
- hangel Club: Üniversite ve lise kulüpleri için ücretsiz dijital ev. (https://hangel.org/club)
- Öğrenci Kulüpleri: hangel'a kayıtlı üniversite ve lise kulüplerini keşfedin. (https://hangel.org/clubs)
- Harita: Şehrindeki yaklaşan etkinlikleri, gönüllülük ilanlarını ve STK'ları tek haritada gör: şehre, ilçeye, tarihe ve türe göre süz, yol tarifi al. (https://hangel.org/map)

hangel’ın herkese açık, salt okur bağlayıcısını Claude’a bağlar ve dört beceri ekler: gönüllülük fırsatı bulma (`find-volunteering`), STK için etkinlik ve gönüllü çağrısı planlama (`plan-ngo-event-call`), açık hibe ve fon çağrılarını tarama (`scan-funding-calls`) ve hangel Market’te alışverişten bağış oranlarını anlama ve karşılaştırma (`shop-and-donate`).

**Kurulum.** claude.ai ya da Claude masaüstü: klasörü zipleyin, Özelleştir > Eklentiler > Ekle > Eklenti yükle yolundan yükleyin; ardından eklentinin Bağlayıcılar sekmesinden hangel bağlayıcısını bağlayın. Claude Code: `claude --plugin-dir ./hangel-plugin`.

**Gemini CLI’ye kurulum.** Aynı depo bir Gemini CLI uzantısıdır (kökte `gemini-extension.json` ve `GEMINI.md`): aynı herkese açık MCP sunucusuna bağlar ve dört beceriyi yükler. Kurmak için `gemini extensions install https://github.com/hangelapp/hangel-plugin` komutunu çalıştırın, Gemini CLI’yi yeniden başlatın ve `gemini extensions list` ile `gemini mcp list` ile denetleyin. Google, 18 Haziran 2026’dan beri Gemini CLI’yi Gemini Code Assist Standard ve Enterprise lisanslarına ve ücretli API anahtarlarına sunuyor; Google AI Pro, Ultra ve ücretsiz bireysel hesaplar Antigravity CLI kullanıyor. Antigravity CLI için depoda kökte `plugin.json` ve `mcp_config.json` da var: `agy plugin install https://github.com/hangelapp/hangel-plugin`. Bu bir Google ürünü değildir; Gemini ve Antigravity Google’ın markalarıdır.

**Veri ve gizlilik.** Eklenti bilgisayarınızda hiçbir şey çalıştırmaz ve hiçbir şey saklamaz. Bir beceri bağlayıcıyı kullandığında Claude, `https://hangel.org/api/mcp` adresine yalnızca arama ifadesini ve süzgeçleri (sözcük, şehir, sonuç sayısı) gönderir; bağlayıcı hangel.org’da zaten herkese açık olan kayıtları döndürür. Hesap, ad ya da e-posta istenmez; sohbetiniz okunmaz. Gizli, yalnız davetlilere ya da çalışanlara özel, test ve gösterim kayıtları dışarıda tutulur. Gizlilik politikası: <https://hangel.org/policies/privacy>.

**Sınırlar.** Kayıtların çoğu Türkçedir. Bağlayıcı salt okurdur: başvuru yapmaz, kayıt oluşturmaz, etkinlik açmaz, satın alma yapmaz. Bu eklentiyi hangel geliştirir ve işletir; Anthropic ürünü değildir. Destek: info@hangel.org.
