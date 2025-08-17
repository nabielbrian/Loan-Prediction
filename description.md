# Judul Project

## Repository Outline
`Repository ini berisi seluruh file dan notebook yang digunakan dalam proyek prediksi persetujuan pinjaman (loan approval):`
```
1. README.md – Penjelasan gambaran umum project.  
2. description.md – Penjelasan tambahan terkait proyek.  
3. M1_Brian_Nabiel.ipynb – Notebook utama untuk eksplorasi data, preprocessing, modelling, dan evaluasi.  
4. M1_Brian_inference.ipynb – Notebook khusus untuk proses inference menggunakan model yang sudah dilatih.  
5. P1M2_Brian_conceptual.txt – Dokumen penjelasan konseptual terkait proyek.  
6. loan_approval_dataset.csv – Dataset mentah.  
7. loaned_data_clean.csv – Dataset setelah dibersihkan dan dipreprocessing.  
8. rf_pipeline_after_tuning.pkl – File pickle berisi pipeline Random Forest setelah hyperparameter tuning.  
9. url.txt – Link pendukung/deployment.  
10. Deploy_M1/ – Folder yang berisi aset terkait deployment model. 
    - app.py – Script aplikasi (Streamlit/Flask) untuk deployment model.
    - eda.py – Script eksplorasi data.
    - predict.py – Script untuk proses prediksi.
    - requirements.txt – Daftar library yang digunakan.
    - loaned_data_clean.csv – Dataset bersih untuk referensi.
    - rf_pipeline_after_tuning.pkl – Model untuk deployment.
```

## Problem Background
`Proyek ini dibuat untuk membantu proses evaluasi kelayakan persetujuan pinjaman secara otomatis berdasarkan data nasabah. Dalam industri keuangan, proses verifikasi dan analisis kredit memerlukan waktu dan sumber daya yang besar. Dengan menggunakan model machine learning, bank atau lembaga pembiayaan dapat memprediksi status persetujuan pinjaman dengan lebih cepat dan efisien, sehingga meningkatkan produktivitas dan mengurangi risiko kredit macet.t`

## Project Output
1. Model Machine Learning Random Forest yang mampu memprediksi status persetujuan pinjaman (Approved atau Rejected) berdasarkan atribut finansial dan profil nasabah.
2. File model pickle (rf_pipeline_after_tuning.pkl) yang siap digunakan untuk deployment.
3. Aplikasi deployment berbasis Python yang menerima input data baru dan mengeluarkan hasil prediksi.

## Data
1. Sumber Data: File loan_approval_dataset.csv.
2. Jumlah Baris: 3.034 observasi.
3. Jumlah Kolom: 19 fitur termasuk target loan_status.
4. Jenis Data: Numerik dan kategorikal (contoh: skor kredit, nilai aset, status pekerjaan, dll).
5. Data Bersih: File loaned_data_clean.csv hasil pembersihan missing values, encoding, dan scaling.
6. Target: loan_status (Approved / Rejected).

## Method
`Metode yang digunakan adalah Supervised Learning dengan model Random Forest Classifier. Langkah-langkah utama:`
1. Data Cleaning – Menghapus duplikasi, mengatasi missing values, encoding variabel kategorikal, dan scaling fitur numerik.
2. EDA (Exploratory Data Analysis) – Analisis distribusi, korelasi fitur, dan insight awal.
3. Pemodelan – Membuat pipeline preprocessing + Random Forest.
4. Hyperparameter Tuning – Menggunakan GridSearchCV untuk mencari kombinasi parameter terbaik.
5. Evaluasi – Menggunakan metrik seperti F1-score dan classification report.
6. Inference – Memprediksi data baru menggunakan model terlatih.

## Stacks
`Bahasa Pemograman : python 3.13`
`Data Manipulation & Analisis`
1. pandas
2. numpy
`Visualisasi`
1. matplotlib
2. seaborn
`Machine Learning & Model Selection`
1. scikitlearn
    - Preprocessing: LabelEncoder, OneHotEncoder, StandardScaler, ColumnTransformer
    - Model: RandomForestClassifier, DecisionTreeClassifier, KNeighborsClassifier, LogisticRegression, AdaBoostClassifier, GradientBoostingClassifier, SVC
    - Model Selection: train_test_split, GridSearchCV, StratifiedKFold, cross_val_score
    - Metrics: f1_score, ConfusionMatrixDisplay, confusion_matrix, classification_report

`Imbalanced Data Handling`
1. imblearn – SMOTE untuk oversampling
2. imblearn.pipeline – Pipeline untuk integrasi preprocessing + modelling

`Statistical Test`
1. scipy.stats – pointbiserialr, chi2_contingency untuk analisis korelasi

`Deployment `
1. pickle – menyimpan model dalam format .pkl
2. requirements.txt – daftar dependencies untuk reproduksi environment

## Reference
`Link Deployment and Dataset`
1. https://loanpredictrepository-uclkdqqfz77bjdbbz6qewr.streamlit.app/
2. https://www.kaggle.com/datasets/architsharma01/loan-approval-prediction-dataset 

---

**Referensi tambahan:**
- [Basic Writing and Syntax on Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)
- [Contoh readme](https://github.com/fahmimnalfrzki/Swift-XRT-Automation)
- [Another example](https://github.com/sanggusti/final_bangkit) (**Must read**)
- [Additional reference](https://www.freecodecamp.org/news/how-to-write-a-good-readme-file/)