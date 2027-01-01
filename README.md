# Python Projects

A collection of Python projects covering Excel automation, machine learning, and web development with Django.

## Repository Structure

- `transactions.xlsx`: Dataset used for Excel spreadsheet automation and price updates.
- `project-2-machine-learning/`: Jupyter Notebook built in Google Colab that trains a decision tree model to recommend music genres based on user age and gender (`music.csv`, `music-recommender.joblib`).
- `project-3-pyshop/`: A full-stack e-commerce web application built with Django and Bootstrap featuring a product catalog, admin panel, and database integration.

## Projects Overview

### 1. Excel Automation
Automates spreadsheet processing using `openpyxl` by reading product data from `transactions.xlsx`, applying a discount formula to prices, and generating a bar chart summary.

### 2. Music Genre Recommender (Machine Learning)
- **Tools:** Python, Jupyter Notebook (Google Colab), Pandas, Scikit-learn, Joblib
- **Description:** Cleans and splits `music.csv` into training and test sets, trains a `DecisionTreeClassifier`, measures prediction accuracy, and saves the trained model (`music-recommender.joblib`).

### 3. PyShop Storefront (Django)
- **Tools:** Python, Django, Bootstrap, SQLite
- **Description:** A web storefront displaying available products on `/products/` with an admin dashboard (`/admin/`) to manage inventory, pricing, and product images.

## How to Run Locally

### Clone the Repository

```bash
git clone https://github.com/nagi-shigeiro/python-mosh-projects.git
cd python-mosh-projects
```

### Run the Django Project (PyShop)

1. Navigate to the project folder:
   ```bash
   cd project-3-pyshop
   ```

2. Install Django:
   ```bash
   pip install django
   ```

3. Run database migrations and start the development server:
   ```bash
   python manage.py migrate
   python manage.py runserver
   ```

4. Open `http://127.0.0.1:8000/products/` in your browser.
5.
