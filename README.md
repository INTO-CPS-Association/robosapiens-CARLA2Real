# RoboSAPIENS-CARLA2Real: Photorealism Enhancement for CARLA Simulation

<p align="center">
  <a href="https://ieeexplore.ieee.org/document/11122908/"><img alt="Paper" src="https://img.shields.io/badge/PAPER-blue?style=for-the-badge&logo=IEEE&logoSize=auto"></a>
  <a href="https://www.youtube.com/watch?v=4xG9cBrFiH4"><img alt="Demo" src="https://img.shields.io/badge/DEMO-red?style=for-the-badge&logo=YouTube&logoSize=auto"></a>
  <a href="https://drive.google.com/drive/folders/1WF1RCE-AUWFXdZdWUt3wMbrbBCHrTVCX"><img alt="Models" src="https://img.shields.io/badge/MODELS-orange?style=for-the-badge&logo=googledrive&logoSize=auto"></a>
  <a href="https://www.kaggle.com/datasets/stefanospasios/carla2real-enhancing-the-photorealism-of-carla"><img alt="Dataset" src="https://img.shields.io/badge/DATASET-cyan?style=for-the-badge&logo=kaggle&logoSize=auto"></a>
  <a href="https://github.com/stefanos50/CARLA2Real"><img alt="Upstream" src="https://img.shields.io/badge/UPSTREAM-black?style=for-the-badge&logo=github&logoSize=auto"></a>
</p>

