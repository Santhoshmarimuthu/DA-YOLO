DA-YOLO: Depth-Aware YOLO for Autonomous Driving

A depth-aware object detection framework that enhances YOLO by integrating monocular depth cues (MiDaS) using an attention-based late feature fusion strategy. The model is designed to improve detection performance in occluded and dense traffic environments while maintaining real-time efficiency.

Overview

Traditional YOLO-based detectors provide strong real-time performance but lack geometric depth understanding in complex scenes. This limitation affects detection accuracy in scenarios involving occlusion, object overlap, and cluttered traffic.

DA-YOLO addresses this by incorporating depth information from a monocular depth estimation model (MiDaS) and fusing it at the detection head using an attention-based mechanism. This approach enhances localization and robustness without affecting inference speed.
