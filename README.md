# Лаб 16 - B232270068 А.Баяржавхлан

Эцсийн нэгтгэсэн даалгавар. F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

Кино театрын тасалбарын үнийн логик (`TicketPricing`): спецификациас тест дизайн → JUnit тест → алдаа илрүүлж засах → mutation testing. Бүх өөрчлөлтийг хамгаалагдсан `main` руу PR-аар оруулсан.


## Туршилтын орчин

[results/versions.txt](results/versions.txt):

Java:
```
openjdk version "21.0.13.1" 2026-11-17
OpenJDK Runtime Environment (build 21.0.13.1+2-1-24.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 21.0.13.1+2-1-24.04.1-Ubuntu, mixed mode, sharing)
```

Maven:
```
Apache Maven 3.8.7
Maven home: /usr/share/maven
Java version: 21.0.13.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-21-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "6.8.0-155-generic", arch: "amd64", family: "unix"
```

OpenJDK 21 + Maven 3.8.7 орчинд ажиллуулахын тулд starter-ийн `pom.xml`-д `maven-compiler-plugin` 3.13.0-ийг нэмсэн. Maven 3.8.7-ийн анхдагч `maven-compiler-plugin` 3.1 нь `release`-ийг үл тоож `-source 5`-аар хөрвүүлдэг тул JDK 21 дээр "Source option 5 is no longer supported" гэж унадаг. `maven.compiler.release` 17 болон CI-ийн JDK 17 (Temurin)-г өөрчлөөгүй.

```bash
mvn -B clean verify                                                        # Checkstyle + тест + хамралт (>= 80%)
mvn -B clean test-compile org.pitest:pitest-maven:mutationCoverage         # тайлан: target/pit-reports/index.html
```

Эхлэлийн хэмжилт ([mvn-verify-start.txt](results/mvn-verify-start.txt), [jacoco-start.csv](results/jacoco-start.csv), [pit-start.txt](results/pit-start.txt)): 8 тест ногоон, мөрийн хамралт 18/18 (100%), mutation score 23/31 (74%).


## AI ашиглалт

Ашигласан AI: Claude Opus 5.5 (Claude Code).

| Ажил    | AI хийсэн                                                                                                                                     | Би хийсэн                                                          |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| Бэлтгэл | Ажлын төлөвлөгөө, `pom.xml`-ийн засварын санал                                                                                                | Засварыг оруулж, эхлэлийн хэмжилтүүдийг ажиллуулсан                |
| Хэсэг 1 | F хүснэгтийг бөглөх аргыг өөр жишээгээр тайлбарласан, дизайныг шалгасан (T10-ын буруу үр дүнг олсон, өөр насны ангитай мөр нэмэхийг зөвлөсөн) | EP, BVA хүснэгт, тестийн төлөвлөгөөг бичиж, зассан                 |
| Хэсэг 2 | Ruleset-ийн тохиргоог шалгасан                                                                                                                | Ruleset үүсгэж, шууд push-ийг туршсан                              |
| Хэсэг 3 | Parameterized тестийн жишээ (`shipping`), тест, алдааны хүснэгт, засварын commit-уудыг шалгасан                                               | 21 тест кейсийг бичсэн, 3 алдааг олж бүртгээд зассан, PR-ыг нээсэн |
| Review  | PR-ын мөрийн тоог гаргасан, сэтгэгдлийн хэллэгт санал өгсөн                                                                                   | Checklist-ээр шалгаж 2 олдвор гаргасан, сэтгэгдлүүдийг бичсэн      |
| Хэсэг 4 | PR #2-ын тайлбарын ноорог, мутаторын хүснэгт                                                                                                  | PIT-ийг ажиллуулсан, мутантуудын тайлбарыг бичсэн                  |
| README  | Орчин, ruleset, commit, review, PIT-ийн хүснэгтүүдийн ноорог                                                                                  | Алдааны хүснэгт, мутантуудын тайлбар, дүгнэлтийг бичсэн            |


## Хэсэг 1: Тест дизайн

[test-design.md](test-design.md): `basePrice`-ийн 6 анги (E1-E6), `finalPrice`-ийн 5 анги (F1-F5), 7 зааг, 21 тест кейс (T1-T21) бүхий тест дизайн бичсэн.

Дизайныг тестээс өмнө тусдаа commit хийсэн.


## Хэсэг 2: Хамгаалагдсан main

Ruleset `protect-main` (Settings → Rules → Rulesets):

