<h1 align="center">💃🕺 InterCoach</h1>

<h3 align="center">A Learner-Responsive XR System for Interactive Motor-Skill Training through Construction, Practice, and Correction Agents</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-22%2B-339933?logo=nodedotjs&amp;logoColor=white" alt="Node.js 22+">
  <img src="https://img.shields.io/badge/IEEE_VR-2027-146773" alt="IEEE VR 2027">
  <img src="https://img.shields.io/badge/Paper-coming%20soon-lightgrey" alt="Paper coming soon">
  <a href="https://xulongt.github.io/intercoach-project-page/">
    <img src="https://img.shields.io/badge/Project-Page-2563EB" alt="Project Page">
  </a>
  <a href="https://github.com/XulongT/InterCoach">
    <img src="https://img.shields.io/badge/GitHub-InterCoach-181717?logo=github" alt="GitHub InterCoach">
  </a>
</p>

<p align="center">
  <img src="docs/figures/teaser.webp" alt="InterCoach in reference-guided yoga, cooperative partner dance, and adversarial boxing">
</p>

InterCoach turns a learner's goal and practice context into a training task, provides role-aware guidance with a virtual counterpart, and uses performance feedback to guide focused re-practice. Its Construction, Practice, and Correction Agents form a continuous workflow across reference-guided yoga, cooperative partner dance, and adversarial boxing.

## 📦 Run the local preview

Requires **Node.js 22 or newer**.

```sh
npm ci
npm start
```

Open http://localhost:8080 to orbit and zoom the 3D scene. On a compatible
headset, enter XR from the same preview. The current checkout provides the scene
preview and XR session controls.

`npm start` builds the browser bundle before starting the local server. Use
`npm run build` to build the bundle on its own. Node.js is sufficient for the
preview.

To confirm the server is responding, open
http://localhost:8080/api/health. It returns `{"ok":true,"project":"InterCoach"}`.
The server binds to `127.0.0.1` by default. Set `PORT` if 8080 is already in use.

### 🛠️ Set up the optional Python research environment

The following steps install the Python research dependencies on Linux with
CUDA 12.8. They are separate from running the browser preview.

**1. Create the environment.**

```bash
conda create -n InterCoach python=3.10.18 pip -y
conda activate InterCoach
sudo apt update
sudo apt install -y build-essential ffmpeg libsndfile1 curl
```

**2. Install PyTorch (CUDA 12.8) and build dependencies.**

```bash
python -m pip install torch==2.7.1 --index-url https://download.pytorch.org/whl/cu128
python -m pip install -c requirements.txt numpy==1.23.5 setuptools wheel packaging ninja psutil
```

**3. Install CUDA extensions and dependencies.**

```bash
MAX_JOBS=4 NVCC_THREADS=2 CAUSAL_CONV1D_FORCE_BUILD=TRUE MAMBA_FORCE_BUILD=TRUE \
  python -m pip install --no-build-isolation -c requirements.txt \
  causal-conv1d==1.5.3.post1 mamba-ssm==2.2.6.post3
python -m pip install --no-build-isolation -r requirements.txt
```

## 🥽 Connect Meta Quest

With developer mode enabled and the headset authorized through Android Platform Tools, connect your Quest over USB and run:

```sh
adb reverse tcp:8080 tcp:8080
```

Then open http://localhost:8080 in Quest Browser. If you changed `PORT`, use
the same port in the `adb reverse` command and headset URL. Immersive mode
requires a compatible browser and a secure context (HTTPS or localhost).

## 🙏 Acknowledgements

This work is standing on the shoulders of giants. We thank the contributors of
[FlowerDance](https://github.com/XulongT/FlowerDance),
[DuetGen](https://github.com/anindita127/DuetGen),
[TMR](https://github.com/Mathux/TMR),
[Mamba](https://github.com/state-spaces/mamba),
[causal-conv1d](https://github.com/Dao-AILab/causal-conv1d),
[SAT-HMR](https://github.com/ChiSu001/SAT-HMR),
[PromptHMR](https://github.com/yufu-wang/PromptHMR),
[MDM](https://github.com/GuyTevet/motion-diffusion-model),
[StableMotion](https://github.com/Murrol/StableMotion), and
[CLIP](https://github.com/openai/CLIP).

We also thank the teams behind [Duolando](https://lisiyao21.github.io/projects/Duolando/), [MOYO](https://github.com/sha2nkt/moyo_toolkit), [Ready-to-React](https://zju3dv.github.io/ready_to_react/), and [SMPL](https://smpl.is.tue.mpg.de/) for providing motion data and related resources.
