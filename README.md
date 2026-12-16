# Backpropagation and ResNet-34 on CIFAR-10

I implemented the cross-entropy gradient by hand, checked it against PyTorch autograd and then built a residual network for image classification. This notebook is my first computer vision assignment for DSAI 544 at Boğaziçi University.

**[Open the notebook](DSAI544%20Assignment%201%20Ahmet%20Yusuf%20%C3%96zt%C3%BCrk.ipynb)** · [Dependencies](requirements.txt)

## What to look for

| Section | What I tested |
| --- | --- |
| Manual backpropagation | How closely the hand-derived gradients match the gradients PyTorch computes. |
| Custom autograd | How to implement both passes of cross-entropy in a `torch.autograd.Function`. |
| Numerical stability | How `torch.log_softmax` handles large logits in cross-entropy. The notebook includes a faulty implementation and checks for the corrected one. |
| ResNet-34 | How to build residual blocks, use skip connections and train a ten-class classifier on CIFAR-10. |

## Run the notebook

1. Create a Python environment with Jupyter. The [original package versions](requirements.txt) include CUDA 12.1 builds of PyTorch and torchvision. If your platform needs different builds, install a compatible pair and use the other entries as a reference.
2. Open the linked notebook and run the setup cells. Torchvision downloads CIFAR-10 to `./data` on first use.
3. For a short check, run through `check_grad_match` before starting the longer training loop. The ResNet section uses Adam and reduces the learning rate when validation loss stops improving.

[Next experiment · Vision Transformers and automatic labeling](https://github.com/Ahmet-Yusuf-Ozturk/Computer_Vision_2)
