## DenseNet (ImageNet)

- **Optimizer**: Adam  
- **Batch Size**: 256 (distributed over 4 GPUs, each with 64)  
- **Epochs**: 90  
- **Learning Rate**: Initial: 1×10⁻³, Cosine annealing with linear warm-up (5 epochs)  
- **Scaling Factor (γ)**: s/d, where s = 100  
- **Temperature Parameter (T)**: log₁₀T = -3  
- **Gradient Clipping**: Adaptive Gradient Clipping (AGC)  
- **Data Augmentation**: 
  - Random cropping  
  - Resizing to 224  
  - Horizontal flipping (p = 0.5)  
  - MixUp (α = 0.2)  
  - CutMix (α = 1.0)  
  - Repeated Augmentations (4 repetitions)  
  - Random Erasing (p = 0.1)  
  - TrivialAugment  

## ResNet (ImageNet)

- **Optimizer**: Adam  
- **Batch Size**: 256 (distributed over 4 GPUs, each with 64)  
- **Epochs**: 90  
- **Learning Rate**: Initial: 1×10⁻³, Cosine annealing with linear warm-up (5 epochs)  
- **Scaling Factor (γ)**: s/d, where s = 100  
- **Temperature Parameter (T)**: log₁₀T = 1  
- **Gradient Clipping**: Adaptive Gradient Clipping (AGC)  
- **Data Augmentation**: 
  - Random cropping  
  - Resizing to 224  
  - Horizontal flipping (p = 0.5)  
  - MixUp (α = 0.2)  
  - CutMix (α = 1.0)  
  - Repeated Augmentations (4 repetitions)  
  - Random Erasing (p = 0.1)  
  - TrivialAugment  

## InceptionNet (ImageNet)

- **Optimizer**: Adam  
- **Batch Size**: 256 (distributed over 4 GPUs, each with 64)  
- **Epochs**: 90  
- **Learning Rate**: Initial: 1×10⁻³, Cosine annealing with linear warm-up (5 epochs)  
- **Scaling Factor (γ)**: s/d, where s = 200  
- **Temperature Parameter (T)**: log₁₀T = 0  
- **Data Augmentation**: 
  - RandAugment (n=2, m=9)  
  - Image size: s=299  

## VGG (ImageNet)

- **Optimizer**: Adam  
- **Batch Size**: 256 (distributed over 4 GPUs, each with 64)  
- **Epochs**: 90  
- **Learning Rate**: Initial: 1×10⁻³, Cosine annealing with linear warm-up (5 epochs)  
- **Scaling Factor (γ)**: s/d, where s = 1000  
- **Temperature Parameter (T)**: log₁₀T = -1  
- **Data Augmentation**: 
  - RandAugment (n=2, m=9)  
  - Image size: s=224  

## ResNeXt (ImageNet)

- **Optimizer**: Adam  
- **Batch Size**: 256 for 90 epochs, 1024 for 100 epochs (distributed over 8 GPUs)  
- **Learning Rate**: Initial: 1×10⁻³, Cosine annealing with linear warm-up (5 epochs)  
- **Gradient Clipping**: Adaptive Gradient Clipping (AGC)  
- **Data Augmentation**: 
  - Random cropping  
  - Resizing to 224  
  - Horizontal flipping (p = 0.5)  
  - MixUp (α = 0.2)  
  - CutMix (α = 1.0)  
  - Repeated Augmentations (4 repetitions)  
  - Random Erasing (p = 0.1)  
  - TrivialAugment  

## ConvNeXt-{Tiny, Base}, DenseNet121, ResNet{50, 152} (ImageNet)

- **Optimizer**: Adam  
- **Batch Size**: 1024 for 600 epochs (distributed over 8 GPUs)  
- **Learning Rate**: Initial: 1×10⁻³, Cosine annealing with linear warm-up (5 epochs)  
- **Gradient Clipping**: Adaptive Gradient Clipping (AGC)  
- **Weight Updates & EMA**: Exponential Moving Average (EMA) with decay 0.99998, updated every 32 steps  
- **Data Augmentation**: 
  - Random cropping  
  - Resizing to 176  
  - Horizontal flipping (p = 0.5)  
  - MixUp (α = 0.2)  
  - CutMix (α = 1.0)  
  - Repeated Augmentations (4 repetitions)  
  - Random Erasing (p = 0.1)  
  - TrivialAugment  

## ViTs (ImageNet)

- **Optimizer**: Adam (instead of AdamW, no weight decay needed)  
- **Batch Size**: 1024 (except larger ViTs: 512 due to memory constraints)  
- **Epochs**: 90  
- **Learning Rate**: Initial: 1×10⁻³, Cosine annealing with linear warm-up (5 epochs, 50,000 steps for large ViTs)  
- **Gradient Clipping**: Adaptive Gradient Clipping (AGC)  
- **Data Augmentation**: 
  - Random cropping  
  - Resizing to 224  
  - Horizontal flipping (p = 0.5)  
  - MixUp (α = 0.2)  
  - CutMix (α = 1.0)  
  - Repeated Augmentations (4 repetitions)  
  - Random Erasing (p = 0.1)  
  - TrivialAugment  