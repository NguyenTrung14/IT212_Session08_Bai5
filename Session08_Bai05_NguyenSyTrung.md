# BAI 5: Thuc hanh Thiet ke Cong Kiem toan doi soat giao dich

## 1. Y do thiet ke quy trinh doi soat

He thong doi soat giao dich cua SecureBank can xu ly du lieu tu hai nguon: Core Banking va doi tac Visa/Mastercard. Muc tieu khong chi la tim giao dich lech so tien, lech trang thai, ma con phai tranh sai lech khi hai he thong ghi nhan thoi gian o hai mui gio khac nhau.

Quy trinh 3 buoc duoc thiet ke nhu sau:

- **Buoc 1:** Dung AI nhu kien truc su he thong de so sanh cac cach doi soat o quy mo lon, dac biet khi du lieu len toi 5 trieu giao dich/ngay.
- **Buoc 2:** Dua kich ban What-if ve lech mui gio GMT+7 va GMT+0 de buoc AI xu ly chuan hoa thoi gian bang `ZonedDateTime`.
- **Buoc 3:** Sinh code Java Spring Boot cho `ReconciliationService`, co chuan hoa UTC, so khop theo ID, tao ban ghi discrepancy va logging bang `@Slf4j`.

## 2. Noi dung 3 Prompt tuong ung

### 2.1. Prompt Buoc 1 - Options & Trade-offs

```text
[Vai tro]
Hay dong vai tro la System Designer/Solution Architect cho he thong ngan hang.

[Muc tieu]
Tu van giai phap doi soat giao dich hang ngay giua du lieu Core Banking va file doi soat tu Visa/Mastercard.

[Ngu canh]
Moi ngay SecureBank co the nhan toi 5 trieu giao dich tu Core Banking va 5 trieu giao dich tu doi tac thanh toan quoc te. Can tim ra giao dich bi lech so tien, lech trang thai hoac thieu o mot trong hai he thong.

[Yeu cau]
Hay de xuat va so sanh 2 phuong an:
1. Doi soat truc tiep trong bo nho bang Java Collection: nap toan bo 2 danh sach vao RAM, tao Map theo transactionId va so sanh.
2. Doi soat o tang database bang SQL Join: import du lieu vao bang staging va dung JOIN/LEFT JOIN/FULL OUTER JOIN de doi soat.

[Tieu chi so sanh]
Lap bang so sanh theo cac tieu chi:
- Hieu nang.
- Muc tieu thu RAM.
- Kha nang mo rong khi co 5 trieu giao dich/ngay.
- Do phuc tap trien khai.
- Kha nang audit va truy vet.
- Rui ro loi khi he thong bi restart giua chung.

[Dinh dang dau ra]
Tra loi bang tieng Viet, co bang so sanh va khuyen nghi phuong an phu hop cho SecureBank.
```

### 2.2. Prompt Buoc 2 - What-if Time Zone

```text
[Vai tro]
Hay dong vai tro la Senior Java Backend Engineer co kinh nghiem xu ly Date Time trong he thong tai chinh quoc te.

[Muc tieu]
Phan tich kich ban lech mui gio trong doi soat giao dich va de xuat cach chuan hoa thoi gian bang Java 8 Date Time API.

[What-if Scenario]
Core Banking cua SecureBank ghi nhan transactionDate theo mui gio GMT+7, trong khi file doi tac Visa/Mastercard ghi nhan thoi gian theo GMT+0. Neu chi so sanh LocalDateTime hoac ngay/thang thuan tuy, cung mot giao dich co the bi xem la lech ngay.

[Yeu cau]
1. Giai thich vi sao so sanh LocalDateTime truc tiep la sai trong bai toan nay.
2. De xuat cach dung ZonedDateTime de gan dung ZoneId cho tung nguon:
   - Core Banking: Asia/Ho_Chi_Minh hoac GMT+7.
   - Partner: UTC hoac GMT+0.
3. Chuan hoa ca hai thoi diem ve UTC bang withZoneSameInstant(ZoneOffset.UTC).
4. Sau khi chuan hoa, moi so sanh Instant hoac ZonedDateTime UTC.
5. Dua vi du cu the: Core ghi 2026-06-15T08:00:00 GMT+7, Partner ghi 2026-06-15T01:00:00 GMT+0. Chung phai duoc xem la cung thoi diem.

[Dinh dang dau ra]
Tra loi bang tieng Viet, gom phan giai thich, quy tac xu ly va doan code Java ngan minh hoa.
```

