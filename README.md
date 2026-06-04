## Smart Product Pricing Challenge

In e-commerce, determining the optimal price point for products is crucial for marketplace success and customer satisfaction. This project proposes a ML solution that analyzes product details and predicts the price of the product. The relationship between product attributes and pricing is complex - with factors such as brand, specifications and product quantity directly influencing price. The task is to build a model that can analyze these product details holistically and suggest an optimal price.

### Data Description:

The dataset consists of the following columns:

1. **sample_id:** A unique identifier for the input sample
2. **catalog_content:** Text field containing title, product description and an Item Pack Quantity(IPQ) concatenated.
3. **image_link:** Public URL where the product image is available for download. 
   Example link - https://m.media-amazon.com/images/I/71XfHPR36-L.jpg
   To download images use `download_images` function from `src/utils.py`. See sample code in `src/test.ipynb`.
4. **price:** Price of the product (Target variable - only available in training data)

### Dataset Details:

- **Training Dataset:** 75k products with complete product details and prices
- **Test Set:** 75k products for final evaluation
- **Dataset link** Find the dataset files (CSVs) here https://drive.google.com/drive/folders/1-5SF5nozAxRW2kmVIvCMUqRRRsc7y4-D?usp=drive_link (yeah not on github)

**Note** Create a folder names dataset in root directory and add all the csv files.


### Output Format:

The output file is a CSV with 2 columns:

1. **sample_id:** It uniquely identified each product in the test dataset
2. **price:** A float value representing the predicted price of the product.

Predictions were generated for all sample IDs in the test dataset.

### File Descriptions:

*Source files*

1. **src/utils.py:** Contains helper functions for downloading images from the image_link.
2. **sample_code.py:** Sample dummy code to generate a test output file in the given format.
3. **main.py** The main model (other files are just to learn and test while training)

*Dataset files*

1. **dataset/train.csv:** Training file with labels (`price`).
2. **dataset/test.csv:** Test file without output labels (`price`). Generated predictions using your the model on this file's data and formated the output file to match sample_test_out.csv
3. **dataset/sample_test.csv:** Sample test input file.
4. **dataset/sample_test_out.csv:** Sample outputs for sample_test.csv. The output for test.csv must be formatted in the exact same way. Note: The predictions in the file might not be correct

### Constraints:

1. Output is formated to match the sample output file exactly.

2. Predicted prices must be positive float values.

3. Final model should be a MIT/Apache 2.0 License model and up to 8 Billion parameters.

### Evaluation:

Model is evaluated using **Symmetric Mean Absolute Percentage Error (SMAPE)**: A statistical measure that expresses the relative difference between predicted and actual values as a percentage, while treating positive and negative errors equally.

**Formula:**
```
SMAPE = (1/n) * Σ |predicted_price - actual_price| / ((|actual_price| + |predicted_price|)/2)
```

**Example:** If actual price = $100 and predicted price = $120  
SMAPE = |100-120| / ((|100| + |120|)/2) * 100% = 18.18%

**This Model SMAPE** 51.2

**Note:** SMAPE is bounded between 0% and 200%. Lower values indicate better performance.

### Findings while training:

- Consider both textual features (catalog_content) and visual features (product images)
- Explore feature engineering techniques for text and image data
- Consider ensemble methods combining different model types
- Pay attention to outliers and data preprocessing