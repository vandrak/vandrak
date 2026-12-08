# Merhaba, ben Tegretolia (`vandrak`)

Ölçülebilir yapay zekâ iş akışları, kural tabanlı metin denetim araçları ve az kaynakla çalışan yerel model kurulumları yapıyorum. Teknik SEO ve dijital sistemlerden geliyorum. Açık kaynak tarafında ilkem şu: araç dar kaynakta da güvenilir çalışsın, ne yaptığı ölçülebilsin, kara kutuya dayanmasın.

*Hi, I'm Tegretolia. I build measurable AI workflows, rule-based text auditing tools and low-footprint local LLM setups. Background: technical SEO and digital systems. [English below](#english).*

## Projeler

| Proje | Ne yapar | Dene |
|---|---|---|
| [**turkcelint**](https://github.com/vandrak/turkcelint) | Yapay zekâ Türkçe bir metni düzeltirken sayıyı, tarihi, olumsuzluğu, koşulu ya da "yapılabilir"i "yapmalısınız"a çevirdiyse yakalar. Agent Skill + bağımlılıksız Python CLI. | `python skills/turkcelint/scripts/turkcelint.py examples/kaynak.txt examples/cikti.txt` |
| [**turkce-tetik**](https://github.com/vandrak/turkce-tetik) | Türkçe yazdığınız isteği kurulu skill'lerle eşleştirip ajana doğru skill'i söyler. Eşleşme yoksa tek token eklemez. Bağımlılıksız Node kancası. | `node examples/dene.js "metni sadeleştir"` |
| [**2gb-vram-llm-orchestrator**](https://github.com/vandrak/2gb-vram-llm-orchestrator) | 2014 yapımı 2 GB'lık bir GPU'da 5 yerel model profili, boşta 0 MiB VRAM, ölçümlü KV önbelleği testleri. | `python3 src/draft_and_patch.py --self-test` |

turkcelint ile turkce-tetik birlikte çalışır: ikisi aynı ajana kurulunca "çeviri kokuyor, düzelt" gibi bir istek ek ayar gerekmeden turkcelint'e gider. Ayrı ayrı da kullanılabilirler.

**Ajanınla kur:** her deponun README'sinde, Claude Code, Codex, Gemini CLI ya da Cursor'a olduğu gibi yapıştırabileceğiniz bir kurulum istemi ve ajanlar için bir `llms.txt` var.

## Odak

- Türkçe doğal dil işleme için kural tabanlı korkuluklar ve değerlendirme setleri
- Agent Skill'ler ve az token harcayan yerel otomasyon
- Eski ve kısıtlı donanımda yerel model orkestrasyonu

## Siteler

- [akademikkariyer.com.tr](https://www.akademikkariyer.com.tr/)
- [sektorpostasi.com](https://www.sektorpostasi.com/)

Katkılar açık: bir ajanda denediyseniz, yanlış sonuç gördüyseniz ya da kendi GPU'nuzda ölçtüyseniz ilgili deponun issue formunu doldurun.

---

## English

I build measurable AI workflows, rule-based text auditing tools and low-footprint local LLM setups. I come from technical SEO and digital systems; my open-source rule is that a tool should run reliably under tight constraints, be measurable, and not depend on a black box.

| Project | What it does |
|---|---|
| [**turkcelint**](https://github.com/vandrak/turkcelint) | Catches an AI rewrite of Turkish text that changed a number, a date, a negation, a condition, or turned "may" into "must". Agent Skill + zero-dependency Python CLI. |
| [**turkce-tetik**](https://github.com/vandrak/turkce-tetik) | Matches a Turkish prompt to the installed skills and tells the agent which one fits. Adds nothing when there is no match. Zero-dependency Node hook. |
| [**2gb-vram-llm-orchestrator**](https://github.com/vandrak/2gb-vram-llm-orchestrator) | 5 local model profiles on a 2014 2 GB GPU, 0 MiB idle VRAM, measured KV cache tests. |

Each README has a copy-paste setup prompt for your AI agent and an `llms.txt`. Agent reports, wrong-result examples and hardware measurements are welcome through the issue forms.
