# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

Кино театрын тасалбарын үнийн логик (TicketPricing) — спецификацитай,
гэхдээ хэрэгжүүлэлтэд ХЭД ХЭДЭН алдаа нуугдсан.

## Урсгал

1. **Тест дизайн** — `test-design.md`-д EP/BVA хүснэгт бөглөх
2. **Репо + CI** — branch protection, гурван хаалгатай `mvn -B verify`
3. **PR #1** — спецификациас тестүүд бичих → улаан → алдаа баримтжуулж засах → ногоон
4. **PR #2** — PIT mutation score хэмжиж сайжруулах
5. **Review** — `review-checklist.md`-ээр

## Командууд

```bash
mvn verify                                     # 3 хаалга: checkstyle + тест + хамралт(80%)
mvn test-compile org.pitest:pitest-maven:mutationCoverage   # тайлан: target/pit-reports/index.html (test-compile-гүй бол «No mutations found»)
```

Дэлгэрэнгүйг лабораторийн удирдамжаас харна уу.



## Хэсэг 3

| Алдаа № | Мөр/код                          | Спецификаци юу гэдэг                         | Тест яаж барив                                                                                                   | Төрөл   |
| ------- | -------------------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------- |
| 1       | 36 `if (age <= 6) {`             | 0 <= age <= 5 бол 0; 6 <= age <= 17 бол 5000 | `TicketPricingTest.basePriceValidAges:96 T4 ==> expected: <5000> but was: <0>`                                   | зааг    |
| 2       | 42 `if (age > 65) {`             | 65 <= age <= 120 бол 4000                    | `TicketPricingTest.basePriceValidAges:96 T8 ==> expected: <4000> but was: <10000>`                               | зааг    |
| 3       | 55 `price = price + price / 20;` | weekend үнэн бол суурь үнэ дээр 20% нэмэгдэл | `TicketPricingTest.finalPriceValidArguments:123 T16 ==> expected: <12000> but was: <10500>` + T17, T18, T20, T21 | тогтмол |