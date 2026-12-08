# Lab6_Retrofit_API_2500114656

Bài tập Lab 06: RESTful API & Retrofit 2 (Buổi 08)  
Môn học: Phát triển Ứng dụng Di động Tích hợp AI  
Trường Cao đẳng Văn Lang Sài Gòn (VLSC)  

## Thông tin sinh viên
- **MSSV**: 2500114656
- **Lớp**: VLSC

## 📌 Tính năng ứng dụng
- Fetch dữ liệu sản phẩm từ FakeStoreAPI (`https://fakestoreapi.com/products`) thông qua **Retrofit 2** và **Gson Converter**.
- Áp dụng kiến trúc **MVVM** (Model - View - ViewModel) kết hợp với **Kotlin Coroutines** (`Dispatchers.IO` và `viewModelScope`).
- Logging HTTP Request/Response bằng **OkHttp LoggingInterceptor** ở mức BODY.
- Load ảnh sản phẩm bất đồng bộ bằng thư viện **Coil**.
- Xử lý trạng thái UI hoàn chỉnh:
  - Hiển thị `ProgressBar` trong lúc tải dữ liệu.
  - Hiển thị `RecyclerView` danh sách sản phẩm khi thành công.
  - Hiển thị màn hình báo lỗi (`layoutError`) kèm nút **Thử lại** (`btnRetry`) khi mất kết nối mạng.

## 🛠️ Công nghệ & Thư viện sử dụng
- **Kotlin** & **Android SDK (API 24+)**
- **ViewBinding**
- **Retrofit 2.11.0** & **Gson Converter**
- **OkHttp Logging Interceptor 4.12.0**
- **Coil 2.7.0**
- **AndroidX Lifecycle & LiveData (2.8.7)**
- **KotlinX Coroutines Android (1.9.0)**
- **RecyclerView (1.4.0)**

## 📷 Minh chứng thử nghiệm (Screenshots)
*(Thêm hình ảnh minh chứng màn hình danh sách sản phẩm và trạng thái thông báo lỗi khi không có mạng)*
