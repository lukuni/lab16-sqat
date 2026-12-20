# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

- **Овог нэр:** Ч.Оюумаа
- **Оюутны код:** B232270133

```
$ java -version && mvn -version   (results/versions.txt)
openjdk version "17.0.21.1" 2026-11-17
OpenJDK Runtime Environment Homebrew (build 17.0.21.1+0)
OpenJDK 64-Bit Server VM Homebrew (build 17.0.21.1+0, mixed mode, sharing)
Apache Maven 3.10.2 (61b8bc355f4c4325463c22aa9afe4e7811a290f8)
Maven home: /opt/homebrew/Cellar/maven/3.10.2/libexec
Java version: 17.0.21.1, vendor: Homebrew, runtime: /opt/homebrew/Cellar/openjdk@17/17.0.21.1/libexec/openjdk.jdk/Contents/Home
Default locale: en_MN, platform encoding: UTF-8, time zone: Asia/Ulaanbaatar
OS name: "mac os x", version: "26.1", arch: "aarch64", family: "mac"
```

Кино театрын тасалбарын үнийн логик (TicketPricing) — спецификацитай,
гэхдээ хэрэгжүүлэлтэд ХЭД ХЭДЭН алдаа нуугдсан.

## Тест дизайн

[test-design.md](test-design.md) — EP ангиуд (E1–E6, F1–F5), BVA зааг утгууд, 23 мөр тестийн төлөвлөгөө.
Тестүүдээс ӨМНӨ тусдаа commit-оор (`d542acf`) оруулсан.

## Олдсон алдаанууд (PR #1)

| Алдаа № | Мөр/код | Спецификаци юу гэдэг | Тест яаж барив | Төрөл |
|---|---|---|---|---|
| 1 | 36-р мөр: `if (age <= 6)` | 0–5 нас үнэгүй, 6–17 нас 5000 | `basePriceAtBoundaries[3]`: `basePrice(6)` → `expected: <5000> but was: <0>` | Зааг (off-by-one) |
| 2 | 42-р мөр: `if (age > 65)` | 65–120 нас ахмад 4000 | `basePriceAtBoundaries[7]`: `basePrice(65)` → `expected: <4000> but was: <10000>` | Зааг (off-by-one) |
| 3 | 55-р мөр: `price = price + price / 20;` | `weekend` үнэн бол суурь үнэ дээр 20% нэмэгдэл | `finalPriceCombinations[2]`: `finalPrice(30, true, 1)` → `expected: <12000> but was: <10500>` (`weekend = true` бүхий `[2], [4], [6], [7], [8]` 5 тест бүгд унасан: `/ 20` нь 5%) | Буруу томьёо / хувь |

Нотолгоо: `results/mvn-test-red.txt` (31 тест, 7 улаан) → засвар бүр тусдаа commit (`d606d72`, `25db970`, `525932d`) → `results/mvn-verify-fixed.txt` (31 тест, 0 улаан, BUILD SUCCESS).

## Mutation testing (PIT, PR #2)

| Үе | Файл | Үр дүн |
|---|---|---|
| Эхлэл (starter-ын 8 тест, алдаатай код) | `results/pit-start.txt` | Generated 31 mutations Killed 23 (74%) |
| Өмнө (PR #1-ийн дараа) | `results/pit-before.txt` | Generated 32 mutations Killed 32 (100%) |
| Дараа | `results/pit-after.txt` | Generated 32 mutations Killed 32 (100%) |

### Яагаад амьд мутант үлдсэнгүй

Starter-ын 8 тест ангиудын дундаас авсан утгуудыг ашиглаж, `assertTrue(... > ...)` гэсэн сул assert-аар зөвхөн өөрчлөлтийн чиглэлийг л шалгасан тул 31 мутантаас 8-ыг алж чадаагүй (74%). Харин PR #1-ээр нэмсэн 5/6, 17/18, 64/65 зааг утгын тестүүд `ConditionalsBoundary`-ийн 7/7 мутантыг, яг утгыг шалгасан `assertEquals` тестүүд `MathMutator`-ийн 5/5 мутантыг бүрэн устгасан. `price = price + price / 20;` томьёог `price = price + price * 20 / 100;` болгон засахад нэг арифметик үйлдэл нэмэгдсэнээр нийт мутантын тоо 31-ээс 32 болж өссөн. Бүх 32 мутант 100% устсан тул `pit-before` ба `pit-after` үр дүн ижил гарч, нэмэлт тест бичих шаардлага гараагүй.

## Командууд

```bash
mvn -B verify                                                   # 3 хаалга: checkstyle + тест + хамралт(80%)
mvn -B test-compile org.pitest:pitest-maven:mutationCoverage    # тайлан: target/pit-reports/index.html
```


## Дүгнэлт

Энэ лабын ажилд Equivalence Partitioning (EP), Boundary Value Analysis (BVA) болон хосолсон утгын `assertEquals` тестүүд тус тусын алдааг амжилттай барьсан. Тодруулбал, `basePrice`-ийн `age <= 6` болон `age > 65` гэсэн off-by-one заагийн алдааг BVA тестүүд (`basePrice(6)`, `basePrice(65)`), харин `weekend` нэмэгдлийг 20%-ийн оронд 5% (`/ 20`) гэж буруу бодсон томьёоны алдааг яг утгыг спецификациас тооцож шалгасан `finalPriceCombinations` тестүүд илрүүлсэн. Унасан тестийн тоо нь заавал алдааны тоотой тэнцдэггүйг эндээс харж болно: нийт 7 тест унасан ч бодит алдаа 3 байсан бөгөөд `/ 20`-ийн ганц алдаа 5 тестийг зэрэг унагаасан. Starter-ын 8 «ногоон» тест нь ангиудын дундах «аюулгүй» утгуудыг (`3, 12, 30, 70`) шалгаад зааг дээрх зөрүүг алгассан, мөн `weekendCostsMore` дээрх `assertTrue(... > ...)` сул assert-аар чиглэлийг л шалгаснаас болж ямар ч алдаа бариагүй. Кодын хамралт 100% байлаа ч мөр бүр ажилласныг л харуулдаг тул mutation score 74% гарсан нь тестүүд алдаа илрүүлэх чадвараар сул байсныг баталж өгсөн. Үүнээс гадна JaCoCo-ийн 80% хамралтын хаалга алдаатай кодыг ч давж гарсан нь хамралтын шалгуур дангаараа чанарын баталгаа болж чадахгүйг харуулсан. Улаанаас ногоон руу шилжих CI урсгал нь алдааг PR дээр нотолгоо болгон үлдээж, branch protection нь алдаатай кодыг `main` салбар руу шууд оруулахгүй хамгаалах чухал үүрэг гүйцэтгэсэн. Бодит ажилд эхлээд спецификациас тест дизайн гаргаж зааг, сөрөг, хосолсон тестүүдийг бичээд дараа нь кодоо засах (branch protection + PR review-тай хамт) нь алдааг эрт барьж, өөрчлөлтийн чанарыг баталгаажуулахад маш үр дүнтэй урсгал юм. Мөн PIT mutation testing-ийг тогтмол ажиллуулснаар «ногоон» боловч сул тестүүдийг илрүүлж, тестийн багцаа бодитоор сайжруулах боломжтой гэдгийг энэ лабаас хамгийн сайн сурлаа.