# Task 5: Image Similarity Search

## Problem

Given a photo of a snack, find the 5 most similar images in a catalogue.

## Data

[Snacks dataset](https://huggingface.co/datasets/Matthijs/snacks): 20 classes,
with 4838 train, 955 validation and 952 test images. Images are not included
here. Extract `images.zip` into this folder to run the notebook.

## Approach

- Baseline: colour histograms
- Pretrained embeddings: ResNet-50 and EfficientNet-B0
- Cosine similarity, top 5 matches
- Model chosen on validation, evaluated on test with Precision@5
- Per-class results, sample matches and failures

## Results

See the results table and `results/sample_queries.png`.

## Image credits

Authors and licenses are in `credits.csv`. Those for the displayed images are in
`results/shown_image_credits.csv`.

## Limitations

The models are not fine-tuned, backgrounds can affect matches, and the dataset
has only 20 classes.

## Libraries

PyTorch, torchvision, Pillow, pandas, NumPy, matplotlib, truststore
