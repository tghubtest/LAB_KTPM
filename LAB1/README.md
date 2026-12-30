# Lab 01 - Kiểm thử đơn vị với JUnit

Bài tập viết và chạy unit test bằng JUnit Jupiter trên dự án Maven (gồm 2 project `Lab01_JUnit`, `Lab01_ThucHanh` và file báo cáo Word).

- **Sinh viên:** Nguyễn Thị Thùy Trang
- **MSSV:** 1250080206

## Môi trường
- Windows 11 (64-bit)
- Apache NetBeans IDE 25
- JDK 24 (`24.0.1`)
- Maven (tích hợp sẵn trong NetBeans 25), `maven-surefire-plugin` `3.5.3`
- JUnit Jupiter `6.1.1` (khai báo qua `junit-bom:6.1.1`)

## Cấu trúc thư mục
```text
LAB1/
├── README.md
├── 1250080206_NguyenThiThuyTrang_Lab01_JUnit.docx   # Bảng test case & ảnh minh chứng
├── Lab01_JUnit/                                       # Bài 1–3 và bài tập thêm (MathUtils)
│   ├── pom.xml
│   └── src/
│       ├── main/java/fpoly/   # App.java, MathUtils.java
│       └── test/java/fpoly/   # TestJUnit.java, AppTest.java, MathUtilsTest.java
└── Lab01_ThucHanh/                                    # Phần thực hành TH1–TH3
    ├── pom.xml
    └── src/
        ├── main/java/fpoly/   # MayTinh.java, ChuoiTienIch.java
        └── test/java/fpoly/   # MayTinhTest.java, MayTinhCsvTest.java, ChuoiTienIchTest.java
```

## Nội dung đã làm
- **`Lab01_JUnit`**
  - Bài 1: Tạo Maven project, thêm JUnit Jupiter `6.1.1` vào `pom.xml`.
  - Bài 2 (`TestJUnit`): Test đầu tiên với `@Test` và `assertEquals`.
  - Bài 3 (`App`, `AppTest`): Bảng test case `TC01–TC05`, test hàm `isEvenNumber` bằng `@ParameterizedTest` + `@ValueSource`; thử `{2, 3}` để xem lỗi FAIL, test thêm `0` và `-6`, rồi trả về `{2, 4}`.
  - Bài tập thêm (`MathUtils`, `MathUtilsTest`): Bảng test case `MU01–MU15`, test `isPrime` và `max` bằng `@ValueSource`, `@CsvSource`.
- **`Lab01_ThucHanh`**
  - TH1 (`MayTinh`, `MayTinhTest`): Bảng test case `MT01–MT06`, test `cong`, `tru`, `nhan`, `laSoDuong` bằng `@Test`.
  - TH2 (`MayTinhCsvTest`): Bảng test case `CS01–CS05`, test `cong` với nhiều bộ dữ liệu bằng `@CsvSource`.
  - TH3 (`ChuoiTienIch`, `ChuoiTienIchTest`): Bảng test case `CT01–CT09`, test `daoNguoc`, `laDoiXung`, `demNguyenAm`; có thử đổi `"java, 2"` thành `"java, 3"` để đọc lỗi FAIL rồi sửa lại.
- **Báo cáo:** Điền kết quả thực tế/trạng thái vào đủ bảng test case và đính kèm ảnh Output trong file `.docx`.

## Kết quả chạy test

| Project / Class | Số test | Kết quả |
| --- | :---: | --- |
| `Lab01_JUnit` / `TestJUnit` | 1 | 1 pass |
| `Lab01_JUnit` / `AppTest` (`{2, 4}`) | 2 | 2 pass |
| `Lab01_JUnit` / `AppTest` (`{2, 3}` - thử lỗi) | 2 | 1 pass, 1 fail (`expected: <true> but was: <false>`) |
| `Lab01_JUnit` / `AppTest` (`{2, 4, 0, -6}`) | 4 | 4 pass |
| `Lab01_JUnit` / `MathUtilsTest` | 15 | 15 pass |
| **Tổng `Lab01_JUnit` (bộ `{2, 4}`)** | **18** | **BUILD SUCCESS** |
| `Lab01_ThucHanh` / `MayTinhTest` | 4 | 4 pass |
| `Lab01_ThucHanh` / `MayTinhCsvTest` | 5 | 5 pass |
| `Lab01_ThucHanh` / `ChuoiTienIchTest` | 9 | 9 pass (lượt thử `"java, 3"`: 1 fail, `expected: <3> but was: <2>`) |
| **Tổng `Lab01_ThucHanh`** | **18** | **BUILD SUCCESS** |

## Lỗi gặp phải & cách sửa
- **`pom.xml` báo thiếu version `junit-jupiter`, dự án `[unloadable]`:** do NetBeans chưa đồng bộ `junit-bom:6.1.1`. Mình lưu file, bấm Build (`F11`) rồi Reload POM là tải đủ thư viện.
- **Không chọn được `Test Packages` khi tạo `TestJUnit.java`:** do chưa có thư mục `src/test/java`. Mình qua tab **Files** tạo thủ công `src/test/java/fpoly` là hiện lại.
- **Tạo nhầm package `MathUtils` chứa file `java.java`:** do lỡ gõ cả đuôi `.java` vào ô tên class. Mình xóa đi, tạo lại trong package `fpoly` và chỉ nhập `MathUtils`.
- **5 test `testIsPrimeTrue` fail (`expected: <true> but was: <false>`):** do gõ sai điều kiện trong hàm `isPrime` nên hàm luôn trả về `false`. Mình rà sửa lại logic kiểm tra số nguyên tố, chạy lại pass 15/15.

## Cách chạy lại
**Bằng NetBeans 25:**
1. Mở lần lượt `LAB1/Lab01_JUnit` và `LAB1/Lab01_ThucHanh` (**File > Open Project...**).
2. Chờ Maven tải thư viện (hoặc chuột phải project → **Build** / **Reload POM**).
   - *Lưu ý:* `pom.xml` đang dùng `<maven.compiler.release>24</maven.compiler.release>`. Nếu máy chạy JDK 17 hoặc 21, đổi số `24` thành phiên bản tương ứng rồi lưu lại.
3. Chọn project → **Run > Test Project** (`Alt + F6`). Kết quả mong đợi: cả 2 project đều `18 tests run, 0 failures, BUILD SUCCESS`.

**Bằng terminal (nếu có cài sẵn `mvn`):**
```bash
cd LAB1/Lab01_JUnit && mvn test
cd ../Lab01_ThucHanh && mvn test
```

Bảng test case chi tiết và ảnh minh chứng nằm trong file `1250080206_NguyenThiThuyTrang_Lab01_JUnit.docx`.