### 2.3. Prompt Buoc 3 - Code Generation with CoT

```text
[Vai tro]
Hay dong vai tro la Senior Java Developer trong du an Spring Boot ngan hang.

[Muc tieu]
Viet ma nguon Java Spring Boot cho ReconciliationService co phuong thuc:

ReconciliationResult reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns)

[Ngu canh]
SecureBank can doi soat giao dich hang ngay giua Core Banking va Visa/Mastercard. Can so khop theo transactionId, chuan hoa thoi gian ve UTC, phat hien lech so tien, lech trang thai, lech thoi gian va giao dich thieu o mot trong hai nguon.

[Rang buoc]
1. Su dung Java 17.
2. Su dung Spring Boot @Service.
3. Su dung Lombok @Slf4j de ghi log.
4. Transaction gom: id, amount, status, transactionTime, sourceZone.
5. amount dung BigDecimal.
6. transactionTime dung LocalDateTime, sourceZone dung ZoneId.
7. Truoc khi so sanh thoi gian, phai chuan hoa bang ZonedDateTime ve UTC.
8. So khop theo ID.
9. Neu lech amount, status hoac time thi tao ReconciliationIssue.
10. Neu giao dich chi co o Core hoac chi co o Partner thi tao ReconciliationIssue.
11. Khong lam sap toan bo tien trinh neu mot ban ghi loi; log WARN va dua vao danh sach issue.
12. Log INFO tong so giao dich dau vao va tong so issue.

[Dry-run CoT]
Truoc khi viet code, hay trinh bay ngan gon:
1. Cac buoc thuat toan.
2. Cach tao Map theo transactionId.
3. Cach chuan hoa UTC.
4. Cac loai discrepancy can tao.
Sau do moi sinh ma nguon Java hoan chinh.

[Dinh dang dau ra]
Tra loi bang tieng Viet, gom:
1. Phan phac thao thuat toan.
2. Ma nguon Java hoan chinh cho Transaction, ReconciliationIssue, ReconciliationResult, IssueType va ReconciliationService.
```

## 3. Minh chung thuc te - Log chat 3 luot

~~~markdown
### LUOT 1 - USER

[Vai tro]
Hay dong vai tro la System Designer/Solution Architect cho he thong ngan hang.

[Muc tieu]
Tu van giai phap doi soat giao dich hang ngay giua du lieu Core Banking va file doi soat tu Visa/Mastercard.

[Ngu canh]
Moi ngay SecureBank co the nhan toi 5 trieu giao dich tu Core Banking va 5 trieu giao dich tu doi tac thanh toan quoc te. Can tim ra giao dich bi lech so tien, lech trang thai hoac thieu o mot trong hai he thong.

[Yeu cau]
Hay de xuat va so sanh 2 phuong an:
1. Doi soat truc tiep trong bo nho bang Java Collection.
2. Doi soat o tang database bang SQL Join.

Lap bang so sanh ve hieu nang, RAM, kha nang mo rong, do phuc tap, audit va rui ro restart.

### LUOT 1 - AI

## So sanh 2 phuong an doi soat

| Tieu chi | Java Collection trong bo nho | SQL Join tren database staging |
|---|---|---|
| Hieu nang | Nhanh voi du lieu vua va nho neu RAM du; tra cuu Map theo ID co the O(1). | Tot hon o quy mo lon neu database co index dung; JOIN duoc toi uu boi query planner. |
| Muc tieu thu RAM | Rat cao vi phai nap ca 2 tap du lieu vao JVM. Voi 5 trieu + 5 trieu giao dich co the gay OutOfMemoryError. | Thap hon o tang ung dung; database chiu tai luu tru va xu ly. |
| Kha nang mo rong | Kho mo rong doc lap; can chia batch hoac streaming neu du lieu lon. | Mo rong tot hon qua partition, index, staging table, batch import. |
| Do phuc tap trien khai | De viet nhanh, phu hop POC hoac file nho. | Phuc tap hon vi can schema staging, index, job import, cau SQL doi soat. |
| Audit/truy vet | Kem hon neu chi xu ly trong RAM va khong luu ket qua trung gian. | Tot hon vi co bang staging, bang discrepancy va lich su job. |
| Rui ro restart | Cao; job restart co the mat state neu chua persist. | Thap hon; co the resume dua tren staging table va job status. |

## Khuyen nghi

