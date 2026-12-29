# Alexander Mittet, in seven numbers

I can use the new AI tools, but I learned to program the old way. So here is my work as numbers I can explain, including the bad one.

### `0.6 to 0.7`
How well doctors agree (Cohen's kappa) when they grade ulcerative colitis from endoscopy images. If the experts disagree, the labels are noisy. That problem became my [bachelor's thesis](https://github.com/alexandermittet/bachelors-thesis).

### `370,000`
Endoscopy frames without a single label. I pre-trained Vision Transformers on them as Masked Autoencoders, so that the scarce labelled images only had to do the last part of the job.

### `+12`
F1 points gained on average over the supervised baseline of 54. The best run gained 16. Fine-tuned large ImageNet models still did better, and the README says so.

### `15%`
Share of socioeconomic labels I corrupted on purpose in my MSc thesis on fairness in depression detection. AUROC did not notice. Only calibration and representation metrics did, and only when gender and socioeconomic status were read together. The lesson: a good overall score can hide who the model fails.

### `11 fps`
Speed of our first traffic counter, with flickering IDs. We threw the tracker out, moved to YOLOv8 with ByteTrack, and took it to a real Copenhagen bridge. [TrafficPulse](https://github.com/alexandermittet/TrafficPulse), built with Marcus Rasmussen.

### `-0.06`
The bad one. R² for the variance parameter in [a Gaussian tree model of gene evolution](https://github.com/alexandermittet/ModComp), written from scratch in a group of four. Slightly worse than guessing the mean. The other two parameters landed above 0.99.

### `3`
Products I built and keep running: [Catscribe](https://catscribe.admitted.dk) turns audio into text and deletes the audio right after, [Catlog](https://catlog.admitted.dk) takes meeting notes live, and [SpecSeek](https://specseek.admitted.dk) searches datacenter hardware by meaning.

---

**Now:** finishing an MSc in Computer Science (Machine Learning & Data Science) at the University of Copenhagen, done February 2027. Teaching assistant there since 2023. Based in Copenhagen.

**Looking for:** machine learning work that does some good, preferably in health, climate or nature.

**Daily tools:** Python, PyTorch, scikit-learn, XGBoost, FastAPI, Docker, Next.js.

[admitted.dk](https://admitted.dk) · [LinkedIn](https://linkedin.com/in/alexandermittet)
