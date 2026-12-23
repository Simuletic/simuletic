# Simuletic

Synthetic CCTV datasets and evaluation tools for computer vision. Choose a file format below, inspect a sample and test on cameras outside the training set.

[Browse all datasets](https://simuletic.com/datasets?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=overview) · [Request video specifications and a quote](https://simuletic.com/datasets/video?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=video) · [Describe a custom camera view](https://simuletic.com/custom-data?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=custom)

## Three ways to start

| Goal | Reproducible example |
| --- | --- |
| Split video without sharing clips | [Shoplifting notebook](https://github.com/Simuletic/simuletic-vision/blob/main/examples/retail-split-audit.ipynb) and [Python script](https://github.com/Simuletic/simuletic-vision/blob/main/examples/retail_split.py) using [eight Kaggle clips](https://www.kaggle.com/datasets/simuletic/cctv-shoplifting-detection-dataset-yolo-and-vlm) |
| Evaluate a fall alarm | [D-FINE Nano and Small](https://github.com/Simuletic/fall-detector) on two staged, real-footage tests |
| Estimate alert workload | [False alarms per camera-hour calculator](https://simuletic.com/tools/false-alarms-per-camera-hour?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=calculator) |

## Free dataset samples on GitHub

These five repositories include YOLO and COCO annotations. Check each sample licence before use.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/Simuletic/cctv-weapon-dataset"><img src="assets/preview_weapon.jpg" alt="Synthetic CCTV image, woman holding a handgun in a convenience store, YOLO boxes shown" width="100%"></a><br>
<b><a href="https://github.com/Simuletic/cctv-weapon-dataset">CCTV Weapon Detection</a></b><br>
<sub>person, handgun, rifle, shotgun, sniper_rifle</sub><br>
<a href="https://simuletic.com/datasets/cctv-weapon-detection-dataset?utm_source=github&utm_medium=profile&utm_campaign=profile">Full 1K dataset</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/Simuletic/cctv-knife-detection-dataset"><img src="assets/preview_knife.jpg" alt="Synthetic CCTV image, man holding a knife in an office lobby, YOLO boxes shown" width="100%"></a><br>
<b><a href="https://github.com/Simuletic/cctv-knife-detection-dataset">CCTV Knife Detection</a></b><br>
<sub>person, knife</sub><br>
<a href="https://simuletic.com/datasets/cctv-knife-detection-dataset?utm_source=github&utm_medium=profile&utm_campaign=profile">Full 1K dataset</a>
</td>
<td width="33%" valign="top">
<a href="https://github.com/Simuletic/cctv-fall-detection-dataset"><img src="assets/preview_fall.jpg" alt="Synthetic CCTV image, man fallen in a warehouse aisle with a walking stick beside him, YOLO box shown" width="100%"></a><br>
<b><a href="https://github.com/Simuletic/cctv-fall-detection-dataset">CCTV Fall Detection</a></b><br>
<sub>person, fallen_person</sub><br>
<a href="https://simuletic.com/datasets/cctv-fall-incident-detection-dataset?utm_source=github&utm_medium=profile&utm_campaign=profile">Full 1K dataset</a>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="https://github.com/Simuletic/cctv-ppe-compliance-detection-dataset"><img src="assets/preview_ppe.jpg" alt="Synthetic CCTV image of a construction worker holding a hard hat instead of wearing it, YOLO boxes shown" width="100%"></a><br>
<b><a href="https://github.com/Simuletic/cctv-ppe-compliance-detection-dataset">CCTV PPE Compliance Detection</a></b><br>
<sub>hard hat, hi-vis vest and gloves: worn, worn wrong or missing (9 classes)</sub><br>
<a href="https://simuletic.com/datasets/cctv-ppe-compliance-detection-dataset?utm_source=github&utm_medium=profile&utm_campaign=profile">Full 1K dataset</a>
</td>
</tr>
</table>

[Airport luggage](https://github.com/Simuletic/airport-cctv-unattended-luggage-dataset) includes 200 images with attended and unattended bags. The [fight detection guide](https://github.com/Simuletic/cctv-aggressive-poses-fight-detection-dataset) shows how to inspect 103 images hosted on Kaggle and Hugging Face.

The full datasets have separate terms. Sign in for standard image prices. Ask for the clip inventory and permitted uses by email for video.

## Find the right release

| Task | Where to start |
| --- | --- |
| Fall detection | [60 images with boxes](https://github.com/Simuletic/cctv-fall-detection-dataset) or [111 images with pose keypoints](https://huggingface.co/datasets/Simuletic/CCTV_Incident_Dataset_Fall_Lying_Down_Detection) |
| Smoke and fire | [Close-range CCTV](https://huggingface.co/datasets/Simuletic/CCTV-Smoke-Fire-Emergency-Detection-Dataset) or [distant wildfire plumes](https://huggingface.co/datasets/Simuletic/Long_Distance_Wildfire_Smoke_Detection_Dataset) |
| Safety | [PPE worn incorrectly or missing](https://huggingface.co/datasets/Simuletic/cctv-ppe-compliance-detection-dataset) and [unattended baggage](https://huggingface.co/datasets/Simuletic/airport-cctv-unattended-luggage-dataset) |
| Driver monitoring | [168 in-cabin frames on Kaggle](https://www.kaggle.com/datasets/simuletic/driver-drowsiness-detection-monitoring-dataset) |
| Retail behaviour | [Shoplifting and ordinary shopping](https://www.kaggle.com/datasets/simuletic/cctv-shoplifting-detection-dataset-yolo-and-vlm) |
| Vision and language | [Visual grounding](https://huggingface.co/datasets/Simuletic/Surveillance-VLM-Weapon-Knife-Detection-Dataset) and [pedestrian attributes](https://huggingface.co/datasets/Simuletic/CCTV-Pedestrian-1K-Person-Attribute-Dataset) |

[Hugging Face collection](https://huggingface.co/collections/Simuletic/synthetic-cctv-and-security-datasets-free-samples-6ae1f208e6dd01e15ef22a2d) · [Kaggle datasets](https://www.kaggle.com/simuletic) · [Simuletic Vision toolkit](https://github.com/Simuletic/simuletic-vision)

## Evaluation

On CAUCAFall, Nano detected 95.6% of lying frames at a 1% frame false-positive rate across three training seeds. This result measures frames on that test set. See [the evaluation protocol and limits](https://simuletic.com/models/fall-detection-model?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=evidence) before estimating performance on your own cameras.

For a separate assessment, see [the false-positive stress test](https://simuletic.com/stress-test?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=stress_test).

## Contact

contact@simuletic.com · [simuletic.com/contact](https://simuletic.com/contact?utm_source=github&utm_medium=profile&utm_campaign=profile)
