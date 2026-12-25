# Simuletic

Synthetic CCTV datasets and evaluation tools for computer vision. Choose a file format below, inspect a sample and test on cameras outside the training set.

[Browse all datasets](https://simuletic.com/datasets?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=overview) · [Request video specifications and a quote](https://simuletic.com/datasets/video?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=video) · [Describe a custom camera view](https://simuletic.com/custom-data?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=custom)

## Four ways to start

| Goal | Reproducible example |
| --- | --- |
| Split video without sharing clips | [Shoplifting notebook](https://github.com/Simuletic/simuletic-vision/blob/main/examples/retail-split-audit.ipynb) and [Python script](https://github.com/Simuletic/simuletic-vision/blob/main/examples/retail_split.py) using [eight Kaggle clips](https://www.kaggle.com/datasets/simuletic/cctv-shoplifting-detection-dataset-yolo-and-vlm) |
| [Check how workers wear hard hats and safety vests](https://simuletic.com/models/ppe-detection-model?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=ppe_model) | [PPE Community](https://github.com/Simuletic/ppe-detector) and the [Kaggle evaluation notebook](https://www.kaggle.com/code/simuletic/ppe-detection-on-cctv-hard-hats-safety-vests) |
| [Evaluate a fall alarm](https://simuletic.com/models/fall-detection-model?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=fall_model) | [D-FINE Nano and Small](https://github.com/Simuletic/fall-detector) on two staged, real-footage tests |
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

| Dataset details on Simuletic | Public samples |
| --- | --- |
| [CCTV falls and incidents](https://simuletic.com/datasets/cctv-fall-incident-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [60 images with boxes on GitHub](https://github.com/Simuletic/cctv-fall-detection-dataset) · 111 pose images on [Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-incident-dataset-fall-and-lying-down-detection) or [Hugging Face](https://huggingface.co/datasets/Simuletic/CCTV_Incident_Dataset_Fall_Lying_Down_Detection) |
| [PPE compliance](https://simuletic.com/datasets/cctv-ppe-compliance-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [GitHub (200 images)](https://github.com/Simuletic/cctv-ppe-compliance-detection-dataset) · [Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-ppe-compliance-detection-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/cctv-ppe-compliance-detection-dataset) |
| [Unattended luggage](https://simuletic.com/datasets/airport-cctv-unattended-luggage-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [GitHub (200 images)](https://github.com/Simuletic/airport-cctv-unattended-luggage-dataset) · [Kaggle](https://www.kaggle.com/datasets/simuletic/airport-cctv-unattended-luggage-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/airport-cctv-unattended-luggage-dataset) |
| [CCTV weapon detection](https://simuletic.com/datasets/cctv-weapon-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [GitHub (60 images)](https://github.com/Simuletic/cctv-weapon-dataset) · [Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-weapon-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/cctv-weapon-dataset) |
| [Knife detection](https://simuletic.com/datasets/cctv-knife-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [GitHub (60 images)](https://github.com/Simuletic/cctv-knife-detection-dataset) · [Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-knife-detection-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/cctv-knife-detection-dataset) |
| [Fight and aggressive poses](https://simuletic.com/datasets/cctv-aggressive-pose-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-aggressive-poses-and-fight-detection-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/CCTV_Aggressive_Poses_Fight_Detection_Dataset) |
| [Driver drowsiness](https://simuletic.com/datasets/driver-drowsiness-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [168 in-cabin frames on Kaggle](https://www.kaggle.com/datasets/simuletic/driver-drowsiness-detection-monitoring-dataset) |
| [Retail shoplifting](https://simuletic.com/datasets/cctv-shoplifting-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Video clips on Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-shoplifting-detection-dataset-yolo-and-vlm) · [Parquet files on Hugging Face](https://huggingface.co/datasets/Simuletic/retail-cctv-shoplifting-paired-video-poses) |
| [CCTV smoke and fire](https://simuletic.com/datasets/cctv-smoke-fire-emergency-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-smoke-and-fire-emergency-detection-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/CCTV-Smoke-Fire-Emergency-Detection-Dataset) |
| [Distant wildfire smoke](https://simuletic.com/datasets/long-distance-wildfire-smoke-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/long-distance-wildfire-and-smoke-detection-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/Long_Distance_Wildfire_Smoke_Detection_Dataset) |
| [ATM robbery](https://simuletic.com/datasets/cctv-atm-robbery-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-atm-robbery-detection-dataset-gun-and-knife) · [Hugging Face](https://huggingface.co/datasets/Simuletic/CCTV_ATM_Robbery_Detection_Dataset_Gun_Knife) |
| [Pedestrian attributes](https://simuletic.com/datasets/pedestrian-attribute-recognition-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-pedestrian-1k-person-attribute-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/CCTV-Pedestrian-1K-Person-Attribute-Dataset) |
| [Vision-language grounding](https://simuletic.com/vlm?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/surveillance-vlm-weapon-and-knife-detection-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/Surveillance-VLM-Weapon-Knife-Detection-Dataset) |
| [Rifles vs umbrellas](https://simuletic.com/datasets/cctv-weapon-detection-rifles-vs-umbrellas?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/cctv-weapon-detection-rifles-vs-umbrellas) · [Hugging Face](https://huggingface.co/datasets/Simuletic/CCTV_Weapon_Detection_Rifles_vs_Umbrellas) |
| [Handgun vs bag of chips](https://simuletic.com/datasets/weapon-detection-handgun-vs-chips?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/weapon-detection-dataset-handgun-vs-bag-of-chips) · [Hugging Face](https://huggingface.co/datasets/Simuletic/Weapon_Detection_Dataset_Handgun_vs_BagOfChips) |
| [Airport drone safety](https://simuletic.com/datasets/airport-drone-threat-safety-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/airport-drone-threat-and-safety-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/Airport_Drone_Threat_And_Safety_Dataset) |
| [Drone swarms](https://simuletic.com/datasets/military-drone-swarm-saturation-attack-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/military-drone-swarm-and-saturation-attack-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/Military-Drone-Swarm-Saturation-Attack-Dataset) |
| [Aerial tank detection](https://simuletic.com/datasets/uav-aerial-battle-tank-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=catalogue) | [Kaggle](https://www.kaggle.com/datasets/simuletic/uav-and-aerial-view-battle-tank-detection-dataset) · [Hugging Face](https://huggingface.co/datasets/Simuletic/UAV-Aerial-View-Battle-Tank-Detection-Dataset) |

[Hugging Face collection](https://huggingface.co/collections/Simuletic/synthetic-cctv-and-security-datasets-free-samples) · [Kaggle datasets](https://www.kaggle.com/simuletic) · [Simuletic Vision toolkit](https://github.com/Simuletic/simuletic-vision)

## Evaluation

On CAUCAFall, Nano detected 95.6% of lying frames at a 1% frame false-positive rate across three training seeds. This result measures frames on that test set. See [the evaluation protocol and limits](https://simuletic.com/models/fall-detection-model?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=evidence) before estimating performance on your own cameras.

For a separate assessment, see [the false-positive stress test](https://simuletic.com/stress-test?utm_source=github&utm_medium=referral&utm_campaign=github_profile&utm_content=stress_test).

## Contact

contact@simuletic.com · [simuletic.com/contact](https://simuletic.com/contact?utm_source=github&utm_medium=profile&utm_campaign=profile)
