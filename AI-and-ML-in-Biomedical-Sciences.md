In today’s era of rapid technological advancement, the integration of artificial intelligence (AI) into biomedical sciences has opened up a plethora of possibilities. As part of my training and workshop **“AI and ML in Biomedical Sciences: A Workshop for iBest 2024, Part 2: Neural Networks, Computer Vision, and NLP with a Focus on Biomedical Applications,”** I had the opportunity to dive deep into the world of computer vision. This guide documents one of the exciting projects I worked on: implementing object detection using **Faster R-CNN**.

## Understanding Faster R-CNN

**Faster R-CNN (Region-based Convolutional Neural Network)** is a state-of-the-art method for object detection. It not only identifies objects in an image but also provides precise bounding boxes and confidence scores for its predictions. Trained on datasets like **COCO**, it is capable of recognizing a wide variety of objects, from everyday items to complex entities.

In biomedical applications, Faster R-CNN is widely used to:
- Detect and classify cells, tissues, and anomalies in medical imaging.
- Analyze radiology images such as X-rays and MRIs.
- Automate tedious tasks like cell counting or tracking changes in clinical trials.

The goal of this project was to:
1. Understand Faster R-CNN and its applications.
2. Learn how to preprocess images and perform object detection.
3. Explore real-world applications, including its relevance in biomedical imaging.

This hands-on project allowed me to solidify my understanding of object detection algorithms while exploring their potential use in biomedical research.

---

## Step-by-Step 
### 1. Environment Setup
To ensure smooth execution, I created a Python virtual environment and installed the necessary libraries, including PyTorch and torchvision. This isolated environment helped manage dependencies and avoid conflicts.

**Key Libraries**:
- **torch**: For loading the Faster R-CNN model.
- **torchvision**: To access pre-trained models and data transformations.
- **PIL (Pillow)**: For image processing and manipulation.
- **matplotlib**: To visualize results.

---

### 2. Loading the Model
Faster R-CNN is available as a pre-trained model in the torchvision library. By setting it to evaluation mode, we ensure it doesn’t perform gradient updates, optimizing inference time.

### 3. Preprocessing Images
Images must be converted into tensors before being fed into the model. I used the transforms module to normalize and convert images into the required format.

### 4. Detecting Objects
The model returns predictions for bounding boxes, labels, and confidence scores. I filtered the results to display only those above a certain threshold (e.g., 50% confidence).

### 5. Visualizing Results
Using the PIL library, I annotated the image with bounding boxes and labels. Matplotlib was used to display the final result. This project provided valuable insights into:

* **Pre-trained models:** Leveraging pre-trained networks like Faster R-CNN for object detection.
* **Thresholding:** Filtering predictions based on confidence scores ensures high-quality outputs.
* **Biomedical Applications:** Techniques like these can be adapted to analyze radiology images, detect cell anomalies, and much more.

In biomedical imaging, object detection is a cornerstone technology. Faster R-CNN can:

* Detect cells, tissues, and anomalies in medical images.
* Assist in disease diagnosis by identifying patterns or features in X-rays and MRIs.
* Aid researchers in automating tedious processes like cell counting or tracking changes in clinical trials.

This project was a fascinating exploration into the potential of AI for solving real-world problems. As part of the iBest 2024 workshop, it highlighted how machine learning and computer vision are transforming the biomedical field. With tools like Faster R-CNN, we are one step closer to developing systems that can revolutionize healthcare and improve patient outcomes. If you’re interested in learning more about the workshop or the code, feel free to reach out or explore the project repository!

import torch
from torchvision import models, transforms
from PIL import Image, ImageDraw
import matplotlib.pyplot as plt

# Function to load the pre-trained Faster R-CNN model
def load_model():
    model = models.detection.fasterrcnn_resnet50_fpn(pretrained=True)
    model.eval()  # Set the model to evaluation mode
    return model

# Function to load and preprocess the image
def preprocess_image(image_path):
    transform = transforms.Compose([
        transforms.ToTensor()
    ])
    image = Image.open(image_path).convert("RGB")
    return transform(image), image

# Function to perform object detection
def detect_objects(model, image_tensor, threshold=0.5):
    with torch.no_grad():
        predictions = model([image_tensor])
    
    # Filter predictions by threshold
    boxes = predictions[0]['boxes']
    labels = predictions[0]['labels']
    scores = predictions[0]['scores']
    
    filtered_boxes = []
    filtered_labels = []
    filtered_scores = []
    
    for box, label, score in zip(boxes, labels, scores):
        if score >= threshold:
            filtered_boxes.append(box)
            filtered_labels.append(label)
            filtered_scores.append(score)

    return filtered_boxes, filtered_labels, filtered_scores

# Function to visualize results
def visualize_results(image, boxes, labels, scores, label_map):
    draw = ImageDraw.Draw(image)

    for box, label, score in zip(boxes, labels, scores):
        box = box.tolist()
        box = [int(coord) for coord in box]
        label_name = label_map[label.item()]
        draw.rectangle(box, outline="red", width=3)
        draw.text((box[0], box[1]), f"{label_name}: {score:.2f}", fill="red")

    plt.figure(figsize=(10, 10))
    plt.imshow(image)
    plt.axis("off")
    plt.show()

# Main function
def main(image_path):
    # Load COCO labels
    COCO_INSTANCE_CATEGORY_NAMES = [
        '__background__', 'person', 'bicycle', 'car', 'motorcycle', 'airplane', 'bus', 'train', 'truck',
        'boat', 'traffic light', 'fire hydrant', 'N/A', 'stop sign', 'parking meter', 'bench', 'bird',
        'cat', 'dog', 'horse', 'sheep', 'cow', 'elephant', 'bear', 'zebra', 'giraffe', 'N/A', 'backpack',
        'umbrella', 'N/A', 'N/A', 'handbag', 'tie', 'suitcase', 'frisbee', 'skis', 'snowboard', 'sports ball',
        'kite', 'baseball bat', 'baseball glove', 'skateboard', 'surfboard', 'tennis racket', 'bottle',
        'N/A', 'wine glass', 'cup', 'fork', 'knife', 'spoon', 'bowl', 'banana', 'apple', 'sandwich', 'orange',
        'broccoli', 'carrot', 'hot dog', 'pizza', 'donut', 'cake', 'chair', 'couch', 'potted plant', 'bed',
        'N/A', 'dining table', 'N/A', 'N/A', 'toilet', 'N/A', 'tv', 'laptop', 'mouse', 'remote', 'keyboard',
        'cell phone', 'microwave', 'oven', 'toaster', 'sink', 'refrigerator', 'N/A', 'book', 'clock',
        'vase', 'scissors', 'teddy bear', 'hair drier', 'toothbrush'
    ]

    # Load model
    model = load_model()

    # Preprocess image
    image_tensor, original_image = preprocess_image(image_path)

    # Perform object detection
    boxes, labels, scores = detect_objects(model, image_tensor)

    # Visualize results
    visualize_results(original_image, boxes, labels, scores, COCO_INSTANCE_CATEGORY_NAMES)

# Run the project
if __name__ == "__main__":
    image_path = r"C:\Users\Nambilix\Desktop\AI\Computer Vision\venv\Scripts\fruit.jpg"  # Update this path
    main(image_path)

