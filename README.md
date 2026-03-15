# Image Caption Generator

I made this project to understand how deep learning can be used to describe images in plain English. The idea is simple — you give it a photo and it tells you what's in it.

---

## About the Project

I always found it interesting how apps like Google Photos can automatically tag and describe images. I wanted to understand how that actually works under the hood, so I decided to build one myself using Python and Keras.

The model looks at an image, understands what's in it, and then writes a short sentence describing it. For example, give it a photo of two kids playing football and it might say "two boys play with a ball in a field".

---

## How it works

There are two parts to this:

First, I used a pretrained model called **DenseNet201** to extract features from images. I didn't train this from scratch because that would take weeks. Instead I used its pretrained weights and just removed the last layer so I could get a 1920-dimensional feature vector for each image.

Second, I fed those features into an **LSTM** which is basically a network that is good at understanding sequences. The LSTM takes the image features along with the words generated so far and predicts the next word. It keeps doing this until it decides the sentence is done.

I trained this on the **Flickr8k dataset** which has 8000 images each with 5 captions written by real people. So the model had 40000 examples to learn from.

---

## Project Structure

```
Image-Caption-Generator/
│
├── caption-generator.ipynb    
├── requirements.txt           
├── README.md                  
│
└── data/                      
    ├── captions.txt           
    └── Images/                
```

---

## Setup

**Clone the repo**
```bash
git clone https://github.com/adityawadhwani03/Image-Caption-Generator.git
cd Image-Caption-Generator
```

**Download the dataset**

Get it from here: https://www.kaggle.com/datasets/adityajn105/flickr8k

Put the files inside a folder called `data/` like this:
```
data/
├── captions.txt
└── Images/
```

**Install dependencies**
```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

**Run the notebook**
```bash
jupyter notebook
```

Open `caption-generator.ipynb` and run all cells. Fair warning — the feature extraction step took about 25 minutes on my laptop and training took around an hour. So keep it plugged in.

---

## Tech Stack

Python, TensorFlow, Keras, NumPy, Pandas, Matplotlib, Jupyter Notebook

---

## Things I learned

Honestly this project taught me a lot. I had no idea how transfer learning worked before this. Using a pretrained DenseNet and just plugging its output into an LSTM felt like cheating at first but it actually makes a lot of sense. Training from scratch would have taken forever.

I also learned about data generators in Keras which was new to me. Since we can't load 8000 images into memory at once, the generator loads them in batches during training.

---

## Note

The `data/` folder and saved model are not in this repo because they are too large for GitHub. Download the dataset from Kaggle before running anything.
