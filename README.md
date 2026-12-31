# Turkish Writing

[Türkçe](README.tr.md)

An agent skill for writing, translating, and editing Turkish so that it reads as if it were originally written in Turkish. It works in Claude Code, Codex, Cursor, and other agents that support [Agent Skills](https://agentskills.io).

## Install

```sh
pnpm dlx skills add firatciftci/turkish-writing
```

Or as a Claude Code plugin:

```
/plugin marketplace add firatciftci/turkish-writing
/plugin install turkish-writing@turkish-writing
```

The agent uses the skill when a task involves Turkish text. You can also ask for it by name.

## What it does

- **Translates the meaning.** The agent notes the facts first, then writes Turkish sentences from the notes.
- **Uses tenses consistently.** In encyclopedic and academic prose, the agent uses _-mıştır_ for events and the aorist, _-maktadır_, or _-dır_ for what is true now. In news stories, interface text, and messages, it keeps _-yor_ and _-dı_ where they sound natural.
- **Handles suffixes.** It follows the rules of the Turkish Language Association (TDK) for apostrophes, abbreviations, and numbers. It doesn’t add suffixes to variables such as `{name}`.
- **Protects the facts.** Numbers, names, and degrees of certainty stay the same.
- **Leaves good Turkish alone.** When a text is already natural, the agent says so.

## Example

Before, from a manuscript catalog:

> Müstensih kopyayı 1266’da **tamamladı**. İlk yapraklardaki sözcükler kırmızı mürekkeple **yazılmıştır**. Yaprakların sırası bozulmuş **görünüyor**. Kitap büyük olasılıkla onar yapraklık formalardan **oluşuyordu**. Ben son satırdaki tarihi **okuyamıyorum**.

After:

> Müstensih kopyayı 1266’da **tamamlamıştır**. İlk yapraklardaki sözcükler kırmızı mürekkeple **yazılmıştır**. Yaprakların sırası bozulmuş **görünmektedir**. Kitap büyük olasılıkla onar yapraklık formalardan **oluşmaktaydı**. Son satırdaki tarih **okunamamaktadır**.

Claude Sonnet 5.6 wrote the second version with the skill. Without it, the same model found nothing to fix.

## Files

- [`SKILL.md`](skills/turkish-writing/SKILL.md): the instructions, in Turkish
- [`zaman-ve-kip.md`](skills/turkish-writing/references/zaman-ve-kip.md): tense and mood in academic prose
- [`ekler-ve-yazim.md`](skills/turkish-writing/references/ekler-ve-yazim.md): suffixes, numbers, variables, and Turkish letter case in code
- [`evals.json`](evals/evals.json): five test prompts and what a good answer does

To report a problem, open an issue with the original sentence, what the agent wrote, and what you would write.

## Sources

The spelling rules come from the [TDK spelling guide](https://tdk.gov.tr/kategori/icerik/yazim-kurallari/). The advice on tense draws on [Sonkaya’s 2020 study](https://dergipark.org.tr/tr/pub/tullis/article/832105) of academic articles and on the prose of the [TDV İslâm Ansiklopedisi](https://islamansiklopedisi.org.tr/). [Ümit Özaydın’s translation examples](https://www.dragoman.ist/tr/sevgili-turkcemiz/) and [Microsoft’s Turkish style guide](https://download.microsoft.com/download/c/7/e/c7e1f405-1a5a-418d-a56d-3a8c183cabd9/tur-tur-StyleGuide.pdf) informed the rest.

## License

[MIT](LICENSE)
