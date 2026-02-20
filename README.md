# cacheclaw — OpenClaw Skill

## Kurulum

1. Skill dizinini kopyala:
```bash
cp -r cacheclaw-voice ~/.openclaw/workspace/skills/cacheclaw
```

2. OpenClaw config'ine always-on olarak ekle:
```yaml
# ~/.openclaw/config.yaml
skills:
  load:
    - cacheclaw
```

3. OpenClaw'u yeniden başlat veya "refresh skills" de.

## Ne Yapar?
- Her mesajı ses + yazı olarak gönderir (TTS cache proxy üzerinden)
- Karmaşık sorularda önce hızlı tepki verir, sonra düşünür
- Ara mesajları cache-friendly tutar (kısa, jenerik)
- TTS proxy erişilemezse normal text'e fallback yapar
