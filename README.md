# Süleyman Arif Gürü (`vandrak`)

İstanbul'da dijital pazarlama ve SEO uzmanı olarak çalışıyorum. Başlıca işlerim teknik ve e-ticaret SEO'su, üretken yapay zekâ aramalarında görünürlük (GEO/AEO) ve ölçümleme (GA4, Tag Manager, Search Console). İletişim kökenliyim: halkla ilişkiler okudum, SEO'ya oradan geçtim.

Burada bu işler için kendi yazdığım araçları paylaşıyorum: yapay zekânın Türkçe metinde anlamı bozup bozmadığını denetleyen kural tabanlı araçlar; Claude Code, Codex, Gemini CLI, OpenCode ve Cursor gibi kodlama ajanları için hafıza, devir, orkestrasyon ve skill araçları; eski donanımda çalışan yerel model kurulumları. İlkem şu: araç dar kaynakta da güvenilir çalışsın, ne yaptığı ölçülebilsin.

[Sektör Postası yazar sayfası](https://www.sektorpostasi.com/yazarlar/suleyman-arif-guru/) · [LinkedIn](https://www.linkedin.com/in/arifguru/) · [English below](#english)

## Projeler

### Türkçe metin, SEO ve yerel model

| Proje | Ne yapar | Dene |
|---|---|---|
| [**turkcelint**](https://github.com/vandrak/turkcelint) | Yapay zekâ Türkçe bir metni düzeltirken sayıyı, tarihi, olumsuzluğu, koşulu ya da "yapılabilir"i "yapmalısınız"a çevirdiyse yakalar. Agent Skill + bağımlılıksız Python CLI. | `python skills/turkcelint/scripts/turkcelint.py examples/kaynak.txt examples/cikti.txt` |
| [**turkce-tetik**](https://github.com/vandrak/turkce-tetik) | Türkçe yazdığınız isteği kurulu skill'lerle eşleştirip ajana doğru skill'i söyler. Eşleşme yoksa tek token eklemez. Bağımlılıksız Node kancası. | `node examples/dene.js "metni sadeleştir"` |
| [**2gb-vram-llm-orchestrator**](https://github.com/vandrak/2gb-vram-llm-orchestrator) | 2014 yapımı 2 GB'lık bir GPU'da 5 yerel model profili, boşta 0 MiB VRAM, ölçümlü KV önbelleği testleri. | `python3 src/draft_and_patch.py --self-test` |
| [**Mercek SEO**](https://chromewebstore.google.com/detail/mercek-seo-%E2%80%93-seo-checker/iklpmejdedoblcdhgddgdpghledlkeag) | Açık olan sayfanın SEO durumunu tek tıkla çıkaran ücretsiz Chrome eklentisi: meta, başlıklar, yapılandırılmış veri, ham HTML ile render farkı, hreflang, yapay zekâ botları ve llms.txt. | [Chrome Web Mağazası](https://chromewebstore.google.com/detail/mercek-seo-%E2%80%93-seo-checker/iklpmejdedoblcdhgddgdpghledlkeag) · [4.2 yazısı](https://www.sektorpostasi.com/mercek-seo-4-2-yayinda/) |

### Yapay zekâ kodlama ajanları için araçlar

Hepsi SKILL.md biçiminde, yalnız Python standart kütüphanesiyle çalışır; tek kurulum betiğiyle Claude Code, Codex CLI, Gemini CLI, OpenCode, Cursor ve Copilot CLI'ye kurulur (skill-evrim dışındakiler Antigravity'ye de).

| Proje | Ne yapar |
|---|---|
| [**hata-hafizasi-agent-memory**](https://github.com/vandrak/hata-hafizasi-agent-memory) | Yerel, çevrimdışı hata hafızası: hata, kök neden ve çözümü kaydeder; aynı hata dönünce ajana gösterir. |
| [**oturum-devir-agent-handoff**](https://github.com/vandrak/oturum-devir-agent-handoff) | Bir ajan oturumunun bıraktığı yerden başka oturumun ya da aracın HANDOFF.md ile devam etmesi; git geçmişinden not taslağı, sır ve boyut denetimi. |
| [**t3-orkestra-multi-agent**](https://github.com/vandrak/t3-orkestra-multi-agent) | Maliyet bilinçli çok ajanlı orkestrasyon: devir kuralları, yedek zincirleri, plan ve bütçe denetimi, git worktree şeritleri. |
| [**skill-evrim-agent-skills**](https://github.com/vandrak/skill-evrim-agent-skills) | Oturum ve notlardan kanıta dayalı SKILL.md taslağı; belirtim, sır ve bağlantı denetimi, tetik puanı, sürümlü paket. |
| [**bayt-kanitli-re-reverse-engineering**](https://github.com/vandrak/bayt-kanitli-re-reverse-engineering) | Ajanın tersine mühendislik iddialarını (offset, struct, sağlama toplamı) dosya baytlarıyla doğrular; yetkili analiz için. |
| [**kisa-video-kurgu-ffmpeg-shorts**](https://github.com/vandrak/kisa-video-kurgu-ffmpeg-shorts) | ffmpeg ile GPU gerektirmeden dikey kısa video: altyazı ve kelime vurgusu, kadraj, kapak karesi, toplu işleme. |

turkcelint ile turkce-tetik birlikte çalışır: ikisi aynı ajana kurulunca "çeviri kokuyor, düzelt" gibi bir istek ek ayar gerekmeden turkcelint'e gider. Ayrı ayrı da kullanılabilirler.

**Ajanınla kur:** her deponun README'sinde, Claude Code, Codex, Gemini CLI ya da Cursor'a olduğu gibi yapıştırabileceğiniz bir kurulum istemi ve ajanlar için bir `llms.txt` var.

## Odak

- Teknik SEO, içerik SEO'su ve e-ticaret SEO'su (Shopify, WordPress)
- Üretken yapay zekâ aramalarında görünürlük (GEO/AEO)
- Türkçe metin için kural tabanlı denetim araçları
- Kodlama ajanları için çok-araç uyumlu Agent Skill'ler (hafıza, devir, orkestrasyon)
- Eski ve kısıtlı donanımda yerel model orkestrasyonu

## Siteler

- [akademikkariyer.com.tr](https://www.akademikkariyer.com.tr/): akademik iş ilanları; doçentlik, akademik maaş ve teşvik hesaplama araçları
- [sektorpostasi.com](https://www.sektorpostasi.com/): dijital pazarlama, SEO, AEO ve basın bülteni rehberlerini yazıyorum

Katkılar açık: bir ajanda denediyseniz, yanlış sonuç gördüyseniz ya da kendi GPU'nuzda ölçtüyseniz ilgili deponun issue formunu doldurun.

---

## English

I'm Süleyman Arif Gürü, a digital marketing and SEO specialist based in Istanbul. I work on technical and e-commerce SEO, visibility in generative AI search (GEO/AEO), and measurement with GA4, Tag Manager and Search Console. My background is in communications: I studied public relations and moved into SEO from there.

This account holds the tools I built for that work: rule-based checks that catch an AI rewrite changing the meaning of Turkish text; memory, handoff, orchestration and skill tools for coding agents such as Claude Code, Codex, Gemini CLI, OpenCode and Cursor; and local LLM setups on old hardware. My rule: a tool should run reliably under tight constraints and be measurable.

[Author page on Sektör Postası](https://www.sektorpostasi.com/yazarlar/suleyman-arif-guru/) · [LinkedIn](https://www.linkedin.com/in/arifguru/)

| Project | What it does |
|---|---|
| [**turkcelint**](https://github.com/vandrak/turkcelint) | Catches an AI rewrite of Turkish text that changed a number, a date, a negation, a condition, or turned "may" into "must". Agent Skill + zero-dependency Python CLI. |
| [**turkce-tetik**](https://github.com/vandrak/turkce-tetik) | Matches a Turkish prompt to the installed skills and tells the agent which one fits. Adds nothing when there is no match. Zero-dependency Node hook. |
| [**2gb-vram-llm-orchestrator**](https://github.com/vandrak/2gb-vram-llm-orchestrator) | 5 local model profiles on a 2014 2 GB GPU, 0 MiB idle VRAM, measured KV cache tests. |
| [**Mercek SEO**](https://chromewebstore.google.com/detail/mercek-seo-%E2%80%93-seo-checker/iklpmejdedoblcdhgddgdpghledlkeag) | Free Chrome extension that audits the open page in one click: meta tags, headings, structured data, raw vs rendered HTML, hreflang, AI crawlers and llms.txt. [Chrome Web Store](https://chromewebstore.google.com/detail/mercek-seo-%E2%80%93-seo-checker/iklpmejdedoblcdhgddgdpghledlkeag) |

**Tools for AI coding agents.** All are SKILL.md skills on the Python standard library, installed by one script into Claude Code, Codex CLI, Gemini CLI, OpenCode, Cursor and Copilot CLI (all but skill-evrim also into Antigravity).

| Project | What it does |
|---|---|
| [**hata-hafizasi-agent-memory**](https://github.com/vandrak/hata-hafizasi-agent-memory) | Local, offline error memory: records error, root cause and fix, and shows them to the agent when the error returns. |
| [**oturum-devir-agent-handoff**](https://github.com/vandrak/oturum-devir-agent-handoff) | Lets another session or agent tool continue from HANDOFF.md; drafts the note from git history, checks secrets and size. |
| [**t3-orkestra-multi-agent**](https://github.com/vandrak/t3-orkestra-multi-agent) | Cost-aware multi-agent orchestration: delegation rules, fallback chains, plan and budget checks, git worktree lanes. |
| [**skill-evrim-agent-skills**](https://github.com/vandrak/skill-evrim-agent-skills) | Evidence-based SKILL.md drafts from sessions and notes; spec, secret and link lint, trigger score, versioned packs. |
| [**bayt-kanitli-re-reverse-engineering**](https://github.com/vandrak/bayt-kanitli-re-reverse-engineering) | Verifies an agent's reverse-engineering claims (offsets, structs, checksums) against the file's bytes; for authorized analysis. |
| [**kisa-video-kurgu-ffmpeg-shorts**](https://github.com/vandrak/kisa-video-kurgu-ffmpeg-shorts) | Vertical shorts with ffmpeg and no GPU: captions with word highlight, framing, cover frame, batch jobs. |

Sites I run: [sektorpostasi.com](https://www.sektorpostasi.com/) (Turkish digital marketing, SEO and AEO guides) and [akademikkariyer.com.tr](https://www.akademikkariyer.com.tr/) (Turkish academic job listings and career calculators).

Each README has a copy-paste setup prompt for your AI agent and an `llms.txt`. Agent reports, wrong-result examples and hardware measurements are welcome through the issue forms.