Voi SecureBank co quy mo 5 trieu giao dich/ngay, nen uu tien **phuong an doi soat o tang database bang staging table va SQL Join**. Java Collection trong RAM chi phu hop cho prototype, doi soat nhanh voi file nho, hoac sau khi da chia batch theo ngay/gio/partner.

Kien truc khuyen nghi:

1. Import file Core va Partner vao 2 bang staging rieng.
2. Tao index tren `transaction_id`, `transaction_date_utc`, `status`.
3. Chay SQL Join/Left Join de tim:
   - Co o Core nhung khong co o Partner.
   - Co o Partner nhung khong co o Core.
   - Cung ID nhung lech amount/status/time.
4. Ghi ket qua vao bang `reconciliation_issues`.
5. Java service dieu phoi job, logging, audit va export bao cao.

---

### LUOT 2 - USER

[Vai tro]
Hay dong vai tro la Senior Java Backend Engineer co kinh nghiem xu ly Date Time trong he thong tai chinh quoc te.

[Muc tieu]
Phan tich kich ban lech mui gio trong doi soat giao dich va de xuat cach chuan hoa thoi gian bang Java 8 Date Time API.

[What-if Scenario]
Core Banking cua SecureBank ghi nhan transactionDate theo mui gio GMT+7, trong khi file doi tac Visa/Mastercard ghi nhan thoi gian theo GMT+0. Neu chi so sanh LocalDateTime hoac ngay/thang thuan tuy, cung mot giao dich co the bi xem la lech ngay.

Hay giai thich va dua code minh hoa bang ZonedDateTime.

### LUOT 2 - AI

## Vi sao khong nen so sanh LocalDateTime truc tiep

`LocalDateTime` chi chua ngay va gio, khong chua mui gio. Neu Core ghi:

```text
2026-06-15T08:00:00 GMT+7
```

va Partner ghi:

```text
2026-06-15T01:00:00 GMT+0
```

thi hai gia tri `LocalDateTime` nhin khac nhau: `08:00` va `01:00`. Tuy nhien chung la **cung mot thoi diem thuc te**. Neu so sanh truc tiep, he thong se bao sai discrepancy.

## Quy tac xu ly

1. Gan dung `ZoneId` cho thoi gian cua tung nguon.
2. Dung `ZonedDateTime.of(localDateTime, zoneId)`.
3. Chuan hoa ve UTC bang `withZoneSameInstant(ZoneOffset.UTC)`.
4. So sanh `Instant` hoac `ZonedDateTime` sau khi da ve UTC.

## Code minh hoa

```java
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;

public class TimeZoneNormalizer {

    public static ZonedDateTime normalizeToUtc(LocalDateTime localDateTime, ZoneId sourceZone) {
        if (localDateTime == null || sourceZone == null) {
            throw new IllegalArgumentException("localDateTime and sourceZone must not be null");
        }

        return ZonedDateTime.of(localDateTime, sourceZone)
                .withZoneSameInstant(ZoneOffset.UTC);
    }

    public static void main(String[] args) {
        LocalDateTime coreTime = LocalDateTime.parse("2026-06-15T08:00:00");
        LocalDateTime partnerTime = LocalDateTime.parse("2026-06-15T01:00:00");

        ZonedDateTime coreUtc = normalizeToUtc(coreTime, ZoneId.of("Asia/Ho_Chi_Minh"));
        ZonedDateTime partnerUtc = normalizeToUtc(partnerTime, ZoneOffset.UTC);

        System.out.println(coreUtc);    // 2026-06-15T01:00Z
        System.out.println(partnerUtc); // 2026-06-15T01:00Z
        System.out.println(coreUtc.toInstant().equals(partnerUtc.toInstant())); // true
    }
}
```

Ket luan: He thong doi soat phai luu va so sanh thoi diem da chuan hoa UTC, khong so sanh `LocalDateTime` thuan tuy.

---

### LUOT 3 - USER

[Vai tro]
Hay dong vai tro la Senior Java Developer trong du an Spring Boot ngan hang.

[Muc tieu]
Viet ma nguon Java Spring Boot cho ReconciliationService co phuong thuc:

ReconciliationResult reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns)

