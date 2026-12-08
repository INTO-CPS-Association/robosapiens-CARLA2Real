# RoboSAPIENS / INTO-CPS — CARLA2Real: Photorealism Enhancement for CARLA Simulation

**INTO-CPS RoboSAPIENS tool** for reducing the simulation-to-reality (sim2real) appearance gap of the [CARLA simulator](https://carla.org/) through real-time photorealism enhancement and synchronized synthetic dataset generation.

The implementation accompanies the tool described in

> Stefanos Pasios and Nikos Nikolaidis, **“CARLA2Real: A Tool for Reducing the Sim2real Appearance Gap in CARLA Simulator,”** *IEEE Transactions on Intelligent Transportation Systems*, vol. 26, no. 11, pp. 18747–18761, 2025. DOI: [10.1109/TITS.2025.3597010](https://doi.org/10.1109/TITS.2025.3597010).

Perception models trained in simulation often transfer poorly to real cameras because simulated images look different from real ones. CARLA2Real translates CARLA camera frames, in real time or offline, towards the appearance of real-world datasets (**Cityscapes, KITTI, Mapillary Vistas, nuScenes**). It integrates Intel Labs' [Enhancing Photorealism Enhancement (EPE)](https://github.com/isl-org/PhotorealismEnhancement), which uses the **G-buffers** rendered by CARLA, the faster image-to-image methods [REGEN](https://github.com/stefanos50/REGEN) and [HyPER-GAN](https://github.com/stefanos50/HyPER-GAN) (over 30 FPS), and the offline [Hybrid-Sim2Real](https://github.com/stefanos50/Hybrid-Sim2Real) pipeline.

<p align="center">
  <img src="https://drive.google.com/thumbnail?id=1bPh0TT3qOhDwCdJHPfCUyfOnZ1zZ_xp1&sz=w1000" alt="CARLA frame and enhanced frame" width="400">
  <img src="https://drive.google.com/thumbnail?id=1us-sVe9OmYunOtHQrqWjD8uJoOyYDY57&sz=w1000" alt="CARLA frame and enhanced frame" width="400">
</p>

https://github.com/user-attachments/assets/9aaa8c29-5cc9-42aa-9851-42f81adfdef3

This repository provides a reusable **sim2real perception tool**: enhance CARLA camera output while driving, export enhanced frames with synchronized semantic, instance and object-detection annotations, and train enhancement models towards new target datasets. It focuses on simulation, photorealism enhancement and synthetic data generation; it is not, by itself, a runtime safety monitor or an adaptation controller.

It is the INTO-CPS version of the research implementation maintained at [stefanos50/CARLA2Real](https://github.com/stefanos50/CARLA2Real). It focuses on using, training and extending the tool rather than rerunning every experimental comparison.

## Capabilities

| Operation | Description |
| --- | --- |
| Real-time enhancement | EPE on CARLA frames and G-buffers, or REGEN / HyPER-GAN on RGB frames, shown in a PyGame window |
| Inference backends | EPE with PyTorch, ONNX Runtime or TensorRT in FP32, FP16, TF32 or INT8; REGEN / HyPER-GAN with PyTorch |
| Annotated dataset export | Original and enhanced frames with semantic and instance segmentation, YOLO boxes (7 classes), depth and vehicle/world metadata, in synchronous mode |
| Offline translation | Translate a captured CARLA dataset (frames, G-buffers and labels) outside the simulator |
| EPE dataset generation | Export frames, G-buffers and label maps, convert them to the EPE format and build the file lists |
| EPE training | Train an enhancement model from CARLA towards any real or synthetic target dataset |
| Hybrid-Sim2Real | Offline enhancement of an exported dataset with FLUX.2-klein-4B followed by REGEN or HyPER-GAN |
| Scenarios and AD tasks | YAML-defined scenarios, and semantic segmentation / object detection on original or enhanced frames |

## Project layout

```text
robosapiens-CARLA2Real/
├── code/
│   ├── config/
│   │   ├── carla_config.yaml       # simulator, sensors, method, backend and dataset-export settings
│   │   ├── infer_pfd2cs.yaml       # EPE model for real-time inference
│   │   ├── test_pfd2cs.yaml        # EPE model for offline translation
│   │   ├── train_pfd2cs.yaml       # EPE training settings
│   │   └── data/                   # dataset file lists
│   ├── checkpoints/                # EPE checkpoints (+ REGEN/ and HYPERGAN/ subfolders)
│   ├── ad_checkpoints/             # segmentation and detection models for AD tasks
│   ├── scenarios/                  # example scenario files
│   ├── epe/
│   │   ├── EPEExperiment.py        # entry point: train / test / infer
│   │   ├── dataset_generation/     # dataset export and preprocessing scripts
│   │   ├── autonomous_driving/     # AD task samples (ad_task.py)
│   │   ├── experiment/             # BaseExperiment.py: sensors, synchronization, annotation export
│   │   └── out/                    # offline translation results
│   ├── requirements.txt
│   └── setup.py
├── HybridSim2Real/
│   └── enhancer.py                 # Hybrid-Sim2Real pipeline
├── carla_unreal_engine_5/          # scripts for the CARLA Unreal Engine 5 build
├── CITATION.cff
├── LICENSE
└── README.md
```

**Pretrained weights and datasets:** checkpoints and datasets are not stored in Git. Download them and place them as follows:

| Resource | Destination |
| --- | --- |
| [EPE, REGEN and HyPER-GAN models](https://drive.google.com/drive/folders/1WF1RCE-AUWFXdZdWUt3wMbrbBCHrTVCX) | `code/checkpoints/`, `code/checkpoints/REGEN/`, `code/checkpoints/HYPERGAN/` |
| [Autonomous-driving models](https://drive.google.com/drive/folders/1ji2lymOjqbNDVS2VExZrSuJtFMaBZ9dI) (YOLO, DeepLabV3) | `code/ad_checkpoints/` |
| [Synthetic dataset](https://www.kaggle.com/datasets/stefanospasios/carla2real-enhancing-the-photorealism-of-carla) (20,000 frames with G-buffers and labels) and [MSeg labels](https://drive.google.com/file/d/1q9Ja6b1mOn_LioDGU-NCYIOKKgDa8wl2/view) | any data folder |

## Install

Requirements: **CARLA 0.9.14** ([download](https://carla.org/2022/12/23/release-0.9.14/)), Anaconda or Miniconda with Python 3.8, and an NVIDIA GPU with CUDA and at least 10 GB of memory (CPU inference is not supported). CARLA 0.9.14 introduced the `listen_to_gbuffer()` API used by EPE; CARLA 0.9.15 is known to crash when a G-buffer listener is attached, and `requirements.txt` pins the matching `carla==0.9.14` client. The tool was developed on Windows 11 with an RTX 4090.

```bash
git clone https://github.com/INTO-CPS-Association/robosapiens-CARLA2Real.git
cd robosapiens-CARLA2Real/code

conda create -y --name epe python=3.8
conda activate epe
pip install -r requirements.txt
pip install -e .
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
pip install ultralytics
conda install -y -c conda-forge faiss-gpu
```

TensorRT is optional; see the [upstream documentation](https://github.com/stefanos50/CARLA2Real#installing-tensorrt-optional) for the tested versions. If selecting ONNX Runtime fails, reinstall `onnxruntime-gpu`.

## Configure the tool

All `EPEExperiment.py` commands are run from **`code/epe/`**, because the configuration files refer to `..\checkpoints` and `..\config\...`. On Linux, replace the Windows backslash paths in the YAML files with forward slashes. Start CARLA before any simulator-based command.

The EPE model is selected with `weight_dir` and `name_load` in `infer_pfd2cs.yaml` and `test_pfd2cs.yaml` (`carla2cityscapes-360000`, `carla2kitti-400000`, `carla2vistas-360000`, `carla2gta-140000`). The main options of `code/config/carla_config.yaml` are:

| Field | Description |
| --- | --- |
| `carla_world_settings/sync_mode` | Synchronous (`True`) or asynchronous mode |
| `general/method` | `EPE`, `REGEN` or `HYPERGAN` |
| `general/compiler` | EPE backend: `pytorch`, `onnxruntime` or `tensorrt` |
| `general/data_type` | EPE precision: `fp32`, `fp16`, `tf32` or `int8` (TensorRT); TensorRT with FP16 is recommended |
| `general/pygame_output` | Window output: `enhanced`, `rgb` or `ad_task` |
| `REGEN_settings/checkpoint_name`, `HYPERGAN_settings/checkpoint_name` | Checkpoint file name (not the full path) |
| `dataset_settings/export_dataset`, `dataset_path` | Enable dataset export and set its location |
| `dataset_settings/skip_frames`, `capture_when_static`, `speed_threshold` | Avoid saving near-duplicate frames |
| `autonomous_driving/scenario` | Scenario file from `code/scenarios/` (without `.yaml`) |
| `HybridSim2Real/hf_token` | Hugging Face token for FLUX.2-klein-4B |

Further parameters are documented by comments in the YAML files.

## 1. Run real-time enhancement in CARLA

```bash
cd code/epe
python EPEExperiment.py infer ../config/infer_pfd2cs.yaml --log=info --carla_config ../config/carla_config.yaml
```

`--carla_config` is mandatory for real-time inference. To use REGEN or HyPER-GAN instead of EPE, set `general/method` and the matching `checkpoint_name`. An EPE checkpoint must still be installed, although its weights are unloaded from the GPU; REGEN and HyPER-GAN run in PyTorch only, so `compiler` has no effect.

Reported EPE latency on an RTX 4090 is 0.3 s per frame (PyTorch, FP32) and 0.12 s per frame (TensorRT, FP16), at about 960 × 540. Lower camera resolutions run faster with little change in output.

## 2. Export annotated datasets

Set `export_dataset: True` and `dataset_path`, keep `sync_mode: True`, and run the command of step 1. The tool saves the original and enhanced frames together with semantic and instance segmentation, YOLO object-detection labels, depth and vehicle/world metadata, each of which can be enabled separately.

<p align="center">
  <img src="https://drive.google.com/thumbnail?id=1YhwOUhqiH_LWr61a9NbFVM76IBE2KYC1&sz=w1000" alt="Exported annotations" width="800">
</p>

Semantic labels follow the [CARLA Cityscapes palette](https://github.com/carla-simulator/carla/blob/master/LibCarla/source/carla/image/CityScapesPalette.h). Object-detection boxes are derived from instance masks, so occlusion is handled; the class mapping can be changed in `save_object_detection_annotations()` in `code/epe/experiment/BaseExperiment.py`. To train YOLO on the result:

```yaml
path: <path-to-dataset>
train: <path-to-dataset>/train
val: <path-to-dataset>/valid
test: <path-to-dataset>/test

nc: 7
names: ['person', 'rider', 'vehicle', 'truck', 'bus', 'motorcycle', 'bicycle']
```

## 3. Translate a captured dataset offline

Set the model and `test_filelist` in `test_pfd2cs.yaml` and run, from `code/epe/`:

```bash
python EPEExperiment.py test ../config/test_pfd2cs.yaml --log=info
```

EPE needs the G-buffers and ground-truth labels of every frame, not only the RGB images. Results are written to `code/epe/out/pfd2cs/`.

## 4. Generate an EPE training dataset

With CARLA running, export frames, G-buffers and labels in synchronous mode, convert them to the EPE format and build the train/validation lists:

```bash
cd dataset_generation   # code/epe/dataset_generation
python generate_dataset.py --save_path /data/CarlaDataset --ticks_per_frame 10 --perspective 0 --randomize_lights True --town Town10HD
python LabelMapPreprocess.py --label_map_directory /data/CarlaDataset/SemanticSegmentation --save_path /data/CarlaEPE/SemanticSegmentation
python GBuffersPreprocess.py --g_buffer_directory /data/CarlaDataset/GBuffersCompressed --save_path /data/CarlaEPE/GBuffers
python generate_fake_txt.py --dataset_directory /data/CarlaEPE --out_path ../../config/data/Carla --probability 0.1
```

<p align="center">
  <img src="https://drive.google.com/thumbnail?id=1KOgYtS9h2_bao1nedSRH-oHdF5y66UpV&sz=w1000" alt="CARLA G-buffers" width="800">
</p>

`generate_fake_txt.py` expects `Frames/` (copied from the export), `GBuffers/`, `RobustImages/` ([MSeg](https://github.com/mseg-dataset/mseg-semantic) labels of the frames) and `SemanticSegmentation/` inside `--dataset_directory`. `--out_path` must be an existing folder, and `--probability` is the share of frames sent to `val.txt`. `--perspective 0` gives a Cityscapes-compatible camera. The Kaggle dataset is already in this format.

## 5. Train an EPE model

After the patch-matching step described in the [EPE repository](https://github.com/isl-org/PhotorealismEnhancement/tree/main/code), update `train_pfd2cs.yaml` and run, from `code/epe/`:

```bash
python EPEExperiment.py train ../config/train_pfd2cs.yaml --log=info
```

REGEN and HyPER-GAN models are trained with their own repositories.

## 6. Enhance an exported dataset with Hybrid-Sim2Real

Export a dataset as in step 2. Set `general/method` to `REGEN` or `HYPERGAN` with the matching `checkpoint_name`, accept the [FLUX.2-klein-4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) terms on Hugging Face and put your access token in `HybridSim2Real/hf_token`. Then run, from the repository root:

```bash
cd HybridSim2Real
python enhancer.py
```

Results are saved in a `HybridSim2Real/` folder inside `dataset_path`. The FLUX stage needs a recent `diffusers` release, so a separate environment may be needed. Do not commit access tokens.

<p align="center">
  <img src="https://github.com/user-attachments/assets/114e68fb-3703-4a07-ba62-63f0db01b448" alt="CARLA frame translated with Hybrid-Sim2Real towards KITTI" width="800">
</p>

## 7. Scenarios and autonomous-driving tasks (optional)

Scenarios such as fixed spawn points, static or distance-triggered obstacles, traffic-light control and lead-vehicle following are defined in `code/scenarios/` and selected with `autonomous_driving/scenario`; use synchronous mode for triggered scenarios. Setting `pygame_output: ad_task` runs `code/epe/autonomous_driving/ad_task.py` (semantic segmentation or object detection) on the original or enhanced frames. CARLA's own `PythonAPI/examples` scripts, such as `generate_traffic.py`, can run alongside the tool in the same synchronous or asynchronous mode.

## Artifacts, configuration and limitations

Checkpoints, simulator binaries and datasets are excluded from Git. Results depend on the CARLA build, target dataset, checkpoint, GPU and inference backend, and the published timings are hardware- and precision-dependent. EPE requires CARLA 0.9.14; GPU memory requirements range from about 9.5 to 22.3 GB depending on backend and precision, and asynchronous mode benefits from multiple GPUs. ONNX Runtime with FP16 introduces image artifacts, and building an ONNX file can need more than 100 GB of system memory. When adding a sensor in `BaseExperiment.evaluate_infer()`, increment `data_length`; otherwise the synchronization loop waits indefinitely and the server freezes. See the paper for the experimental setup.

## INTO-CPS and RoboSAPIENS context

CARLA2Real supports the development and evaluation of robotic and autonomous-system perception by:

- reducing the visual-domain gap between simulated and real-world camera observations;
- producing more realistic synthetic images and corresponding ground-truth annotations for perception-model training and evaluation;
- enabling controlled simulation experiments that can help assess the robustness of perception systems under different visual conditions.

The project is presented through the [INTO-CPS Association](https://github.com/INTO-CPS-Association) as part of the **RoboSAPIENS** (*Robotic Safe Adaptation In unprecedented Situations*) software collection.

## Attribution and license

The associated research was supported by the **RoboSAPIENS** project, funded by the European Union's Horizon Europe research and innovation programme under grant agreement **No. 101133807**.

The software is distributed under the MIT License, with the copyright notices of Stefanos Pasios (2024) and the Intel Embodied AI Lab (2022); preserve attributions and check license compatibility with any assets or third-party code added to this repository. CARLA, the datasets and the pretrained models are subject to their own terms. For scholarly use, cite the IEEE T-ITS article above and the repository's `CITATION.cff` software citation; when using EPE, also cite *Enhancing Photorealism Enhancement*. Citations for REGEN, HyPER-GAN and Hybrid-Sim2Real are listed in the [upstream README](https://github.com/stefanos50/CARLA2Real#bibtex-citation).

### BibTeX

```bibtex
@article{pasios2025carla2real,
  author  = {Stefanos Pasios and Nikos Nikolaidis},
  title   = {CARLA2Real: A Tool for Reducing the Sim2real Appearance Gap in CARLA Simulator},
  journal = {IEEE Transactions on Intelligent Transportation Systems},
  volume  = {26},
  number  = {11},
  pages   = {18747--18761},
  year    = {2025},
  doi     = {10.1109/TITS.2025.3597010}
}

@article{richter2023epe,
  author  = {Stephan R. Richter and Hassan Abu Alhaija and Vladlen Koltun},
  title   = {Enhancing Photorealism Enhancement},
  journal = {IEEE Transactions on Pattern Analysis and Machine Intelligence},
  volume  = {45},
  number  = {2},
  pages   = {1700--1715},
  year    = {2023},
  doi     = {10.1109/TPAMI.2022.3166687}
}
```
