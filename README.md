# RoboSAPIENS-CARLA2Real: Photorealism Enhancement for CARLA Simulation

**CARLA2Real** is a tool of the RoboSAPIENS project for reducing the simulation-to-reality (sim2real) appearance gap of the [CARLA simulator](https://carla.org/). It translates CARLA camera frames, in real time or offline, towards the look of real-world datasets (Cityscapes, KITTI, Mapillary Vistas, nuScenes) and exports synthetic datasets with synchronized annotations for training and evaluating perception models.

The tool integrates Intel Labs' [Enhancing Photorealism Enhancement (EPE)](https://github.com/isl-org/PhotorealismEnhancement), which uses the G-buffers rendered by CARLA, together with the faster image-to-image methods [REGEN](https://github.com/stefanos50/REGEN) and [HyPER-GAN](https://github.com/stefanos50/HyPER-GAN) (over 30 FPS) and the offline [Hybrid-Sim2Real](https://github.com/stefanos50/Hybrid-Sim2Real) pipeline. It focuses on simulation, photorealism enhancement and synthetic data generation; it is not, by itself, a runtime safety monitor or an adaptation controller.

<p align="center">
  <img src="https://drive.google.com/thumbnail?id=1bPh0TT3qOhDwCdJHPfCUyfOnZ1zZ_xp1&sz=w1000" alt="CARLA frame and enhanced frame" width="400">
  <img src="https://drive.google.com/thumbnail?id=1us-sVe9OmYunOtHQrqWjD8uJoOyYDY57&sz=w1000" alt="CARLA frame and enhanced frame" width="400">
</p>

## RoboSAPIENS and INTO-CPS

CARLA2Real was developed at the Department of Informatics, Aristotle University of Thessaloniki, and is maintained upstream at [stefanos50/CARLA2Real](https://github.com/stefanos50/CARLA2Real). This edition is distributed as part of the RoboSAPIENS / INTO-CPS open-source software ecosystem.

- **RoboSAPIENS project:** https://robosapiens-eu.tech/
- **INTO-CPS software catalogue:** https://into-cps.org/software

## Repository structure

```text
.
|-- code/
|   |-- config/
|   |   |-- carla_config.yaml       # Simulator, sensors, method, backend and dataset-export settings
|   |   |-- infer_pfd2cs.yaml       # EPE model for real-time inference
|   |   |-- test_pfd2cs.yaml        # EPE model for offline translation
|   |   `-- train_pfd2cs.yaml       # EPE training settings
|   |-- checkpoints/                # EPE checkpoints (+ REGEN/ and HYPERGAN/ subfolders)
|   |-- ad_checkpoints/             # Segmentation and detection models for AD tasks
|   |-- scenarios/                  # Example scenario files
|   |-- epe/
|   |   |-- EPEExperiment.py        # Entry point: train / test / infer
|   |   |-- dataset_generation/     # Dataset export and preprocessing scripts
|   |   |-- autonomous_driving/     # AD task samples
|   |   `-- experiment/             # Sensors, synchronization and annotation export
|   `-- requirements.txt
|-- HybridSim2Real/
|   `-- enhancer.py                 # Hybrid-Sim2Real pipeline (FLUX.2 + REGEN/HyPER-GAN)
|-- carla_unreal_engine_5/          # Scripts for the CARLA Unreal Engine 5 build
|-- CITATION.cff
|-- LICENSE
`-- README.md
```

## Installation

CARLA2Real requires **CARLA 0.9.14** ([download](https://carla.org/2022/12/23/release-0.9.14/)), which introduced the `listen_to_gbuffer()` API used by EPE. CARLA 0.9.15 is known to crash when a G-buffer listener is attached, and `requirements.txt` pins the matching `carla==0.9.14` client.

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

A CUDA-capable NVIDIA GPU with at least 10 GB of memory is required; CPU inference is not supported. The tool was developed on Windows 11 with an RTX 4090. TensorRT is optional; see the [upstream documentation](https://github.com/stefanos50/CARLA2Real#installing-tensorrt-optional) for the tested versions.

Download the pretrained models and place them as follows:

| Resource | Folder |
|---|---|
| [EPE, REGEN and HyPER-GAN models](https://drive.google.com/drive/folders/1WF1RCE-AUWFXdZdWUt3wMbrbBCHrTVCX) | `code/checkpoints/`, `code/checkpoints/REGEN/`, `code/checkpoints/HYPERGAN/` |
| [Autonomous-driving models](https://drive.google.com/drive/folders/1ji2lymOjqbNDVS2VExZrSuJtFMaBZ9dI) (YOLO, DeepLabV3) | `code/ad_checkpoints/` |
| [Synthetic dataset](https://www.kaggle.com/datasets/stefanospasios/carla2real-enhancing-the-photorealism-of-carla) (20,000 frames with G-buffers and labels) and [MSeg labels](https://drive.google.com/file/d/1q9Ja6b1mOn_LioDGU-NCYIOKKgDa8wl2/view) | any data folder |

The selected EPE model is set with `weight_dir` and `name_load` in `infer_pfd2cs.yaml` and `test_pfd2cs.yaml` (e.g. `carla2cityscapes-360000`, `carla2kitti-400000`, `carla2vistas-360000`).

## Usage

All `EPEExperiment.py` commands are run from **`code/epe/`**, because the configuration files refer to `..\checkpoints` and `..\config\...`. On Linux, replace the Windows backslash paths in the YAML files with forward slashes. Start CARLA before any simulator-based command.

### Real-time enhancement

```bash
cd code/epe
python EPEExperiment.py infer ../config/infer_pfd2cs.yaml --log=info --carla_config ../config/carla_config.yaml
```

To use REGEN or HyPER-GAN instead of EPE, set `general/method` and the matching `checkpoint_name` in `carla_config.yaml`. An EPE checkpoint must still be present, but its weights are unloaded from the GPU.

https://github.com/user-attachments/assets/9aaa8c29-5cc9-42aa-9851-42f81adfdef3

### Offline translation

Translates an existing CARLA dataset listed in `test_filelist` of `test_pfd2cs.yaml`. EPE needs the G-buffers and ground-truth labels of every frame, not only the RGB images. Results are written to `code/epe/out/pfd2cs/`.

```bash
python EPEExperiment.py test ../config/test_pfd2cs.yaml --log=info
```

### Dataset generation and training

`code/epe/dataset_generation/` contains the scripts for exporting frames, G-buffers and labels in synchronous mode, converting them to the EPE format and building the train/validation lists:

```bash
cd dataset_generation
python generate_dataset.py --save_path /data/CarlaDataset --ticks_per_frame 10 --perspective 0 --randomize_lights True --town Town10HD
python LabelMapPreprocess.py --label_map_directory /data/CarlaDataset/SemanticSegmentation --save_path /data/CarlaEPE/SemanticSegmentation
python GBuffersPreprocess.py --g_buffer_directory /data/CarlaDataset/GBuffersCompressed --save_path /data/CarlaEPE/GBuffers
python generate_fake_txt.py --dataset_directory /data/CarlaEPE --out_path ../../config/data/Carla --probability 0.1
```

`generate_fake_txt.py` expects `Frames/`, `GBuffers/`, `RobustImages/` ([MSeg](https://github.com/mseg-dataset/mseg-semantic) labels) and `SemanticSegmentation/` folders inside `--dataset_directory`. After the patch-matching step described in the [EPE repository](https://github.com/isl-org/PhotorealismEnhancement/tree/main/code), update `train_pfd2cs.yaml` and train from `code/epe/`:

```bash
python EPEExperiment.py train ../config/train_pfd2cs.yaml --log=info
```

### Exporting annotated datasets

With `export_dataset: True` and synchronous mode, the real-time command also saves the original and enhanced frames together with semantic and instance segmentation, YOLO object-detection labels (person, rider, vehicle, truck, bus, motorcycle, bicycle), depth and vehicle/world metadata to `dataset_path`.

<p align="center">
  <img src="https://drive.google.com/thumbnail?id=1YhwOUhqiH_LWr61a9NbFVM76IBE2KYC1&sz=w1000" alt="Exported annotations" width="800">
</p>

### Hybrid-Sim2Real

Enhances a dataset exported as above. Set `general/method` to `REGEN` or `HYPERGAN`, accept the [FLUX.2-klein-4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) terms on Hugging Face and put your access token in `HybridSim2Real/hf_token`, then run:

```bash
cd HybridSim2Real
python enhancer.py
```

Results are saved in a `HybridSim2Real/` folder inside `dataset_path`. The FLUX stage needs a recent `diffusers` release, so a separate environment may be needed. Do not commit access tokens.

### Options

Main options of `code/config/carla_config.yaml`:

| Parameter | Description |
|---|---|
| `carla_world_settings/sync_mode` | Synchronous (`True`) or asynchronous mode |
| `general/method` | `EPE`, `REGEN` or `HYPERGAN` |
| `general/compiler` | EPE backend: `pytorch`, `onnxruntime` or `tensorrt` (REGEN/HyPER-GAN use PyTorch only) |
| `general/data_type` | EPE precision: `fp32`, `fp16`, `tf32` or `int8` (TensorRT). TensorRT with FP16 is recommended |
| `general/pygame_output` | Window output: `enhanced`, `rgb` or `ad_task` |
| `REGEN_settings/checkpoint_name`, `HYPERGAN_settings/checkpoint_name` | Checkpoint file name (not the full path) |
| `dataset_settings/export_dataset`, `dataset_path` | Enable dataset export and set its location |
| `dataset_settings/skip_frames`, `capture_when_static`, `speed_threshold` | Avoid saving near-duplicate frames |
| `autonomous_driving/scenario` | Scenario file from `code/scenarios/` (without `.yaml`) |
| `HybridSim2Real/hf_token` | Hugging Face token for FLUX.2-klein-4B |

Further parameters are documented by comments in the YAML files and in the [upstream README](https://github.com/stefanos50/CARLA2Real).

## Associated publication

CARLA2Real is described in:

**Stefanos Pasios and Nikos Nikolaidis.
"CARLA2Real: A Tool for Reducing the Sim2real Appearance Gap in CARLA Simulator."
IEEE Transactions on Intelligent Transportation Systems, vol. 26, no. 11, pp. 18747–18761, 2025.**
https://doi.org/10.1109/TITS.2025.3597010

If you use CARLA2Real in your work, please cite:

```bibtex
@article{pasios2025carla2real,
  author  = {Pasios, Stefanos and Nikolaidis, Nikos},
  journal = {IEEE Transactions on Intelligent Transportation Systems},
  title   = {CARLA2Real: A Tool for Reducing the Sim2real Appearance Gap in CARLA Simulator},
  year    = {2025},
  volume  = {26},
  number  = {11},
  pages   = {18747-18761},
  doi     = {10.1109/TITS.2025.3597010}
}
```

When using EPE, please also cite *Enhancing Photorealism Enhancement* (Richter et al., IEEE TPAMI, 2023, [doi:10.1109/TPAMI.2022.3166687](https://doi.org/10.1109/TPAMI.2022.3166687)). Citations for REGEN, HyPER-GAN and Hybrid-Sim2Real are listed in the [upstream README](https://github.com/stefanos50/CARLA2Real#bibtex-citation).

## License

CARLA2Real is released under the **MIT License**, with the copyright notices of Stefanos Pasios (2024) and the Intel Embodied AI Lab (2022). See [`LICENSE`](LICENSE) for details. CARLA, the datasets and the pretrained models are subject to their own licenses and terms.

## Acknowledgment

This work was supported by the RoboSAPIENS project funded by the European Commission's Horizon Europe programme under grant agreement No. **101133807**.

This publication reflects the authors' views only. The European Commission is not responsible for any use that may be made of the information it contains.

<p align="center">
  <img src="assets/eu_funded.jpg" alt="Funded by the European Union" width="180"/>
</p>
<p align="center">
  Learn more about <a href="https://robosapiens-eu.tech/" target="_blank"><strong>RoboSAPIENS</strong></a>.
</p>
<p align="center">
  <img src="assets/robosapiens_robot.png" alt="RoboSAPIENS" width="80"/>
</p>
