# MySpringBoot

คลังโปรเจกต์ฝึกพัฒนา Backend ด้วย Spring Boot ที่ศึกษาจาก YouTube และลงมือเขียนโค้ดด้วยตัวเองตั้งแต่ช่วงที่ยังไม่ได้ใช้ AI ช่วยเขียนโค้ด

## Tech Stack

- Java, Spring Boot (`3.5.6`), Maven
- Spring Data JPA / Hibernate
- MySQL (`mysql-connector-j`), Thymeleaf (`BorrowBookApp/`)

## แต่ละโปรเจกต์คืออะไร

- **`firstapp/`**: โปรเจกต์แรกสำหรับฝึกโครงสร้างพื้นฐานของ Spring Boot และการสร้าง Controller (`MyController.java`)
- **`crudapp/`**: โปรเจกต์ฝึกเชื่อมต่อฐานข้อมูลและทำระบบ CRUD ด้วย `Person` Entity, `PersonRepository` และ DAO
- **`BorrowBookApp/`**: ระบบจัดการการยืม-คืนหนังสือเวอร์ชันแรก เชื่อมต่อ MySQL ด้วย Spring Data JPA และแสดงผลหน้าเว็บผ่าน Thymeleaf (`index.html`, `form.html`, `data.html`)
- **`BorrowBookAppV2/`**: เวอร์ชันปรับปรุงโครงสร้างใหม่ต่อจาก `BorrowBookApp` แยกชั้น `Services/` (`BookServices`, `PersonServices`, `Borrowingservices`), `repository/` (DAO) และเพิ่ม `ResourceNotFoundException` เพื่อให้ง่ายต่อการขยายและดูแลระบบ

## จุดเด่นจากโค้ดที่ฝึกเขียน

- **Code-First Database ด้วย JPA Annotations**: ใช้ `@Entity`, `@Table`, `@Id`, `@GeneratedValue(strategy = GenerationType.IDENTITY)` และ `@Column` คู่กับ `spring.jpa.hibernate.ddl-auto=update` เพื่อให้ Spring Boot สร้างและอัปเดตตารางใน MySQL (`my_library_data`) อัตโนมัติจากคลาส Java
- **Entity Relationship (`BorrowBookAppV2/`)**: เชื่อมความสัมพันธ์ระหว่าง `Person`, `Book` และ `Borrowing` ด้วย `@ManyToOne`, `@JoinColumn` และ `@OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)`
- **วิวัฒนาการโครงสร้างโค้ด**: ไล่ระดับจากไฟล์ Controller เดี่ยว (`firstapp/`) -> CRUD (`crudapp/`) -> MVC + Thymeleaf (`BorrowBookApp/`) -> แยก Service Layer และ Custom Exception (`BorrowBookAppV2/`)

## การรันในเครื่อง

```powershell
cd BorrowBookAppV2
./mvnw spring-boot:run
```