[Rang buoc]
Su dung Java 17, Spring Boot @Service, Lombok @Slf4j. Transaction gom id, amount, status, transactionTime, sourceZone. amount dung BigDecimal, transactionTime dung LocalDateTime, sourceZone dung ZoneId. Truoc khi so sanh thoi gian, phai chuan hoa bang ZonedDateTime ve UTC. So khop theo ID. Neu lech amount, status hoac time thi tao ReconciliationIssue. Neu giao dich chi co o Core hoac chi co o Partner thi tao ReconciliationIssue. Khong lam sap toan bo tien trinh neu mot ban ghi loi; log WARN va dua vao danh sach issue. Log INFO tong so giao dich dau vao va tong so issue.

### LUOT 3 - AI

## 1. Phac thao thuat toan

1. Validate danh sach dau vao; neu null thi xem nhu danh sach rong.
2. Tao `Map<String, Transaction>` cho Core theo `transactionId`.
3. Tao `Map<String, Transaction>` cho Partner theo `transactionId`.
4. Lap qua tap hop ID hop nhat cua ca hai nguon.
5. Voi moi ID:
   - Neu chi co o Core: tao issue `MISSING_IN_PARTNER`.
   - Neu chi co o Partner: tao issue `MISSING_IN_CORE`.
   - Neu co o ca hai: so sanh amount, status, va thoi gian UTC.
6. Dung `ZonedDateTime.of(transactionTime, sourceZone).withZoneSameInstant(ZoneOffset.UTC)` de chuan hoa thoi gian.
7. Neu co discrepancy thi tao `ReconciliationIssue` va log `WARN`.
8. Ket thuc job thi log `INFO` tong so ban ghi va tong so issue.

## 2. Ma nguon Java hoan chinh

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Objects;
import java.util.Set;

public record Transaction(
        String id,
        BigDecimal amount,
        String status,
        LocalDateTime transactionTime,
        ZoneId sourceZone
) {
}

public enum IssueType {
    MISSING_IN_CORE,
    MISSING_IN_PARTNER,
    AMOUNT_MISMATCH,
    STATUS_MISMATCH,
    TIME_MISMATCH,
    INVALID_RECORD
}

public record ReconciliationIssue(
        IssueType type,
        String transactionId,
        String message,
        String coreValue,
        String partnerValue
) {
}

public record ReconciliationResult(
        int coreTransactionCount,
        int partnerTransactionCount,
        int issueCount,
        List<ReconciliationIssue> issues
) {
    public ReconciliationResult {
        issues = List.copyOf(issues);
    }
}

@Slf4j
@Service
public class ReconciliationService {

    public ReconciliationResult reconcile(
            List<Transaction> coreTxns,
            List<Transaction> partnerTxns
    ) {
        List<Transaction> safeCoreTxns = coreTxns == null ? List.of() : coreTxns;
        List<Transaction> safePartnerTxns = partnerTxns == null ? List.of() : partnerTxns;
        List<ReconciliationIssue> issues = new ArrayList<>();

        log.info(
                "Starting reconciliation. coreTransactionCount={}, partnerTransactionCount={}",
                safeCoreTxns.size(),
                safePartnerTxns.size()
        );

        Map<String, Transaction> coreMap = buildTransactionMap(safeCoreTxns, "CORE", issues);
        Map<String, Transaction> partnerMap = buildTransactionMap(safePartnerTxns, "PARTNER", issues);

        Set<String> allTransactionIds = new HashSet<>();
        allTransactionIds.addAll(coreMap.keySet());
        allTransactionIds.addAll(partnerMap.keySet());

        for (String transactionId : allTransactionIds) {
            Transaction coreTransaction = coreMap.get(transactionId);
            Transaction partnerTransaction = partnerMap.get(transactionId);

            if (coreTransaction == null) {
                addIssue(
                        issues,
                        IssueType.MISSING_IN_CORE,
                        transactionId,
                        "Transaction exists in partner file but not in Core Banking",
                        null,
                        "present"
                );
                continue;
            }

            if (partnerTransaction == null) {
                addIssue(
                        issues,
                        IssueType.MISSING_IN_PARTNER,
                        transactionId,
                        "Transaction exists in Core Banking but not in partner file",
                        "present",
                        null
                );
                continue;
            }

            compareAmount(coreTransaction, partnerTransaction, issues);
            compareStatus(coreTransaction, partnerTransaction, issues);
            compareTransactionTime(coreTransaction, partnerTransaction, issues);
        }

        log.info(
                "Finished reconciliation. coreTransactionCount={}, partnerTransactionCount={}, issueCount={}",
                safeCoreTxns.size(),
                safePartnerTxns.size(),
                issues.size()
        );

        return new ReconciliationResult(
                safeCoreTxns.size(),
                safePartnerTxns.size(),
                issues.size(),
                issues
        );
    }

