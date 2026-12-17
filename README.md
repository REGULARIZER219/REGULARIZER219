### Hi, I'm Ashish

I work on applied machine learning and optimization, mostly for transport and mobility problems. I'm currently doing my M.Tech at the Indian Institute of Science (IISc), Bangalore, where my thesis looks at metro last-mile connectivity and feeder networks.

Most of my recent work falls into three areas:

- Optimization and operations research: LP/MIP models, vehicle routing, and how well LLMs handle optimization tasks
- Computer vision on edge hardware: detection and tracking models quantized to run on a Raspberry Pi
- Applied ML on large, noisy datasets: entity resolution, graph models and tabular ML

#### Projects

- [**LLM-Optimization-Benchmark**](https://github.com/REGULARIZER219/LLM-Optimization-Benchmark). This project tests whether an LLM (Qwen3-8B) can solve LP and TSP problems stated in plain English, comparing it with exact solvers. Letting the LLM write a PuLP model for a solver worked reliably. Asking it to find the answer directly did not.
- [**Edge AI Traffic Analytics**](https://github.com/Prince-IISc-CalUniv/Edge-AI-Traffic-Analytics-and-violation-Detection). A team project to detect helmet and triple-riding violations, track vehicles and spot potholes on a Raspberry Pi 5, using YOLOv8/v11 and ByteTrack (up to 0.82 mAP50). I built the helmet and triple-riding pipeline, which covers model training, the logic that matches riders to bikes, and NCNN FP16 compression from 6.2 MB to 3.2 MB.
- **Amazon ML Challenge 2026.** Our team of four finished in the top 50 of 32,000+ teams, resolving 7.6M business records. I worked on the part that generalized to unseen French data, which raised our score from 0.9868 to 0.9910.
- [**IASP_Project**](https://github.com/REGULARIZER219/IASP_Project). A C++ tool that plans an exam study sequence as a prerequisite-constrained knapsack problem. It compares greedy, DP, FPTAS and brute-force approaches.
- [**NY_Ride_Sharing**](https://github.com/REGULARIZER219/NY_Ride_Sharing). An analysis of trip data to estimate how much ride sharing improves efficiency.
- **Ride-pooling with Namma Yatri.** Pooling algorithms tested on 1.66M real rides, using H3 spatial indexing.

#### Tools I use

Python, C/C++, SQL · PyTorch, scikit-learn, LightGBM, Hugging Face · OpenCV, YOLO · PuLP, SciPy · ONNX, NCNN · QGIS, Git, Linux, Docker
