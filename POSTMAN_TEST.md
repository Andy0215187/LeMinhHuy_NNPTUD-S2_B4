# Hướng dẫn Test API với Postman

Base URL: `http://localhost:3000`

---

## 1. GET - Lấy tất cả sản phẩm

### 1.1. Lấy tất cả sản phẩm (mặc định)
```
GET http://localhost:3000/products
```

### 1.2. Lấy sản phẩm với phân trang
```
GET http://localhost:3000/products?page=1&limit=5
```

### 1.3. Tìm kiếm theo title
```
GET http://localhost:3000/products?title=Classic
```

### 1.4. Tìm kiếm theo slug (exact match) ⭐
```
GET http://localhost:3000/products?slug=classic-red-pullover-hoodie
```

### 1.5. Lọc theo giá
```
GET http://localhost:3000/products?minPrice=10&maxPrice=50
```

### 1.6. Kết hợp nhiều query
```
GET http://localhost:3000/products?title=Classic&minPrice=20&maxPrice=80&page=1&limit=10
```

---

## 2. GET - Lấy sản phẩm theo ID

```
GET http://localhost:3000/products/1
```

---

## 3. POST - Tạo sản phẩm mới

### 3.1. Tạo sản phẩm hợp lệ (tiếng Việt) ⭐
```
POST http://localhost:3000/products
Content-Type: application/json

{
  "title": "Điện thoại Samsung",
  "price": 15000000,
  "description": "Điện thoại Samsung mới nhất với nhiều tính năng hiện đại",
  "category": {
    "id": 2,
    "name": "Electronics",
    "slug": "electronics",
    "image": "https://i.imgur.com/ZANVnHE.jpeg"
  },
  "images": [
    "https://example.com/image1.jpg",
    "https://example.com/image2.jpg"
  ]
}
```

**Kết quả mong đợi:** Slug tự động tạo thành `dien-thoai-samsung`

### 3.2. Tạo sản phẩm với ký tự đặc biệt ⭐
```
POST http://localhost:3000/products
Content-Type: application/json

{
  "title": "Áo thun @#$%^&*() Nike!",
  "price": 500000,
  "description": "Áo thun Nike chất lượng cao",
  "category": {
    "id": 1,
    "name": "Clothes",
    "slug": "clothes"
  },
  "images": [
    "https://example.com/nike.jpg"
  ]
}
```

**Kết quả mong đợi:** Slug sẽ là `ao-thun-nike` (ký tự đặc biệt bị loại bỏ)

### 3.3. Test validation - Thiếu title
```
POST http://localhost:3000/products
Content-Type: application/json

{
  "price": 1000000,
  "description": "Mô tả sản phẩm",
  "category": {
    "id": 1,
    "name": "Clothes"
  },
  "images": ["https://example.com/image.jpg"]
}
```

**Kết quả mong đợi:** Status 400 - "title is required and cannot be empty"

### 3.4. Test validation - Price không phải số
```
POST http://localhost:3000/products
Content-Type: application/json

{
  "title": "Sản phẩm test",
  "price": "không phải số",
  "description": "Mô tả",
  "category": {
    "id": 1,
    "name": "Clothes"
  },
  "images": ["https://example.com/image.jpg"]
}
```

**Kết quả mong đợi:** Status 400 - "price must be a number"

### 3.5. Test validation - Thiếu description
```
POST http://localhost:3000/products
Content-Type: application/json

{
  "title": "Sản phẩm test",
  "price": 1000000,
  "description": "",
  "category": {
    "id": 1,
    "name": "Clothes"
  },
  "images": ["https://example.com/image.jpg"]
}
```

**Kết quả mong đợi:** Status 400 - "description is required and cannot be empty"

---

## 4. PUT - Cập nhật sản phẩm

```
PUT http://localhost:3000/products/1
Content-Type: application/json

{
  "title": "Sản phẩm đã cập nhật",
  "price": 2000000
}
```

---

## 5. DELETE - Xóa sản phẩm (soft delete)

```
DELETE http://localhost:3000/products/1
```

---

## 6. Test Validation Query Parameters ⭐

### 6.1. Test page không phải số nguyên dương
```
GET http://localhost:3000/products?page=-1
GET http://localhost:3000/products?page=0
GET http://localhost:3000/products?page=1.5
GET http://localhost:3000/products?page=abc
```

**Kết quả mong đợi:** Status 400 - "page must be a positive integer"

### 6.2. Test limit không phải số nguyên dương
```
GET http://localhost:3000/products?limit=-5
GET http://localhost:3000/products?limit=0
GET http://localhost:3000/products?limit=2.5
GET http://localhost:3000/products?limit=xyz
```

**Kết quả mong đợi:** Status 400 - "limit must be a positive integer"

### 6.3. Test maxPrice < minPrice ⭐
```
GET http://localhost:3000/products?minPrice=50&maxPrice=20
```

**Kết quả mong đợi:** Status 400 - "maxPrice must be greater than or equal to minPrice"

### 6.4. Test minPrice không phải số
```
GET http://localhost:3000/products?minPrice=abc
```

**Kết quả mong đợi:** Status 400 - "minPrice must be a number"

### 6.5. Test maxPrice không phải số
```
GET http://localhost:3000/products?maxPrice=xyz
```

**Kết quả mong đợi:** Status 400 - "maxPrice must be a number"

---

## 7. Test Cases Quan Trọng (Theo yêu cầu) ⭐

### 7.1. Test slug với tiếng Việt
```
POST http://localhost:3000/products
Content-Type: application/json

{
  "title": "Điện thoại Samsung",
  "price": 15000000,
  "description": "Mô tả sản phẩm",
  "category": {
    "id": 2,
    "name": "Electronics",
    "slug": "electronics"
  },
  "images": ["https://example.com/image.jpg"]
}
```

**Kiểm tra:** Slug phải là `dien-thoai-samsung`

### 7.2. Test query theo slug
```
GET http://localhost:3000/products?slug=dien-thoai-samsung
```

**Kết quả mong đợi:** Trả về sản phẩm có slug chính xác là `dien-thoai-samsung`

---

## Tóm tắt các tính năng cần test:

✅ **Truy vấn theo slug** (check equal)  
✅ **Validate không được để trống** khi POST  
✅ **Validate price phải là số**  
✅ **Xử lý ký tự đặc biệt trong slug** (từ title)  
✅ **Validate page, limit là số nguyên dương**  
✅ **Validate maxPrice >= minPrice**

---

## Lưu ý khi test:

1. Đảm bảo server đang chạy: `npm start`
2. Sử dụng Postman hoặc công cụ tương tự
3. Kiểm tra Content-Type: `application/json` cho POST/PUT
4. Kiểm tra Status Code và Response Message
5. Test cả các trường hợp hợp lệ và không hợp lệ