    private Map<String, Transaction> buildTransactionMap(
            List<Transaction> transactions,
            String sourceName,
            List<ReconciliationIssue> issues
    ) {
        Map<String, Transaction> transactionMap = new HashMap<>();

        for (int index = 0; index < transactions.size(); index++) {
            Transaction transaction = transactions.get(index);

            if (!isValidTransaction(transaction)) {
                addIssue(
                        issues,
                        IssueType.INVALID_RECORD,
                        null,
                        "Invalid transaction record in " + sourceName + " at index " + index,
                        sourceName,
                        null
                );
                continue;
            }

            Transaction duplicated = transactionMap.putIfAbsent(transaction.id(), transaction);
            if (duplicated != null) {
                addIssue(
                        issues,
                        IssueType.INVALID_RECORD,
                        transaction.id(),
                        "Duplicate transaction id in " + sourceName,
                        sourceName,
                        transaction.id()
                );
            }
        }

        return transactionMap;
    }

    private boolean isValidTransaction(Transaction transaction) {
        return transaction != null
                && transaction.id() != null
                && !transaction.id().isBlank()
                && transaction.amount() != null
                && transaction.status() != null
                && !transaction.status().isBlank()
                && transaction.transactionTime() != null
                && transaction.sourceZone() != null;
    }

    private void compareAmount(
            Transaction coreTransaction,
            Transaction partnerTransaction,
            List<ReconciliationIssue> issues
    ) {
        if (coreTransaction.amount().compareTo(partnerTransaction.amount()) != 0) {
            addIssue(
                    issues,
                    IssueType.AMOUNT_MISMATCH,
                    coreTransaction.id(),
                    "Transaction amount mismatch",
                    coreTransaction.amount().toPlainString(),
                    partnerTransaction.amount().toPlainString()
            );
        }
    }

    private void compareStatus(
            Transaction coreTransaction,
            Transaction partnerTransaction,
            List<ReconciliationIssue> issues
    ) {
        if (!Objects.equals(coreTransaction.status(), partnerTransaction.status())) {
            addIssue(
                    issues,
                    IssueType.STATUS_MISMATCH,
                    coreTransaction.id(),
                    "Transaction status mismatch",
                    coreTransaction.status(),
                    partnerTransaction.status()
            );
        }
    }

    private void compareTransactionTime(
            Transaction coreTransaction,
            Transaction partnerTransaction,
            List<ReconciliationIssue> issues
    ) {
        ZonedDateTime coreUtc = normalizeToUtc(coreTransaction);
        ZonedDateTime partnerUtc = normalizeToUtc(partnerTransaction);

        if (!coreUtc.toInstant().equals(partnerUtc.toInstant())) {
            addIssue(
                    issues,
                    IssueType.TIME_MISMATCH,
                    coreTransaction.id(),
                    "Transaction time mismatch after UTC normalization",
                    coreUtc.toString(),
                    partnerUtc.toString()
            );
        }
    }

    private ZonedDateTime normalizeToUtc(Transaction transaction) {
        return ZonedDateTime
                .of(transaction.transactionTime(), transaction.sourceZone())
                .withZoneSameInstant(ZoneOffset.UTC);
    }

    private void addIssue(
            List<ReconciliationIssue> issues,
            IssueType type,
            String transactionId,
            String message,
            String coreValue,
            String partnerValue
    ) {
        ReconciliationIssue issue = new ReconciliationIssue(
                type,
                transactionId,
                message,
                coreValue,
                partnerValue
        );

        issues.add(issue);
        log.warn(
                "Reconciliation issue detected. type={}, transactionId={}, message={}",
                type,
                transactionId,
                message
        );
    }
}
```

## Ghi chu

Trong san pham production, neu doi soat 5 trieu giao dich/ngay, service nay nen chay theo batch hoac dua tren staging table. Ban code tren phu hop minh hoa logic service, unit test, hoac doi soat tap du lieu da duoc chia nho.
~~~

## 4. Ket luan

Quy trinh 3 buoc giup AI khong chi viet code ngay ma phai:

- So sanh phuong an kien truc truoc khi chon cach lam.
- Kiem tra bay lech mui gio truoc khi doi soat ngay gio.
- Sinh code co chuan hoa UTC, tao discrepancy co cau truc va logging phu hop voi he thong ngan hang.
