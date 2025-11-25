# BAU-Insectv2 Exploratory Data Analysis (EDA)  


## Dataset Used
- Official source: https://data.mendeley.com/datasets/x2c6c8thdk/2  
- Folder structure: `train/` + `test/`   
- Total images: ~10,000+  
- Total classes: 20–23  

## Confirmed Top 5 Most Frequent Classes (Your Version)
| Rank | Class Name      | Approx. Total Images (train + test) |
|------|-----------------|--------------------------------------|
| 1    | **Mosquito**    | ~2,300+                              |
| 2    | **Beetle**      | ~1,900+                              |
| 3    | **Aphids**      | ~1,600+                              |
| 4    | **Mites**       | ~1,200+                              |
| 5    | **Armyworm**    | ~1,000+                              |

Many remaining classes have <150 images → classic long-tail distribution typical in Bangladeshi field-collected datasets.

## What This Notebook Delivers
- [x] Automatic DataFrame creation from train + test folders  
- [x] Combined class distribution bar chart exactly what
- [x] Table + plot of total images per class  
- [x] 20 random real images from each of the top 5 classes (5×4 grid × 5 = 100 images total)  
- [x] Image resolution histogram  

## How to Run (Google Colab – 2 minutes)
1. Download & extract BAU-Insectv2  
2. Upload folder to Colab or mount Drive  
3. Update this single line:  
   ```python
   base_path = "/content/drive/MyDrive/BAU-Insectv2/extracted_folder/pest"
