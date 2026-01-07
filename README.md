
# Car Sales Price Predict

This project focuses on predicting the **selling price of used cars** using a **Random Forest Regressor**.  
It demonstrates a complete machine learning regression pipeline on real-world automotive data.

---

## Project Structure

- **car data.csv** – Dataset containing car features and selling prices  
- **car_price_predict.ipynb** – Jupyter Notebook for data preprocessing, training, and evaluation  
- **model.pkl** (optional) – Saved trained model  

---

## Objective

The main objective is to build a regression model that predicts car selling prices based on multiple vehicle attributes such as age, fuel type, transmission, and mileage.

---

## Dataset Description

The dataset includes the following features:

- `Year` – Year of manufacture  
- `Present_Price` – Current showroom price  
- `Kms_Driven` – Distance driven  
- `Fuel_Type` – Petrol / Diesel / CNG  
- `Seller_Type` – Dealer or Individual  
- `Transmission` – Manual or Automatic  
- `Owner` – Number of previous owners  
- `Selling_Price` – Target variable  

---

## Model Used

- **Random Forest Regressor**
  - Captures non-linear relationships
  - Robust against overfitting
  - Requires minimal feature scaling

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Naman0911/Car-Sales-Price-Predict.git
   ```

2. Install dependencies:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```

3. Run the notebook:
   ```bash
   jupyter notebook car_price_predict.ipynb
   ```

---

## Evaluation Metrics

- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

## License

This project is open-source and intended for educational purposes.