**CARLA2Real** is an open-source tool for reducing the simulation-to-reality (sim2real) appearance gap in the [CARLA simulator](https://carla.org/). It enhances simulated camera images using learning-based photorealism enhancement and provides facilities for creating synthetic datasets with synchronized annotations. The original implementation is presented in *CARLA2Real: A Tool for Reducing the Sim2real Appearance Gap in CARLA Simulator* (Pasios and Nikolaidis, 2025).

This **RoboSAPIENS** repository edition organizes the tool documentation for the INTO-CPS ecosystem while retaining the functionality and attribution of the [original CARLA2Real project](https://github.com/stefanos50/CARLA2Real).

<p align="center">
  <img src="https://drive.google.com/thumbnail?id=1bPh0TT3qOhDwCdJHPfCUyfOnZ1zZ_xp1&sz=w1000" alt="CARLA frame and its photorealism-enhanced counterpart" width="400">
  <img src="https://drive.google.com/thumbnail?id=1us-sVe9OmYunOtHQrqWjD8uJoOyYDY57&sz=w1000" alt="CARLA frame and its photorealism-enhanced counterpart" width="400">
</p>

---

## Relation to INTO-CPS

This tool is made available in the **INTO-CPS** ecosystem in connection with the European research project **RoboSAPIENS — Robotic Safe Adaptation In unprecedented Situations**.

CARLA2Real supports the development and evaluation of robotic and autonomous-system perception by:

- reducing the visual-domain gap between simulated and real-world camera observations;
- producing more realistic synthetic images and corresponding ground-truth annotations for perception-model training and evaluation;
- enabling controlled simulation experiments that can help assess the robustness of perception systems under different visual conditions.

The tool focuses on **simulation, photorealism enhancement, and synthetic data generation**. It is not, by itself, a runtime safety monitor or an autonomous adaptation controller.

---

## Method Overview

CARLA2Real integrates the **Enhancing Photorealism Enhancement (EPE)** approach introduced by Intel Labs, which uses simulated rendering information (G-buffers) to transform CARLA camera frames towards the appearance of real-world datasets. It also supports complementary methods:

| Method | Role | Inference backend |
|---|---|---|
| **EPE** | Photorealism enhancement informed by CARLA rendering buffers (G-buffers). | PyTorch, ONNX Runtime, or TensorRT |
| **[REGEN](https://github.com/stefanos50/REGEN)** | Faster image-to-image photorealism enhancement (> 30 FPS). | PyTorch only |
| **[HyPER-GAN](https://github.com/stefanos50/HyPER-GAN)** | Hybrid patch-based image-to-image enhancement for real-time use (reported 30 FPS at 1080p on an RTX 4070 Super). | PyTorch only |
| **[Hybrid-Sim2Real](https://github.com/stefanos50/Hybrid-Sim2Real)** | Offline enhancement of exported datasets: diffusion (FLUX.2-klein-4B) geometry/material updates combined with REGEN or HyPER-GAN distribution alignment. | PyTorch + diffusers |

The demo below shows CARLA (left), REGEN trained towards the output of [FLUX.2-klein-4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) (middle), and HyPER-GAN trained towards the output of [DLSS 5.0](https://www.nvidia.com/en-eu/geforce/technologies/dlss/) (right). Diffusion targets that alter scene content (e.g. vehicle colours) cause more flickering; DLSS 5.0 mainly changes lighting and materials, so its translations are temporally more stable.

https://github.com/user-attachments/assets/9aaa8c29-5cc9-42aa-9851-42f81adfdef3

Example of a CARLA frame translated with Hybrid-Sim2Real towards the real-world KITTI dataset:

<img width="1216" alt="CARLA frame translated with Hybrid-Sim2Real towards KITTI" src="https://github.com/user-attachments/assets/114e68fb-3703-4a07-ba62-63f0db01b448" />

The repository also supports synchronous dataset extraction, selected autonomous-driving tasks (semantic segmentation, object detection), scenario configuration, and exports of RGB images with semantic/instance segmentation and YOLO-format object-detection annotations.

---

## Repository Structure

```text
robosapiens-CARLA2Real/
├── code/                          # CARLA2Real implementation
│   ├── config/                    # carla_config.yaml, infer/test/train_pfd2cs.yaml, data lists
│   ├── checkpoints/               # place EPE checkpoints here (+ REGEN/, HYPERGAN/ subfolders)
│   ├── ad_checkpoints/            # place autonomous-driving task models here
│   ├── scenarios/                 # example scenario configurations
│   ├── epe/                       # working directory for EPEExperiment.py
│   │   ├── EPEExperiment.py       # entry point: train / test / infer
│   │   ├── dataset_generation/    # dataset export and preprocessing scripts
│   │   ├── autonomous_driving/    # AD task samples (e.g. ad_task.py)
│   │   ├── experiment/            # BaseExperiment.py (sensors, sync loop, annotation export)
│   │   └── out/                   # offline translation results
│   ├── requirements.txt           # implementation dependencies
│   └── setup.py
├── HybridSim2Real/                # hybrid synthetic-image enhancement (enhancer.py)
├── carla_unreal_engine_5/         # scripts for testing on the CARLA UE5 build
├── README.md                      # this documentation
├── LICENSE                        # upstream MIT license and acknowledgments
└── CITATION.cff                   # citation metadata
```

Model checkpoints, datasets, and simulator binaries must be obtained separately; they are not bundled with the source repository.

---

## Requirements

- **CARLA:** **0.9.14**. The tool relies on the `listen_to_gbuffer()` API, introduced in 0.9.14, so older versions do not work. CARLA 0.9.15 exposes the same API but has been reported to crash the server when a G-buffer listener is attached. Note that `code/requirements.txt` pins the Python client to `carla==0.9.14`; the client and server versions must match, so change the pin if you deliberately use another build.
- **Python:** **3.8** (Anaconda/Miniconda recommended).
- **GPU:** a CUDA-capable NVIDIA GPU is mandatory; CPU inference is not supported. EPE needs about **9.5–22.3 GB** of GPU memory depending on backend and precision, so **≥ 10 GB VRAM** is the practical minimum. Asynchronous mode (rendering CARLA at a high frame rate while running inference) benefits from a multi-GPU setup.
- **Platform:** developed and tested on Windows 11 (RTX 4090 24 GB, i7-13700KF, 32 GB RAM). Other CARLA-supported platforms should work, subject to CUDA/PyTorch/TensorRT versions; see the path note under [Running the Experiments](#running-the-experiments).
- **Models:** pretrained checkpoints are downloaded separately (see [Datasets and Pretrained Models](#datasets-and-pretrained-models)).

---

## Installation

1. Install [CARLA 0.9.14](https://carla.org/2022/12/23/release-0.9.14/) and check that the server starts.
2. Clone the repository and create the Conda environment:

   ```bash
   git clone <this-repository-url> robosapiens-CARLA2Real
   cd robosapiens-CARLA2Real/code

   conda create -y --name epe python=3.8
   conda activate epe
   pip install -r requirements.txt
   pip install -e .
   ```

3. Install a CUDA-enabled PyTorch build and the remaining GPU dependencies:

   ```bash
   # PyTorch with CUDA 11.8 (tested with CUDA 11.7 / 11.8; use >= 11.8 on Ada Lovelace / Hopper GPUs)
   pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu118
   # or, as in the upstream instructions:
   # conda install pytorch torchvision torchaudio pytorch-cuda=11.8 -c pytorch -c nvidia

   pip install ultralytics
   conda install -y -c conda-forge faiss-gpu
   ```

   If selecting ONNX Runtime (`compiler: onnxruntime`) fails after installing the requirements, reinstall it:

   ```bash
   pip uninstall -y onnxruntime-gpu
   pip install onnxruntime-gpu
   ```

4. Download a pretrained EPE model, extract it into `code/checkpoints/`, and set `weight_dir` and `name_load` in `code/config/infer_pfd2cs.yaml` (real-time) and/or `code/config/test_pfd2cs.yaml` (offline). The defaults are `weight_dir: ..\checkpoints` and `name_load: carla2cityscapes-360000`; other provided names are `carla2kitti-400000`, `carla2vistas-360000`, and `carla2gta-140000`.

### TensorRT (optional)

TensorRT gives the best EPE inference performance but is not required; PyTorch and ONNX Runtime work without it.

- **Native TensorRT:** check the [support matrix](https://docs.nvidia.com/deeplearning/tensorrt/support-matrix/index.html), follow NVIDIA's [installation guide](https://docs.nvidia.com/deeplearning/tensorrt/install-guide/index.html), and set `general/tensorrt_common_path` in `carla_config.yaml` to the folder containing TensorRT's `common.py` (e.g. `TensorRT-8.6.1.6/samples/python`). Tested only with TensorRT **8.6.1.6**.
- **TensorRT through ONNX Runtime:** install matching versions per the [ONNX Runtime TensorRT EP page](https://onnxruntime.ai/docs/execution-providers/TensorRT-ExecutionProvider.html) (tested: TensorRT 10.2, ONNX Runtime 1.19, CUDA 12.6), add TensorRT's `lib` and `bin` folders to your `PATH`, restart the shell, and set `onnx_runtime_settings/execution_provider: TensorrtExecutionProvider`. This mode reaches about 0.08 s per frame on an RTX 4090 with ~10 GB VRAM.

---

## Datasets and Pretrained Models

| Resource | Contents | Place in |
|---|---|---|
| [CARLA2Real synthetic dataset (Kaggle)](https://www.kaggle.com/datasets/stefanospasios/carla2real-enhancing-the-photorealism-of-carla) | 20,000 CARLA frames with G-buffers and GT labels (EPE-ready), plus enhanced frames for Cityscapes, KITTI, and Mapillary Vistas | any data disk |
| [Robust label maps](https://drive.google.com/file/d/1q9Ja6b1mOn_LioDGU-NCYIOKKgDa8wl2/view) | MSeg robust labels for the synthetic dataset | next to the dataset |
| [Pretrained enhancement models](https://drive.google.com/drive/folders/1WF1RCE-AUWFXdZdWUt3wMbrbBCHrTVCX) | EPE (PyTorch/ONNX/TensorRT) for Cityscapes, KITTI, Mapillary Vistas, nuScenes; REGEN and HyPER-GAN checkpoints | `code/checkpoints/`, `code/checkpoints/REGEN/`, `code/checkpoints/HYPERGAN/` |
| [Autonomous-driving task models](https://drive.google.com/drive/folders/1ji2lymOjqbNDVS2VExZrSuJtFMaBZ9dI) | YOLO and DeepLabV3 trained on original and enhanced (Cityscapes) CARLA frames | `code/ad_checkpoints/` |

The datasets and checkpoints are **external resources**. Check their own access, redistribution, and usage conditions before using or redistributing them.

---

## Running the Experiments

> **Working directory.** `EPEExperiment.py` is in **`code/epe/`**, and the YAML files refer to other folders relative to it (`..\checkpoints`, `..\config\data\...`). Run all `EPEExperiment.py` commands from `code/epe/` with the Conda environment active. Launch CARLA first for simulator-based experiments.
>
> **Linux/macOS.** The shipped YAML files use Windows-style backslash paths (e.g. `..\checkpoints`, `K:/`). Replace them with forward slashes (`../checkpoints`) and valid local paths before running.

```bash
cd code/epe
```

### Real-time enhancement

Set the model in `../config/infer_pfd2cs.yaml`, then:

```bash
python EPEExperiment.py infer ../config/infer_pfd2cs.yaml --log=info --carla_config ../config/carla_config.yaml
```

`--carla_config` is mandatory for real-time inference. `carla_config.yaml` controls the simulator connection, synchronous/asynchronous mode (`carla_world_settings/sync_mode`), sensors, what the PyGame window shows (`general/pygame_output`: `enhanced`, `rgb`, or `ad_task`), the backend (`general/compiler`) and precision (`general/data_type`).

**Using REGEN or HyPER-GAN instead of EPE:** set `general/method` to `REGEN` or `HYPERGAN`, put the checkpoints in `code/checkpoints/REGEN/` or `code/checkpoints/HYPERGAN/`, and set `REGEN_settings/checkpoint_name` or `HYPERGAN_settings/checkpoint_name` to the file name only (e.g. `carla2kitti.pth`). An EPE checkpoint must still be installed, although its weights are unloaded from the GPU when REGEN/HyPER-GAN is selected. These methods run only in PyTorch, so `compiler` has no effect.

### Offline translation (testing)

Translate a previously captured CARLA dataset outside the simulator. Set the model and the `test_filelist` in `../config/test_pfd2cs.yaml`, then:

```bash
python EPEExperiment.py test ../config/test_pfd2cs.yaml --log=info
```

For EPE, **RGB frames alone are not sufficient**: each line of the input `.txt` list must point to the frame, its G-buffers, and its ground-truth labels (create the list with `dataset_generation/generate_fake_txt.py`). Results are written to `code/epe/out/pfd2cs/`.

### Generating a synthetic dataset

With CARLA running:

```bash
cd dataset_generation          # i.e. code/epe/dataset_generation
python generate_dataset.py --save_path /path/to/output --ticks_per_frame 10 --perspective 0 --randomize_lights True --town Town10HD
```

`--perspective 0` gives a Cityscapes-compatible camera, `1` a general-purpose one. Export runs in **synchronous mode** so images and annotations stay aligned. Use `--help` on any script in this folder to list its options.

![G-buffers exported from CARLA](https://drive.google.com/thumbnail?id=1KOgYtS9h2_bao1nedSRH-oHdF5y66UpV&sz=w1000)

Frames, labels, and G-buffers are exported as PNG files. EPE needs them in a different format and in the folder layout below, which `generate_fake_txt.py` expects:

```text
CarlaEPE/
├── Frames/                FinalColor-000062.png, ...         (copied from the export)
├── GBuffers/              GBuffer-000062.npz, ...            (GBuffersPreprocess.py output)
├── RobustImages/          FinalColor-000062.png, ...         (MSeg labels of the frames)
└── SemanticSegmentation/  SemanticSegmentation-000062.npz, ... (LabelMapPreprocess.py output)
```

Write the preprocessed files straight into those folder names, then build the train/val lists (`--out_path` must be an existing folder; `--probability` is the share of frames sent to `val.txt`):

```bash
python LabelMapPreprocess.py --label_map_directory /data/CarlaDataset/SemanticSegmentation --save_path /data/CarlaEPE/SemanticSegmentation
python GBuffersPreprocess.py --g_buffer_directory /data/CarlaDataset/GBuffersCompressed --save_path /data/CarlaEPE/GBuffers
python generate_fake_txt.py --dataset_directory /data/CarlaEPE --out_path ../../config/data/Carla --probability 0.1
```

The `RobustImages` are produced by running [MSeg](https://github.com/mseg-dataset/mseg-semantic) on the `FinalColor` frames. The Kaggle dataset is already in this EPE format, and its MSeg labels are provided (see the table above).

### Training an EPE model

After preparing the dataset, the `.txt` lists, and the patch-matching files, update `../config/train_pfd2cs.yaml` and run (from `code/epe/`):

```bash
python EPEExperiment.py train ../config/train_pfd2cs.yaml --log=info
```

For the patch-matching step and the files EPE expects, see the [Intel Labs EPE code](https://github.com/isl-org/PhotorealismEnhancement/tree/main/code) and [paper](https://arxiv.org/abs/2105.04619). To train REGEN or HyPER-GAN models, use their own repositories.

### Exporting datasets during simulation

Set `dataset_settings/export_dataset: True` and `dataset_settings/dataset_path` in `carla_config.yaml` (synchronous mode only) and run the real-time command above. You can export RGB and enhanced frames, semantic and instance segmentation, YOLO object-detection labels, depth, and world/vehicle metadata, each enabled separately. `skip_frames`, `capture_when_static`, and `speed_threshold` avoid saving near-duplicate frames (e.g. while waiting at a traffic light).

![Exported annotations](https://drive.google.com/thumbnail?id=1YhwOUhqiH_LWr61a9NbFVM76IBE2KYC1&sz=w1000)

- **Semantic segmentation:** CARLA 0.9.14 labels follow the [Cityscapes palette](https://github.com/carla-simulator/carla/blob/master/LibCarla/source/carla/image/CityScapesPalette.h).
- **Object detection:** seven classes. Boxes are derived from instance masks (so occlusion is handled), with the class taken from the semantic map; customise in `save_object_detection_annotations()` in `code/epe/experiment/BaseExperiment.py`. To train YOLO on the result:

  ```yaml
  path: <path-to-dataset>
  train: <path-to-dataset>/train
  val: <path-to-dataset>/valid
  test: <path-to-dataset>/test

  nc: 7
  names: ['person', 'rider', 'vehicle', 'truck', 'bus', 'motorcycle', 'bicycle']
  ```

### Scenarios and autonomous-driving tasks

Simple scenarios (fixed spawn points, static or distance-triggered obstacles, traffic-light control, lead-vehicle following) are defined in YAML files in `code/scenarios/` and selected with `autonomous_driving/scenario` in `carla_config.yaml` (file name without `.yaml`). Use synchronous mode for scenarios with triggers.

https://github.com/stefanos50/thesis2/assets/36155283/64122445-0082-4c61-b0ff-89975f3dfa95

Setting `general/pygame_output: ad_task` runs `code/epe/autonomous_driving/ad_task.py` (semantic segmentation or object detection) on the original or enhanced frames and shows the result in the PyGame window. CARLA's own `PythonAPI/examples` scripts (e.g. `generate_traffic.py`, `dynamic_weather.py`) can run alongside the tool, in the **same** synchronous/asynchronous mode.

### Hybrid-Sim2Real

Hybrid-Sim2Real enhances an **already exported** dataset in two stages:

1. Export a dataset with `dataset_settings/export_dataset: True` (see above).
2. In `code/config/carla_config.yaml`:
   - set `general/method` to `REGEN` or `HYPERGAN` and the matching `checkpoint_name`;
   - accept the [FLUX.2-klein-4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) terms on Hugging Face, create an access token, and put it in `HybridSim2Real/hf_token`.
3. Run from the repository root (the script reads `../code/config/carla_config.yaml`, so it must start inside `HybridSim2Real/`):

   ```bash
   cd HybridSim2Real
   python enhancer.py
   ```

Results are saved in a `HybridSim2Real` folder inside `dataset_path`. The FLUX stage needs a recent `diffusers` release (`Flux2KleinPipeline`), which may conflict with the pinned packages of the `epe` environment, so a separate environment is advisable; see [Hybrid-Sim2Real](https://github.com/stefanos50/Hybrid-Sim2Real) for its requirements. **Never commit access tokens to this repository.**

### Backends and precision (EPE)

| Option | Notes |
|---|---|
| `compiler` | `pytorch`, `onnxruntime`, or `tensorrt` |
| `data_type` | `fp32`, `fp16`, `tf32`, or `int8` (TensorRT only) |
| Recommended | **TensorRT + FP16**: best balance of speed, quality, and memory |
| ONNX Runtime + FP16 | introduces image artifacts; use ONNX Runtime with FP32 |
| INT8 | needs a calibration list (`calibration_dataset`); the G-buffer branch is kept in FP16, so the gain is small |
| ONNX export | can need > 100 GB of system memory (slow but succeeds with enough disk swap); if TensorRT fails to export ONNX, switch to PyTorch or ONNX Runtime |

Reported latency on an RTX 4090: 0.3 s/frame (PyTorch, FP32) and 0.12 s/frame (TensorRT, FP16). The model was built for about 960×540 input; lower camera resolutions run faster with little change in output.

---

## Other Domains

Translating CARLA towards another game (GTA, using the [Playing for Data](https://download.visinf.tu-darmstadt.de/data/from_games/) dataset) is a quick way to generate additional training data:

![CARLA translated towards GTA](https://drive.google.com/thumbnail?id=1wCrzvFQcNsWVI44A12yQOnR8CEmgoJ90&sz=w1000)

The pretrained models have also been tested on indoor CCTV and body-worn-camera crowd simulations rendered in Unreal Engine 5; see [PSCS-I](https://ieeexplore.ieee.org/document/11267404) ([code](https://github.com/stefanos50/PSCS-I)).

---

## Reproducibility

- The upstream implementation and its YAML configuration files define the reference behaviour; results depend on the CARLA build, source/target dataset, checkpoint, GPU, and inference backend.
- The **published timing results are hardware- and precision-dependent**, not guarantees for other systems.
- Keep raw simulator images, G-buffers, annotations, and translated images synchronized (same frame ID) when creating evaluation datasets.
- For exact experimental details, refer to the [CARLA2Real paper](https://doi.org/10.1109/TITS.2025.3597010) and the upstream repository.

---

## Known Limitations

- Real-time EPE requires a CARLA build that exposes G-buffers; **0.9.14** is the tested baseline, and 0.9.15 has known G-buffer listener crashes.
- GPU memory and processing requirements are substantial, especially at high resolution and in asynchronous mode.
- Quality varies across PyTorch/ONNX Runtime/TensorRT backends and precision settings (see the table above).
- REGEN/HyPER-GAN and Hybrid-Sim2Real have additional checkpoints, dependencies, and configuration requirements.
- When adding a sensor in `BaseExperiment.evaluate_infer()`, increment `data_length`; otherwise the synchronization loop waits forever and the server freezes.
- External checkpoints, simulator assets, and large datasets are not included in the repository.

---

## License

This project preserves the **MIT License** of the original CARLA2Real implementation, including the copyright notices for **Stefanos Pasios** and the **Intel Embodied AI Lab**. See [LICENSE](LICENSE) for the full license text. External datasets, model checkpoints, CARLA, and other dependencies may be governed by **separate licenses and terms**.

---

## Acknowledgment

This tool is presented as part of the **RoboSAPIENS** project (*Robotic Safe Adaptation In unprecedented Situations*), funded by the European Union's Horizon Europe research and innovation programme under grant agreement **No. 101133807**. The views and opinions expressed are those of the authors and do not necessarily reflect those of the European Union or the European Commission.

---

## Citation

If you use CARLA2Real in research, please cite the original publication and, when using EPE, the Intel Labs method:

```bibtex
@ARTICLE{11122908,
  author={Pasios, Stefanos and Nikolaidis, Nikos},
  journal={IEEE Transactions on Intelligent Transportation Systems},
  title={CARLA2Real: A Tool for Reducing the Sim2real Appearance Gap in CARLA Simulator},
  year={2025},
  volume={26},
  number={11},
  pages={18747-18761},
  doi={10.1109/TITS.2025.3597010}
}

@ARTICLE{9756256,
  author={Richter, Stephan R. and Alhaija, Hassan Abu and Koltun, Vladlen},
  journal={IEEE Transactions on Pattern Analysis and Machine Intelligence},
  title={Enhancing Photorealism Enhancement},
  year={2023},
  volume={45},
  number={2},
  pages={1700-1715},
  doi={10.1109/TPAMI.2022.3166687}
}
```

For experiments based on **REGEN**, **HyPER-GAN**, or **Hybrid-Sim2Real**, use the method-specific citations in the [original CARLA2Real README](https://github.com/stefanos50/CARLA2Real#bibtex-citation).
