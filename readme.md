### **Dataset**: [Google Drive Link](https://drive.google.com/drive/folders/1GFgGNi4LdRvGDwBo5IvUtJwrwkyLSzJA?usp=sharing)

- **Tên**: Text OCR  

- **Nguồn**: Kaggle  

- **Số bản ghi**:  

    - **Ảnh**: 21,778  
    
    - **BBox và transcript**: 1,052,354  

- **Lọc dữ liệu**: Chọn 4,000 ảnh thỏa mãn:  

    - Có dưới 10 bbox trên mỗi ảnh.  
    
    - Không có bbox nào có diện tích nhỏ hơn 100 pixel.  

- **Cấu trúc dataset**:
    ```
    dataset/
    ├── images/
    │   ├── train/
    │   │   ├── <image_id>.jpg
    │   ├── val/
    │   │   ├── <image_id>.jpg
    │   └── test/
    │       ├── <image_id>.jpg
    ├── annotations/
    │   ├── train/
    │   │   ├── <image_id>.json
    │   ├── val/
    │   │   ├── <image_id>.json
    │   └── test/
    │       ├── <image_id>.json
    └── data.csv
    ```

---

### **`report.pdf`**:
- Báo cáo nội dung lý thuyết.  

- Kết quả thực nghiệm.  

---

### **`cau_1`**:
- Chứa code câu 1: `cau_1.ipynb`.  

---

### **`cau_2`**:
- **`preprocess.ipynb`**: Tiền xử lý và chia dữ liệu theo cấu trúc trên.  

- **`cau_2.ipynb`**: Code huấn luyện mô hình OCR.  
