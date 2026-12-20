# Лаб 16 — Тест дизайны хүснэгт (Хэсэг 1)

## 1. Equivalence partitioning — ангиуд

basePrice(age)-ийн оролтын огторгуйг ангиудад хуваасан нь:

| №   | Анги          | Муж              | Хүлээгдэх үр дүн         |
| --- | ------------- | ---------------- | ------------------------ |
| E1  | Хүчингүй доод | age < 0          | IllegalArgumentException |
| E2  | Багачууд      | 0 <= age <= 5    | 0                        |
| E3  | Хүүхэд        | 6 <= age <= 17   | 5000                     |
| E4  | Том хүн       | 18 <= age <= 64  | 10000                    |
| E5  | Ахмад         | 65 <= age <= 120 | 4000                     |
| E6  | Хүчингүй дээд | age > 120        | IllegalArgumentException |

finalPrice-ийн нэмэлт хэмжигдэхүүнүүд (weekend, groupSize):

| №   | Анги                     | Муж/утга            | Хүлээгдэх нөлөө                |
| --- | ------------------------ | ------------------- | ------------------------------ |
| F1  | Хүчингүй бүлгийн хэмжээ  | groupSize < 1       | IllegalArgumentException       |
| F2  | Энгийн бүлэг             | 1 <= groupSize < 10 | Нөлөөгүй                       |
| F3  | Амралтын өдрийн нэмэгдэл | weekend == true     | 20% нэмэгдэл                   |
| F4  | Ажлын өдөр               | weekend == false    | Нөлөөгүй                       |
| F5  | Бүлгийн хөнгөлөлт        | groupSize >= 10     | Нэмэгдлийн дараа 15% хөнгөлөлт |

## 2. Boundary value analysis — зааг утгууд

| Зааг             | Тестлэх утгууд | Яагаад                   |
| ---------------- | -------------- | ------------------------ |
| age -1 / 0       | -1, 0          | Хүчингүй/багачуудын зааг |
| age 5 / 6        | 5, 6           | Багачууд/хүүхдийн зааг   |
| age 17 / 18      | 17, 18         | Хүүхэд/том хүний зааг    |
| age 64 / 65      | 64, 65         | Том хүн/ахмадын зааг     |
| age 120 / 121    | 120, 121       | Ахмад/хүчингүйн зааг     |
| groupSize 0 / 1  | 0, 1           | Хүчингүй/энгийн зааг     |
| groupSize 9 / 10 | 9, 10          | Энгийн/хөнгөлөлт зааг    |

## 3. Тестийн төлөвлөгөө

| ID  | Дуудлага                  | Хүлээгдэх үр дүн         | EP/BVA эх        |
| --- | ------------------------- | ------------------------ | ---------------- |
| T1  | basePrice(-1)             | IllegalArgumentException | E1 зааг          |
| T2  | basePrice(0)              | 0                        | E2 зааг          |
| T3  | basePrice(5)              | 0                        | E2 зааг          |
| T4  | basePrice(6)              | 5000                     | E3 зааг          |
| T5  | basePrice(17)             | 5000                     | E3 зааг          |
| T6  | basePrice(18)             | 10000                    | E4 зааг          |
| T7  | basePrice(64)             | 10000                    | E4 зааг          |
| T8  | basePrice(65)             | 4000                     | E5 зааг          |
| T9  | basePrice(120)            | 4000                     | E5 зааг          |
| T10 | basePrice(121)            | IllegalArgumentException | E6 зааг          |
| T11 | finalPrice(20, false, 0)  | IllegalArgumentException | F1 зааг (E4, F4) |
| T12 | finalPrice(20, false, 1)  | 10000                    | F2 зааг (E4, F4) |
| T13 | finalPrice(20, false, 9)  | 10000                    | F2 зааг (E4, F4) |
| T14 | finalPrice(20, false, 10) | 8500                     | F5 зааг (E4, F4) |
| T15 | finalPrice(20, true, 0)   | IllegalArgumentException | F1 зааг (E4, F3) |
| T16 | finalPrice(20, true, 1)   | 12000                    | F2 зааг (E4, F3) |
| T17 | finalPrice(20, true, 9)   | 12000                    | F2 зааг (E4, F3) |
| T18 | finalPrice(20, true, 10)  | 10200                    | F5 зааг (E4, F3) |
| T19 | finalPrice(3, true, 12)   | 0                        | E2, F3, F5       |
| T20 | finalPrice(10, true, 12)  | 5100                     | E3, F3, F5       |
| T21 | finalPrice(70, true, 12)  | 4080                     | E5, F3, F5       |
