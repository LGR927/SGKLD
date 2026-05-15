# SGKLD: Synergizing General Knowledge Preservation and Local Discriminative Learning for Occluded Person Re-Identification

Guorong Lin · Shunzhi Yang · Zuoyong Li · Xiaowen Ma · Yunwen Chen · Zhenhua Huang

**Submitted to Pattern Recognition**

## SGKLD
SGKLD is a CLIP-enhanced framework for occluded person Re-identification (ReID), which synergizes general knowledge preservation and local discriminative learning. It addresses the limitation of CLIP-based ReID methods in balancing generalizability and local feature extraction, achieving superior performance in occluded scenarios.

## Key Contributions
- Propose TKLP framework to realize synergy between CLIP’s general knowledge preservation and local feature learning via text guidance and dual-branch structure.
- Introduce FFAR and D3LFR modules to reduce CLIP’s global attention bias and enhance local feature discriminability.
- Validated effectively on occluded (Occluded-DukeMTMC, Occluded-ReID) and holistic (Market-1501, DukeMTMC-reID) ReID benchmarks.

## Reproduction
### Note
The training weights and datasets used in the paper will be publicly available upon paper acceptance. Currently, only the code is released.

### Code
[https://github.com/LGR927/SGKLD](https://github.com/LGR927/SGKLD)

### Training Command
```bash
source activate (your env)
cd ../(your path)
pip install -r requirements.txt
# Stage 1 training
python train_stage1.py --config configs/stage1.yaml
# Stage 2 training
python train_stage2.py --config configs/stage2.yaml
```

## Citation
If you find SGKLD useful in your research, please consider citing our paper once it is published.
