Data
Breast Ultrasound Image (BUSI) Dataset sourced from Kaggle is a collection of breast ultrasound images of women in ages between 25 and 75 years old. The dataset consists of 780 images from 600 subjects with an average image size of 500*500 pixels in PNG format. The images are categorized into three classes, normal, benign, and malignant.

Approach towards image classification focusing on limiting false negatives in malignant class
A Triplet network was trained to group images from same class margin closer and separate those from dissimilar classes further apart and utilise this learning for classification. The triplet trained base network was fine-tuned with a classifier.

Preprocessing
Resizing, conversion to grey scale, over sampling, data augmentation

Classifier training Strategy
The triplet network was trained with 2000 triplets from the training set generated from resized, grey scaled, resampled images to ensure the same proportion of triplets from each class were generated. Validation included 300 triplets from the test set generated in batches of 64. The network was trained with optimiser Adam, for 200 epochs. Once satisfactory increase in validation accuracy and notable decrease in validation loss was observed the trained base network was merged with a classification output. Last 6 layers of the base network were set as trainable with optimiser Adam at learning rate 0.001. Classifier was fine tuned for 40 epochs with batch size of 32 and validation split of 0.2. Model performance was evaluated on unseen test set.

Model performance
Accuracy: 0.77, Sensitivity: 0.9, Specificity: 0.82, F1 score(macro): 0.73
