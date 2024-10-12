Welcome to the flutter_clean_folder_structure wiki!

# Frequently Asked Questions (FAQ) - Sıkça Sorulan Sorular (SSS)

---

### 1. **Why was this project structure chosen? / Bu proje yapısı neden tercih edildi?**
- **Answer (EN):**  
  This project structure was chosen to implement clean architecture. Clean architecture ensures long-term maintainability, testability, and scalability. By separating concerns into different layers, each module focuses on its specific responsibility, allowing loose coupling between layers.
  
- **Cevap (TR):**  
  Bu proje yapısı, temiz mimariyi uygulamak için tercih edilmiştir. Temiz mimari, projenin uzun vadede sürdürülebilirliğini, test edilebilirliğini ve ölçeklenebilirliğini sağlar. Katmanlar arası sorumluluklar ayrıldığı için, her modül kendi görevine odaklanır ve katmanlar arasında düşük bağımlılık sağlanır.

---

### 2. **What is the difference between the `domain` and `data` layers? / `domain` ve `data` katmanları arasındaki fark nedir?**
- **Answer (EN):**  
  The **`domain` layer** focuses on business logic and is independent of external data sources. It contains rules, entities, and use cases.  
  The **`data` layer** handles external data sources (APIs, databases) and provides data to the domain layer. The data layer implements interfaces defined in the domain layer and manages data fetching, caching, and persistence.

- **Cevap (TR):**  
  **`domain` katmanı**, iş mantığına odaklanır ve harici veri kaynaklarından bağımsızdır. İçinde kurallar, varlıklar ve kullanım senaryoları (`usecases`) bulunur.  
  **`data` katmanı**, harici veri kaynaklarıyla (API'ler, veritabanları) etkileşimde bulunur ve veriyi alan katmanına sağlar. `data` katmanı, `domain` katmanında tanımlanan arayüzleri uygular ve veri getirme, önbellekleme ve saklama işlemlerini yönetir.

---

### 3. **What is the purpose of `injection_container.dart`? / `injection_container.dart` dosyasının amacı nedir?**
- **Answer (EN):**  
  The `injection_container.dart` file is responsible for managing dependency injection in a centralized way. It ensures that dependencies are created and shared across the application using dependency injection, which improves code flexibility, testability, and modularity.

- **Cevap (TR):**  
  `injection_container.dart` dosyası, bağımlılık enjeksiyonunu merkezi bir şekilde yönetmekten sorumludur. Bu dosya, bağımlılıkların nasıl oluşturulup uygulama genelinde paylaşıldığını sağlar. Bu yaklaşım, kodun daha esnek, test edilebilir ve modüler olmasına yardımcı olur.

---

### 4. **How does this structure improve testability? / Bu yapı test edilebilirliği nasıl artırır?**
- **Answer (EN):**  
  This structure allows for each layer and module to be tested independently. For example, business logic in the `domain` layer can be tested without relying on the actual data source by using mocks. Dependency injection further enhances testability by allowing for easy mocking of dependencies during unit testing.

- **Cevap (TR):**  
  Bu yapı, her katmanın ve modülün bağımsız olarak test edilmesine olanak tanır. Örneğin, `domain` katmanındaki iş mantığı, gerçek veri kaynaklarına bağlı olmadan taklitlerle (mock) test edilebilir. Bağımlılık enjeksiyonu ise birim testleri sırasında bağımlılıkların kolayca taklit edilmesini sağlayarak test edilebilirliği daha da artırır.

---

### 5. **Why are data models placed in the `data` layer? / Veri modelleri neden `data` katmanında yer alıyor?**
- **Answer (EN):**  
  Data models represent external data sources, such as API responses or database records, and are responsible for converting these external data structures into Dart objects. This is why they reside in the `data` layer.

- **Cevap (TR):**  
  Veri modelleri, API yanıtları veya veritabanı kayıtları gibi harici veri kaynaklarını temsil eder ve bu dış veri yapılarının Dart nesnelerine dönüştürülmesinden sorumludur. Bu nedenle, `data` katmanında bulunurlar.

---

### 6. **What is the purpose of `usecase` files? / `usecase` dosyalarının amacı nedir?**
- **Answer (EN):**  
  `usecase` files contain the business logic of the application. Each use case defines a specific function or behavior of the app, focusing on **what** the application should do without being concerned about **how** the data is retrieved or presented.

- **Cevap (TR):**  
  `usecase` dosyaları, uygulamanın iş mantığını içerir. Her kullanım senaryosu (usecase), uygulamanın belirli bir işlevini veya davranışını tanımlar. Bu katman, uygulamanın **ne** yapması gerektiğine odaklanır ve verinin **nasıl** alındığı veya sunulduğu ile ilgilenmez.

---

### 7. **What is the difference between `entities` and `models`? / `entities` ve `models` arasındaki fark nedir?**
- **Answer (EN):**  
  - **Entities** are part of the `domain` layer and represent core business objects. They are typically plain Dart objects (POJOs).  
  - **Models** are part of the `data` layer and represent external data sources. They are often used to map API responses or database records to Dart objects.

- **Cevap (TR):**  
  - **Entities (Varlıklar)**, `domain` katmanının bir parçasıdır ve temel iş nesnelerini temsil eder. Genellikle sade Dart nesneleridir (POJO).  
  - **Models (Modeller)**, `data` katmanının bir parçasıdır ve harici veri kaynaklarını temsil eder. API yanıtlarını veya veritabanı kayıtlarını Dart nesnelerine dönüştürmek için kullanılırlar.

---

### 8. **Where can I manage the themes and styles of the project? / Projenin temalarını ve stilini nerede yönetebilirim?**
- **Answer (EN):**  
  All themes and styles of the application are managed under the `lib/presentation/themes/` folder. This folder contains styling, color palettes, and font configurations that control the overall look and feel of the app.

- **Cevap (TR):**  
  Uygulamanın tüm temaları ve stilleri `lib/presentation/themes/` klasöründe yönetilir. Bu klasörde, uygulamanın genel görünüm ve hissini kontrol eden stil dosyaları, renk paletleri ve yazı tipleri bulunur.

---

### 9. **Is this structure suitable for large-scale projects? / Bu yapı büyük ölçekli projeler için uygun mu?**
- **Answer (EN):**  
  Yes, this structure is particularly suitable for large-scale projects. By separating concerns into distinct layers, it helps manage the complexity and allows teams to work independently on different parts of the application, making the codebase easier to maintain and scale over time.

- **Cevap (TR):**  
  Evet, bu yapı özellikle büyük ölçekli projeler için uygundur. Sorumlulukların farklı katmanlara ayrılması sayesinde, proje karmaşıklığı daha iyi yönetilir ve ekiplerin uygulamanın farklı bölümlerinde bağımsız olarak çalışabilmesine olanak tanır. Bu, kod tabanının uzun vadede daha kolay sürdürülebilir ve ölçeklenebilir olmasını sağlar.

---

### 10. **Do I need the `lib/data/graphql/` folder if I am not using GraphQL? / GraphQL kullanmazsak `lib/data/graphql/` klasörüne ihtiyacımız var mı?**
- **Answer (EN):**  
  No, if you are not using GraphQL, this folder is not necessary. You can skip this folder if you are using other data sources like REST APIs or databases.

- **Cevap (TR):**  
  Hayır, GraphQL kullanmıyorsanız bu klasör gerekli değildir. Eğer başka veri kaynakları (REST API'ler veya veritabanları) kullanıyorsanız, bu klasörü dahil etmenize gerek yoktur.
