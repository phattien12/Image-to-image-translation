<h1 align="center">🖼️ Image-to-Image Translation using Pix2Pix (cGAN)</h1>

<p align="center">
Transform edge maps into realistic images using <b>Conditional GAN (Pix2Pix)</b> with <b>U-Net Generator</b> and <b>PatchGAN Discriminator</b>.
</p>

<hr>

<h2>📌 1. Overview</h2>

<p>
This project implements <b>image-to-image translation</b> using the Pix2Pix framework.
The goal is to learn a mapping from an input image (edge map) to a target image (photo).
</p>

<p>
We use:
</p>

<ul>
<li>🧠 Generator: U-Net</li>
<li>🔍 Discriminator: PatchGAN</li>
<li>⚡ Training: Conditional GAN (cGAN)</li>
</ul>

<p>
Pix2Pix is a supervised GAN approach widely used in tasks such as:
</p>

<ul>
<li>Edge → Photo</li>
<li>Sketch → Image</li>
<li>Map → Satellite</li>
<li>Black & White → Color</li>
</ul>

<hr>

<h2>📂 2. Dataset</h2>

<p>
Dataset: <b>Edges2Shoes (Berkeley)</b>
</p>

<ul>
<li>Left side: Edge image (input)</li>
<li>Right side: Real shoe image (target)</li>
</ul>

<pre>
| Edge (Input) | Real Image (Target) |
</pre>

<p>
Each image is a concatenation of input and target.
</p>

<hr>

<h2>⚙️ 3. Data Pipeline</h2>

<ul>
<li>Load images from dataset</li>
<li>Split image into:
    <ul>
        <li>Input (edge)</li>
        <li>Target (photo)</li>
    </ul>
</li>
<li>Apply transformations:
    <ul>
        <li>Resize</li>
        <li>Normalize [-1, 1]</li>
        <li>Convert to tensor</li>
    </ul>
</li>
</ul>

<hr>

<h2>🧠 4. Model Architecture</h2>

<h3>4.1 Generator (U-Net)</h3>

<ul>
<li>Encoder: Downsampling blocks</li>
<li>Decoder: Upsampling blocks</li>
<li>Skip connections (preserve details)</li>
</ul>

<pre>
Input → Down → Bottleneck → Up → Output
         ↘ skip connections ↗
</pre>

<p>
Advantages:
</p>

<ul>
<li>Preserves spatial information</li>
<li>Sharp and detailed outputs</li>
</ul>

<hr>

<h3>4.2 Discriminator (PatchGAN)</h3>

<ul>
<li>Classifies image patches instead of full image</li>
<li>Focus on local texture realism</li>
</ul>

<pre>
Input + Target → PatchGAN → Real/Fake map
</pre>

<p>
Benefits:
</p>

<ul>
<li>Better high-frequency detail</li>
<li>More stable training</li>
</ul>

<hr>

<h2>⚡ 5. Training Strategy</h2>

<ul>
<li>Loss functions:
    <ul>
        <li>GAN Loss (BCE)</li>
        <li>L1 Loss (pixel-level)</li>
    </ul>
</li>
</ul>

<pre>
Loss_G = GAN Loss + 100 × L1 Loss
</pre>

<ul>
<li>Optimizer: Adam</li>
<li>Learning rate: 2e-4</li>
<li>Betas: (0.5, 0.999)</li>
</ul>

<p>
Why combine losses?
</p>

<ul>
<li>GAN Loss → realism</li>
<li>L1 Loss → structural similarity</li>
</ul>

<hr>

<h2>🚀 6. Training Setup</h2>

<ul>
<li>Device: GPU (CUDA)</li>
<li>Max steps: 20,000</li>
<li>Batch processing with DataLoader</li>
</ul>

<p>
Training stops early when reaching max steps.
</p>

<hr>

<h2>📊 7. Training Logs</h2>

<pre>
Step [3115/20000]: D=0.651, G=13.4
Step [6230/20000]: D=0.802, G=16.6
Step [12460/20000]: D=1.25, G=8.4
Step [18690/20000]: D=0.206, G=27.7
</pre>

<p>
Observations:
</p>

<ul>
<li>Generator loss fluctuates (normal in GAN)</li>
<li>Discriminator becomes stronger over time</li>
<li>Training is adversarial → not monotonic</li>
</ul>

<hr>

<h2>🖼️ 8. Results</h2>

<p>
Below is a sample output of the model:
</p>

<p align="center">
<img src="output.png" width="600"/>
</p>

<p align="center">
<i>From left to right: Input (Edge) → Generated Image → Ground Truth</i>
</p>

<p>
The model successfully reconstructs realistic shoe images from edge maps while preserving structure.
</p>

<hr>

<h2>🔍 9. Visualization Function</h2>

<pre>
show_result(input_img, fake_img, real_img)
</pre>

<p>
Displays:
</p>

<ul>
<li>Input edge image</li>
<li>Generated output</li>
<li>Ground truth image</li>
</ul>

<hr>

<h2>📈 10. Key Insights</h2>

<ul>
<li>✔ U-Net helps preserve spatial details</li>
<li>✔ PatchGAN improves texture realism</li>
<li>✔ L1 loss stabilizes training</li>
</ul>

<hr>

<h2>🚨 11. Limitations</h2>

<ul>
<li>Training GAN is unstable</li>
<li>Requires careful hyperparameter tuning</li>
<li>May produce blurry results in complex cases</li>
</ul>

<hr>

<h2>🚀 12. Future Improvements</h2>

<ul>
<li>Use Pix2PixHD for higher resolution</li>
<li>Replace with CycleGAN (unpaired data)</li>
<li>Add perceptual loss (VGG)</li>
<li>Use attention mechanisms</li>
</ul>

<hr>

<h2>🛠️ 13. Tech Stack</h2>

<ul>
<li>Python</li>
<li>PyTorch</li>
<li>Torchvision</li>
<li>Matplotlib</li>
</ul>

<hr>

<h2>📌 14. Key Takeaways</h2>

<ul>
<li>GANs can translate images between domains</li>
<li>Conditional GAN enables supervised mapping</li>
<li>Combining GAN + L1 loss improves quality</li>
</ul>

<hr>

<h2>👨‍💻 Author</h2>

<p>
Phat – A passionate researcher in <b>Computer Vision</b>, <b>Artificial Intelligence</b>, and <b>Multimodal Image Processing</b>.
</p>

<p align="center">
🔥 Exploring the power of GANs for visual transformation.
</p>