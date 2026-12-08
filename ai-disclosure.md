# AI Disclosure (Khai báo sử dụng AI)

## Thông tin dự án
- **Dự án**: Lab6_Retrofit_API_2500114656
- **MSSV**: 2500114656

## Nhắc lệnh AI (Prompts) & Vai trò hỗ trợ
1. **Khởi tạo & Cấu hình Gradle / Manifest**:
   - *Prompt*: Khai báo các thư viện Retrofit 2.11.0, Gson, OkHttp Logging, Coil, RecyclerView, ViewModel/LiveData trong `libs.versions.toml` và `build.gradle.kts`, cấu hình quyền Internet trong `AndroidManifest.xml`.
   - *Kết quả*: AI đã tạo các entry version catalog chuẩn và hỗ trợ sync Gradle.

2. **Xây dựng Data Model (Product DTO)**:
   - *Prompt*: Tạo Kotlin data class `Product` với các thuộc tính id, title, price, imageUrl bọc trong `@SerializedName`.
   - *Kết quả*: Sinh code `vn.edu.vlsc.lab6.model.Product`.

3. **Cấu hình Retrofit Client & ApiService**:
   - *Prompt*: Xây dựng `ApiService` interface chứa `@GET("products") suspend fun getProducts()` và singleton `RetrofitClient` với `BASE_URL = "https://fakestoreapi.com/"` tích hợp `HttpLoggingInterceptor` BODY level.
   - *Kết quả*: Sinh code trong package `vn.edu.vlsc.lab6.api`.

4. **Kiến trúc MVVM & Repository**:
   - *Prompt*: Viết `ProductRepository` gọi API trên `Dispatchers.IO` và `ProductViewModel` quản lý `LiveData` sản phẩm, trạng thái `isLoading`, `errorMessage`.
   - *Kết quả*: Sinh code trong package `vn.edu.vlsc.lab6.repository` và `vn.edu.vlsc.lab6.viewmodel`.

5. **Thiết kế UI & Adapter**:
   - *Prompt*: Thiết kế `item_product.xml` CardView, `ProductAdapter` sử dụng ListAdapter & DiffUtil kết hợp Coil `load`, kết nối trong `MainActivity.kt`.
   - *Kết quả*: Hoàn thiện giao diện ứng dụng chuẩn theo yêu cầu tài liệu Lab 6.
