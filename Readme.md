Abstact: Early and accurate detection of skin cancer, particularly malignant melanoma
is critical for improving patient survival rates. Automated skin lesion segmenta-
tion using deep learning has become an important component of computer-aided
diagnosis systems for dermoscopic image analysis. In this study, we perform a
comparative evaluation of six deep learning architectures for skin lesion segmen-
tation including U-Net, Attention U-Net, SegNet, Fully Convolutional Network
(FCN), Trans UNet and Swin U-Net. The models are trained and evaluated on
the HAM10000 dermoscopic image dataset using standard segmentation met-
rics such as Dice Similarity Coefficient, Intersection over Union (IoU), Accuracy,
Precision and Recall. In addition, the influence of key hyperparameters includ-
ing optimizer selection and learning rate is analyzed to examine their impact on
model performance. Experimental results show that the Transformer-based Swin
U-Net achieves the best segmentation performance scoring a Dice score of 0.9483
and an IoU of 0.9067 outperforming both hybrid and traditional CNN-based
architectures. The findings demonstrate that hierarchical Transformer architec-
tures are highly effective in capturing both global contextual information and
fine-grained lesion boundaries, making them promising candidates for accurate
skin lesion segmentation in computer-aided diagnostic systems.


Dataset: The HAM10000 dataset is a large and reliable benchmark resource for medical image analysis, specifically focused on pigmented skin lesions. It comprises 10,015 dermoscopic images spanning seven diagnostic categories, including melanoma, melanocytic nevi, basal cell carcinoma, actinic keratoses, benign keratosis-like lesions, vascular abnormalities, and dermatofibroma. Each image is paired with binary segmentation masks, where lesions are marked as 1 and the background as 0, enabling precise lesion segmentation tasks. The ground truth masks were generated through expert annotation, verified by histopathological examination, and cross-checked by dermatologists, ensuring high reliability. The images vary in resolution between 600 × 450 and 1024 × 768 pixels, standardized to approximately 300 dpi for clinical-grade clarity after resizing. Dermoscopic images are stored in JPEG format, while the corresponding binary masks are provided in PNG format. Curated from multiple clinical sites and validated by dermatologists, the dataset has become a widely used standard for benchmarking automated classification and segmentation methods in dermatology research.
Url: https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000

Models include:
1. UNet
2. AttentionUNet
3. TransUNet
4. SwinUNet
5. FCN
6. SegNet