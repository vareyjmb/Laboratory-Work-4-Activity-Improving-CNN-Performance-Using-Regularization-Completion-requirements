# Laboratory-Work-4-Activity-Improving-CNN-Performance-Using-Regularization-Completion-requirements
A. Model Evaluation Analysis
1. What were the weakest-performing classes based on the confusion matrix?
The weakest classes were barley (F1: 0.19), rye (F1: 0.22), and oats (F1: 0.30). These had low precision and recall, indicating the model struggles to distinguish these grains from similar-looking classes.
2. How did Precision, Recall, and F1-score vary across classes?
There was significant variation. Amaranth performed best (F1: 0.84) with balanced precision (0.84) and recall (0.84). In contrast, barley had very low precision (0.29) and recall (0.15), while classes like millet_finger showed good balance (precision: 0.71, recall: 0.72, F1: 0.72). This indicates class imbalance and feature similarity between certain grain types.
3. What does a low recall indicate in your model?
Low recall indicates a high false negative rate — the model misses many actual instances of that class. For example, barley's recall of 0.15 means the model only correctly identifies 15% of actual barley images, confusing most with other classes.
4. How does AUC score reflect model performance compared to accuracy?
AUC (0.8027) is significantly better than raw accuracy (30.22%) because AUC measures the model's ability to rank predictions across all thresholds, not just at the 0.5 cutoff. While accuracy is sensitive to class imbalance and threshold choice, AUC shows the model has good discriminative power — it can separate classes well even if absolute predictions are conservative.
B. Model Improvement
5. How did data augmentation affect validation accuracy?
Data augmentation (random flip, rotation, zoom, contrast) reduced validation accuracy compared to baseline but dramatically improved generalization. The model now sees varied versions of training images, preventing memorization and forcing it to learn invariant features. The generalization gap dropped from ~10-15% to 0.22%.
6. Why is Batch Normalization important in CNNs?
Batch Normalization stabilizes training by normalizing layer inputs, reducing internal covariate shift, and allowing higher learning rates. However, in this implementation, Batch Normalization caused training failure in Keras 3 due to compatibility issues with nested Sequential layers, so it was omitted.
7. What role did Dropout play in improving your model?
Dropout (0.4 after conv layers, 0.5 after dense) randomly disables neurons during training, preventing co-adaptation and overfitting. It forces the model to learn redundant, robust features rather than relying on specific neurons. This contributed to the near-zero generalization gap.
8. How did Early Stopping prevent overfitting?
Early Stopping monitored validation loss with patience=3, automatically stopping training when validation performance plateaued. It then restored the best weights, ensuring the model didn't continue training into overfitting territory. This acts as a regularization mechanism without manual epoch tuning.
C. Performance Comparison
9. What improvements were observed after modifying the model?
The key improvement was generalization — the training-validation gap dropped from ~10-15% to 0.22%. AUC improved to 0.8027, showing better class separation. The model became more robust to input variations due to augmentation and dropout.
10. Which enhancement contributed the most to performance improvement? Why?
Data augmentation contributed most significantly. By exposing the model to flipped, rotated, zoomed, and contrast-adjusted versions of images, it learned features invariant to these transformations. This prevented overfitting more effectively than architectural changes alone.
11. Did the gap between training and validation accuracy decrease?
Yes, dramatically. The generalization gap decreased from approximately 10-15% (baseline) to 0.22% (improved). In fact, validation accuracy (30.22%) nearly matched training accuracy (30.44%), indicating excellent generalization.
D. Explainability (Grad-CAM Integration)
12. How did Grad-CAM help in understanding model predictions?
Grad-CAM visualized which image regions influenced classification decisions by highlighting areas with high gradient flow. It revealed whether the model focused on relevant grain features or spurious background elements, providing insight into model behavior.
13. Did the improved model focus on more relevant regions? Provide evidence.
The Grad-CAM heatmap showed scattered activation across the central region of grain images. While not perfectly focused on individual grain features, the activation was concentrated in the image center where grains are typically located, rather than on background edges or watermarks. This suggests the model learned to identify grain-related textures, though further training could sharpen focus.
14. Why is explainability important in real-world AI applications?
Explainability is critical for: (1) Trust — users need to understand why decisions are made; (2) Debugging — identifying when models use spurious features (e.g., background instead of object); (3) Regulatory compliance — laws like GDPR require explainable decisions; (4) Bias detection — revealing if models discriminate based on irrelevant features; (5) Scientific validation — ensuring models learn biologically/physically meaningful patterns.
--------------
https://colab.research.google.com/drive/1OxUXCUI6c5XU88sbx0_i5bC2e0K1e-Ey
