# 🎬 Netflix Movies Analysis with Superlinked

A simple, educational project that analyzes Netflix movies and builds genre prediction models using machine learning and semantic embeddings.

## 📋 What This Project Does

1. **Data Analysis**: Identifies trends in Netflix movies by release year and genre
2. **Simple ML Model**: Trains a baseline genre predictor using TF-IDF and Naive Bayes
3. **MongoDB Integration**: Stores poorly predicted movies in MongoDB Atlas for analysis
4. **Advanced Model**: Improves accuracy using Superlinked semantic embeddings
5. **Visual Comparisons**: Shows clear before/after model performance

## 🚀 Quick Start

### 1. Install Dependencies

```bash
pip install -r requirements.txt
```

### 2. Run the Notebook

```bash
jupyter notebook netflix_analysis.ipynb
```

### 3. Execute All Cells

Run each cell in sequence from top to bottom. The notebook will:
- Load and analyze the Netflix dataset
- Train two models (simple and improved)
- Connect to MongoDB and upload results
- Show visualizations and comparisons

## 📦 Key Technologies

- **pandas & numpy**: Data manipulation and analysis
- **scikit-learn**: Machine learning models and evaluation
- **Superlinked**: Semantic embeddings for better text understanding
- **MongoDB**: Cloud database for storing predictions
- **matplotlib & seaborn**: Data visualization

## 🎯 What You'll Learn

### Simple Model (TF-IDF + Naive Bayes)
- Uses word frequency to represent text
- Fast and interpretable
- Good baseline but limited understanding

### Improved Model (Superlinked + Logistic Regression)
- Uses semantic embeddings to capture meaning
- Understands context and relationships
- Better accuracy and generalization

### Why Superlinked?
Superlinked converts text into numerical vectors that capture semantic meaning. For example:
- "thrilling adventure" and "exciting journey" are close in vector space
- "romantic drama" and "love story" are similar
- This helps the model make better predictions!

## 🗄️ MongoDB Connection

The notebook uses MongoDB Atlas (cloud database) with pre-configured credentials:
- **Database**: `netflix_db`
- **Collection**: `poor_predictions`
- Stores movies that the simple model struggled with

## 📊 Expected Results

- **Simple Model**: ~40-60% accuracy (varies by dataset)
- **Improved Model**: ~5-15% accuracy improvement
- **Insights**: Clear visualization of which predictions improved

## 🔧 Customization Ideas

1. **Try different models**: Random Forest, SVM, Neural Networks
2. **Add more features**: Release year, duration, cast information
3. **Tune hyperparameters**: Experiment with model settings
4. **Use different embeddings**: Try other Superlinked models
5. **Analyze errors**: Deep dive into specific genre confusions

## 📝 Notes

- The notebook is designed to be **simple and readable**
- Each cell has clear comments explaining what it does
- All visualizations are labeled and easy to understand
- Perfect for learning ML and semantic embeddings!

## 🤝 Contributing

Feel free to experiment with the code and improve the models. This is a learning project, so try different approaches and see what works best!

## 📧 Questions?

If you're new to ML or Superlinked:
- Read the comments in each notebook cell
- Check the Summary section at the end
- Experiment with small changes first

Happy analyzing! 🎬🍿
