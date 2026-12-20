# Лаб 16 — Эцсийн нэгтгэсэн даалгавар (F.CSA313)

- Нэр: Ц.Төгөлдөр
- Оюутны код: B232270050
- GitHub: Tuguldur99-bot

## Орчин

Дараах нь results/versions.txt файлын агуулга:

```
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment (build 17.0.21.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 17.0.21.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
Apache Maven 3.9.11 (3e54c93a704957b63ee3494413a2b544fd3d825b)
Maven home: /mnt/d/Program Files/Apache/Maven/apache-maven-3.9.11
Java version: 17.0.21.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-17-openjdk-amd64
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.18.58.1-microsoft-standard-wsl2", arch: "amd64", family: "unix"
```


## Тест дизайн

Equivalence partitioning ба boundary value analysis-ийн хүснэгт: test-design.md.
Хүснэгтийг тестээс өмнө commit хийсэн (PR 1-ийн эхний commit).

## Git workflow

- main салбар ruleset-ээр хамгаалагдсан: PR шаардлагатай, build шалгалт ногоон байх ёстой, force push хориотой.
- main руу шууд push хийж үзэхэд татгалзсан: results/direct-push-rejected.txt (GH013 алдаа).
- PR 1: Spec-based tests: EP + BVA. CI эхлээд улаан, засварын дараа ногоон. Merge commit-оор нэгтгэсэн (commit-ын дараалал хадгалагдсан).
- PR 2: Mutation шалгалт ба README.

## Олдсон алдаанууд

Эхлэлийн 8 тест ногоон байсан (results/mvn-verify-start.txt). Спецификацаас бичсэн тестүүд нэмэхэд
26 тестийн 7 нь улаан болсон (results/mvn-test-red.txt). Засварын дараа 26 тест бүгд ногоон
(results/mvn-verify-fixed.txt).

| Алдаа № | Мөр/код | Спецификаци юу гэдэг | Тест яаж барив | Төрөл |
|---------|---------|----------------------|----------------|-------|
| 1 | TicketPricing.java мөр 36: if (age at most 6) return 0 | 0-5 нас үнэгүй, 6 нас 5000 төгрөг | basePriceAtBoundaries (нас 6): expected 5000, but was 0 | Зааг (off-by-one) |
| 2 | TicketPricing.java мөр 42: if (age greater than 65) return 4000 | 65-120 нас ахмад, 4000 төгрөг | basePriceAtBoundaries (нас 65): expected 4000, but was 10000 | Зааг (strict ба non-strict андуурсан) |
| 3 | TicketPricing.java мөр 55: price + price / 20 | амралтын өдөр 20% нэмэгдэл (5% биш) | finalPriceWeekendSurcharge: expected 12000, but was 10500; finalPriceSurchargeThenDiscount: expected 10200, but was 8925 | Буруу тогтмол |

Засвар бүр тусдаа commit (fix: bug 1, bug 2, bug 3), зөвхөн src/main-д хүрсэн.

## Хамралт ба мутацийн оноо

| Үе шат | Тест | Мөрийн хамралт | PIT мутант | PIT оноо |
|--------|------|----------------|------------|----------|
| Эхлэл (results/pit-start.txt) | 8 | 100% | 23 / 31 устсан | 74% |
| PR 2-ийн өмнө (results/pit-before.txt) | 26 | coverage gate ногоон | 31 / 31 устсан | 100% |
| PR 2-ийн дараа (results/pit-after.txt) | 26 | coverage gate ногоон | 31 / 31 устсан | 100% |

PR 2-д шинэ тест нэмэх шаардлагагүй болсон: эхлэлд амьд үлдсэн 8 мутантыг PR 1-ийн зааг утгын тестүүд
аль хэдийн устгасан тул pit-before дээр бүх 31 мутант устсан байсан. Тиймээс pit-after нь ижил кодын давтан ажиллуулалт.

## Дүгнэлт

Энэ лабт спецификацаас EP ба BVA аргаар тест зохиож, эхний кодод далд байсан 3 алдааг олсон.
Зааг утгын тестүүд (нас 6, нас 65) насны хоёр алдааг барьсан бол яг утга шалгасан тест (амралтын өдөр 12000) 5%-ийн нэмэгдлийн алдааг барьсан.
Эхний 8 тест ногоон байсан, учир нь тэд зөвхөн ангиудын дундаас (3, 12, 30, 70 нас) утга авсан бөгөөд weekendCostsMore тест зөвхөн илүү гэж шалгадаг сул assert байсан.
Тиймээс мөрийн хамралт 100% байсан ч алдаа олдоогүй: хамралт нь мөр ажилласныг л хэлдэг, үр дүн зөв эсэхийг хэлдэггүй.
Мутацийн оноо эхэндээ 31-ээс 23 буюу 74% байсан нь тестүүд кодын өөрчлөлтийг бүрэн мэдэрдэггүйг харуулсан.
Зааг утгын тестүүд нэмсний дараа 31 мутант бүгд устаж 100% болсон тул PR 2-д нэмэлт тест хэрэггүй болсон.
Мутацийн 100% нь кодод алдаа байхгүй гэсэн баталгаа биш, зөвхөн тестүүд PIT-ийн үүсгэсэн өөрчлөлтүүдийг барьж байна гэсэн үг.
Бодит ажил дээр би эхлээд спецификацаас тест дизайн хийж, тестийг commit хийгээд CI улаан болохыг харж, дараа нь засвар хийж ногоон болгоно.
Branch protection ба PR review нь энэ дарааллыг нотлох түүхийг үлдээж, шалгагдаагүй код main руу орохоос сэргийлнэ.
