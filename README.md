# Дархай Hub — Дархай аппын өргөтгөлийн сан

Энэ репо нь **Дархай** (Darhai) десктоп аппын өргөтгөлийн (extension) түгээлтийн сан юм.
Дархай апп нь энэ репогийн `dist-latest` салбараас өргөтгөлийн индекс болон багцуудыг
шууд татаж, «Agent Hub» цонхонд харуулж суулгадаг.

## Бүтэц

```
index.json            # Өргөтгөлийн индекс (schemaVersion 1)
manifest.json         # Багцлалтын гарал үүслийн мэдээлэл (дебаг зориулалттай)
aionext-auggie.zip    # Augment Code — ACP adapter өргөтгөл
aionext-codebuddy.zip # CodeBuddy — ACP adapter өргөтгөл
aionext-opencode.zip  # OpenCode — ACP adapter өргөтгөл
aionext-qwen.zip      # Qwen Code — ACP adapter өргөтгөл
```

- **index.json** — өргөтгөл бүрийн нэр, хувилбар, тайлбар, `dist.tarball` (zip файлын
  харьцангуй зам) болон `dist.integrity` (SHA-512 SRI хэш) агуулна. Апп татсан архив
  бүрийг энэ хэшээр баталгаажуулдаг.
- **zip багц бүр** — дотроо `aion-extension.json` манифесттэй бөгөөд ACP adapter-ийн
  тодорхойлолт, суулгах lifecycle hook-уудыг агуулна.

## Хэрэглээ

Дархай апп дараах толиудаас дарааллаар нь татахыг оролддог:

1. `https://raw.githubusercontent.com/sergei10a-rgb/darhaiHub/dist-latest/`
2. `https://cdn.jsdelivr.net/gh/sergei10a-rgb/darhaiHub@dist-latest/`

Хөгжүүлэлтийн үед `DARHAI_HUB_URL` орчны хувьсагчаар өөр URL-ууд (таслалаар тусгаарлан)
урдуур нь нэмж болно.

## Гарал үүсэл

Агуулга нь [AionUi](https://github.com/iOfficeAI/AionUi) (Apache-2.0) төслийн hub
түгээлтээс гаралтай — дэлгэрэнгүйг [NOTICE](NOTICE) файлаас үзнэ үү.
