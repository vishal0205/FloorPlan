# FloorPlan CGAN

This project implements a Conditional Generative Adversarial Network (CGAN) for generating floorplan images based on text descriptions. The model uses a dataset of floorplan images paired with human-annotated tags to train a generator and discriminator, allowing for the creation of new floorplans conditioned on specific textual inputs.

## Features

- **Conditional Generation**: Generate floorplan images from descriptive text tags.
- **Evaluation Metrics**: Includes Frechet Inception Distance (FID) and Inception Score (IS) for assessing generated image quality.
- **Dataset Handling**: Custom dataset class for loading and preprocessing floorplan images and corresponding text tags.
- **Training and Inference**: Complete training loop with visualization of losses and accuracies, plus a function for generating images from text.

## Installation

1. Clone the repository:
   ```
   git clone https://github.com/yourusername/floorplan-cgan.git
   cd floorplan-cgan
   ```

2. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

3. Download and extract the dataset:
   - Obtain the ZIP file containing floorplan images and tags (e.g., `archive (2).zip`).
   - Update the paths in the notebook for `zip_file_path` and `extract_to_folder` to match your local setup.
   - Run the extraction code in the notebook to unzip the dataset.

## Usage

1. **Data Preparation**:
   - Ensure the dataset is extracted to the specified directories (`floorplan_image` and `human_annotated_tags`).

2. **Training**:
   - Open the `cgan.ipynb` notebook in Jupyter or VS Code.
   - Run the cells sequentially to train the CGAN model.
   - Monitor training progress, including losses, accuracies, FID, and IS scores.

3. **Inference**:
   - Use the `generate_image_from_text` function to create floorplan images from text descriptions.
   - Example text: "Balcony Room Located on North east corner with master Room on below , Total size of 11 Feet length and 3 Feet Width. ..."

4. **Visualization**:
   - The notebook includes plots for training losses, discriminator accuracies, FID, and IS scores.
   - Generated images are saved to the `output` directory.

## Requirements

- Python 3.7+
- PyTorch 1.7+
- CUDA-compatible GPU (recommended for training)

## Dependencies

See `requirements.txt` for a full list of Python packages.

## Model Architecture

- **Generator**: Transpose convolutional network that takes noise and text embeddings as input.
- **Discriminator**: Convolutional network that evaluates images and text conditions.
- **Text Embedding**: Simple hash-based embedding for text tags.

## Evaluation

- **FID (Frechet Inception Distance)**: Measures the distance between real and generated image distributions.
- **IS (Inception Score)**: Evaluates the quality and diversity of generated images.

## Contributing

Contributions are welcome! Please open an issue or submit a pull request.