- Enforcement: Active
- Bypass list: хоосон
- Target: default branch (`main`)
- Restrict deletions
- Block force pushes
- Require a pull request before merging: Required approvals = 0 (ганцаараа хийсэн)
- Require status checks to pass: `build` (GitHub Actions), Require branches to be up to date before merging

`main` руу шууд push хийж үзсэн ([results/direct-push-rejected.txt](results/direct-push-rejected.txt)):
```
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```


## Хэсэг 3: PR #1, тестүүд алдааг илчилнэ

PR: (https://github.com/BJAJ05/fcsa313_lab16/pull/1)

Starter-ийн 8 тестийг хэвээр үлдээж, дизайны 21 тест кейсийг 4 parameterized метод болгож нэмсэн. Засвараас өмнө 29 тестээс 7 нь унаж байсан ([results/mvn-test-red.txt](results/mvn-test-red.txt)).

### Олсон алдаанууд

*Мөрийн дугаар нь засвараас өмнөх кодын мөрийн дугаар*

| Алдаа № | Мөр/код                          | Спецификаци юу гэдэг                         | Тест яаж барив                                                                                                   | Төрөл   |
| ------- | -------------------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------- |
| 1       | 36 `if (age <= 6) {`             | 0 <= age <= 5 бол 0; 6 <= age <= 17 бол 5000 | `TicketPricingTest.basePriceValidAges:96 T4 ==> expected: <5000> but was: <0>`                                   | зааг    |
| 2       | 42 `if (age > 65) {`             | 65 <= age <= 120 бол 4000                    | `TicketPricingTest.basePriceValidAges:96 T8 ==> expected: <4000> but was: <10000>`                               | зааг    |
| 3       | 55 `price = price + price / 20;` | weekend үнэн бол суурь үнэ дээр 20% нэмэгдэл | `TicketPricingTest.finalPriceValidArguments:123 T16 ==> expected: <12000> but was: <10500>` + T17, T18, T20, T21 | тогтмол |

Унасан 7 тест 3 алдаанаас үүдэлтэй:
- T4 → №1
- T8 → №2
- T16, T17, T18, T20, T21 → №3.

### Алдаа засвар

Алдаа бүрийг тусдаа commit-оор зассан. CI `build`-ийн үр дүн:

| Commit                                                              | Өөрчлөлт                | Унасан тест | CI `build` |
| ------------------------------------------------------------------- | ----------------------- | ----------- | ---------- |
| [`455c311`](https://github.com/BJAJ05/fcsa313_lab16/commit/455c311) | Тестүүд                 | 7 / 29      | failure    |
| [`99a585a`](https://github.com/BJAJ05/fcsa313_lab16/commit/99a585a) | Алдааны хүснэгт         | 7 / 29      | failure    |
| [`4e6a00a`](https://github.com/BJAJ05/fcsa313_lab16/commit/4e6a00a) | Алдаа №1 зассан         | 6 / 29      | failure    |
| [`cdf673b`](https://github.com/BJAJ05/fcsa313_lab16/commit/cdf673b) | Алдаа №2 зассан         | 5 / 29      | failure    |
| [`d24222c`](https://github.com/BJAJ05/fcsa313_lab16/commit/d24222c) | Алдаа №3 зассан         | 0 / 29      | success    |
| [`ca0e729`](https://github.com/BJAJ05/fcsa313_lab16/commit/ca0e729) | `mvn verify`-ийн гаралт | 0 / 29      | success    |

Засварын дараа ([results/mvn-verify-fixed.txt](results/mvn-verify-fixed.txt)):
```
[INFO] You have 0 Checkstyle violations.
[INFO] Tests run: 29, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

### Self-review

PR #1-ийг [review-checklist.md](review-checklist.md)-ийн 6 чиглэлээр өөрөө шалгаж, 2 inline сэтгэгдэл бичсэн. Review хийх ёстойгоо хэсэг 4-ыг уншиж байхдаа санаж, merge хийснээс хойш хийсэн.

| Олдвор                                                                                        | Checklist-ийн чиглэл | Тайлбар                                                                                                                                                                       |
| --------------------------------------------------------------------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mvn-test-red.txt:1`: PR 200 мөрөөс том (+545)                                                | Процесс              | 428 мөр нь `results/`-ийн гаралт. Түүнийг хасвал 117 мөр нэмсэн тул PR-ыг хуваах шаардлагагүй гэж үзсэн.                                                                      |
| `TicketPricingTest.java:72`: PR-ын тайлбарт "яагаад", "хэрхэн тестэлсэн" тодорхой бичигдээгүй | Процесс              | Лабын удирдамжид "PR нээгээд тайлбартаа: юу нэмснээ + аль тестүүд унаж буйг бич" гэж бичсэн байсан. PR #2-ын тайлбарыг "юу, яагаад, хэрхэн тестэлсэн" гурван хэсэгтэй бичсэн. |


## Хэсэг 4: PR #2, mutation score

PR: (https://github.com/BJAJ05/fcsa313_lab16/pull/2)

| Хэмжилт                          | Файл                                     | Line Coverage | Killed / Generated | Mutation score |
| -------------------------------- | ---------------------------------------- | ------------- | ------------------ | -------------- |
| Starter (8 тест)                 | [pit-start.txt](results/pit-start.txt)   | 18/18 (100%)  | 23 / 31            | 74%            |
| Өмнөх: PR #1-ийн дараа (29 тест) | [pit-before.txt](results/pit-before.txt) | 18/18 (100%)  | 32 / 32            | 100%           |
| Дараах                           | [pit-after.txt](results/pit-after.txt)   | 18/18 (100%)  | 32 / 32            | 100%           |

Мутатор бүрээр (Killed / Generated):

| Мутатор (PIT)                         | Starter   | Өмнөх     | Дараах    |
| ------------------------------------- | --------- | --------- | --------- |
| `ConditionalsBoundaryMutator`         | 2/7       | 7/7       | 7/7       |
| `RemoveConditionalMutator_ORDER_IF`   | 6/7       | 7/7       | 7/7       |
| `RemoveConditionalMutator_ORDER_ELSE` | 6/7       | 7/7       | 7/7       |
| `RemoveConditionalMutator_EQUAL_IF`   | 1/1       | 1/1       | 1/1       |
| `RemoveConditionalMutator_EQUAL_ELSE` | 1/1       | 1/1       | 1/1       |
| `MathMutator`                         | 3/4       | 5/5       | 5/5       |
| `PrimitiveReturnsMutator`             | 4/4       | 4/4       | 4/4       |
| **Нийт**                              | **23/31** | **32/32** | **32/32** |

Мутантын тоо 31 → 32 болсон нь алдаа №3-ын засвар (`price * 20 / 100`) нэг арифметик үйлдлээр илүү тул `MathMutator` нэг мутант нэмж үүсгэснээс болсон. Амьд мутант үлдээгүй тул PR #2-т шинэ тест нэмээгүй, өмнөх ба дараах хэмжилт ижил.

### Бүх мутант яагаад үхсэн бэ

Өгөгдсөн тестүүд нь зааг утгуудыг шалгаагүй, тооцоололтой хэсгийг сул шалгасан учир мутантууд бүгд үхээгүй. Зааг утгыг сайтар шалгаагүйгээс 5 мутант, тооцоололыг яг утгаар биш энгийн харьцуулалтаар (тасалбарын үнэ амралтын өдөр илүү үнэтэй) шалгасан учир мөн нэг мутант үхээгүй үлдсэн.
Харин спецификациас бичсэн тест дизайн болон хэрэгжүүлэлт нь зөв байсан учир бүх мутант үхсэн.


## Дүгнэлт

Boundary value analysis болон equivalence partitioning аргаар тестийн төлөвлөгөө гаргаж, гурван алдаа олсон. BVA арга нь зааг утгыг буруу хэрэгжүүлсэн хоёр алдааг, EP арга нь амралтын өдрийн үнэ тооцоололтын алдааг олсон.

Starter-т өгөгдсөн тестүүд нь зааг утгуудыг шалгаагүй. Нэг тест нь тоон утгыг шалгах биш харьцуулалт хийж шалгасан нь сул тест болсон тул алдаа олоогүй.
Хэдий өгөгдсөн 8 тестийн хамралт 100% байсан ч mutation score нь 74% байсан нь тест үр дүнгүй байгааг харуулсан. Спецификациас гаргасан тестийн хамралт болон mutation score хоёул 100% байсан. Эндээс хамралтын үзүүлэлт нь тестийн үр дүнтэй байдлыг зөв хэмждэггүй нь харагдаж байна.

Бодит ажилд спецификаци байнга үнэн зөв, бүрэн өгөгддөггүй ч тестийн дизайн, түүнээс нэгжийн тест төлөвлөж бичих нь илүү үр дүнтэй, алдаа олдог тест бичихэд сайнаар нөлөөлж байна. Мөн CI даваагүй бол merge хийхгүй байх нь CI-тай бүх repository-д байх ёстой гэж бодож байна.
