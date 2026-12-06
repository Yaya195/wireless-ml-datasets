# Survey-driven dataset discovery audit — 2026-12-05

This audit consolidates the AI–ISCC survey Table 7 gap analysis and an independent expanded search. It is not an exhaustive reconstruction of the historical search: the discarded-candidate list was not recoverable. The survey's ISCC relevance filter is not used as the Data Hub inclusion filter.

## Discovery routes

- [ISAC datasets and protocol](https://github.com/yuanhao-cui/awesome-integrated-sensing-and-communications/blob/main/datasets/README.md)
- [SDP discovery platform](https://www.sdp8.org/)
- [Channel foundation model dataset index](https://github.com/GREAT-ISAC/Awesome-Channel-Foundation-Models/blob/main/datasets/README.md)
- [Low-altitude ISAC dataset index](https://github.com/SJTU-WirelessAI-Lab/Low-Altitude-Dataset)
- [AERPAW dataset portal](https://aerpaw.org/experiments/datasets/)
- [PKU-PCNI dataset releases](https://huggingface.co/pku-pcni-lab)
- [2026 CSI sensing reproducibility survey](https://doi.org/10.1016/j.comcom.2026.108431)
- [Channel charting resource list](https://channelcharting.github.io/)
- [USC WiDeS measurements](https://wides.usc.edu/research_matlab.html)

## Proposed records

The earlier commit contains XRF55, DISC, ISAC-UAV, M3SC, SynthSoM, SDP, and OpenRAN Gym. This commit adds:

- NFS-Fi — https://github.com/DeepWiSe888/NFS-Fi (human-activity-recognition; verified)
- XRF V2 / XRFv2 Plus — https://github.com/airslab2020/XRFV2 (human-activity-recognition; verified)
- Person-in-WiFi 3D — https://aiotgroup.github.io/Person-in-WiFi-3D/ (pose-estimation; verified)
- EHUNAM — https://doi.org/10.6084/m9.figshare.28541225 (human-activity-recognition; partially-verified)
- WiLoc — https://arxiv.org/abs/2602.09115 (localization; verified)
- LuViRA — https://github.com/ilaydayaman/LuViRA_Dataset (localization; verified)
- Experimental OFDM Dataset for Distributed Near-Field Target Localization — https://doi.org/10.48804/WOYYTH (device-free-localization; verified)
- MOCSID — https://zenodo.org/records/14535165 (channel-charting, channel-prediction; verified)
- MaMIMO-UAV 3D Channel State Information Dataset — https://doi.org/10.48804/0IMQDF (localization, channel-extrapolation; verified)
- Multimodal-Wireless — https://le-liang.github.io/mmw/ (channel-prediction, localization; verified)
- Multimodal-NF — https://huggingface.co/datasets/lmyxxn/MultimodalNF (channel-prediction, beam-tracking; verified)
- RAN Updates Traffic Impact Dataset — https://github.com/nds-group/ran-updates (traffic-prediction; verified)
- RF Spectrograms for Drone, Wi-Fi and Bluetooth Coexistence — https://data.mendeley.com/datasets/y4w96kzsb5/1 (signal-classification; verified)
- M³SC LiDAR-Aided CSI Estimation Dataset — https://huggingface.co/datasets/pku-pcni-lab/Multi-modal_dataset_for_LiDAR-Aided_CSI_Estimation (channel-estimation; partially-verified)
- AERPAW Dataset Portal (supporting resource, not a core dataset).

## Candidates requiring further verification (not counted as new datasets)

| Candidate | Source | Outstanding question |
| --- | --- | --- |
| DeepVerse 6G | https://deepverse6g.net/html/examples/getting_started.html | Identify reusable released data vs generator and document task-specific evidence; relation to DeepMIMO. |
| Oryx | https://ems-tu-ilmenau.github.io/dataset/multi-node-uav-sensing/ | Determine accessible measurement files, ground truth and overlap with ISAC-UAV. |
| AERPAW individual releases | https://aerpaw.org/experiments/datasets/ | Review distinct identities and direct task evidence; portal does not replace dataset records. |
| AERPAW sub-6 GHz spectrum monitoring | https://datadryad.org/dataset/doi%3A10.5061/dryad.hmgqnk9zn | Verify occupancy labels or demonstrated spectrum-sensing task. |
| AERPAW air-to-air channel sounding | https://aerpaw.org/dataset/dataset-31-aerpaw-air-to-air-channel-sounding-measurement-with-uavs/ | Verify demonstrated learning task vs channel characterization alone. |
| SIRADEL ray-traced MIMO samples | https://zenodo.org/records/19364880 | Confirm task-specific reference and sample format. |
| Niigata sub-6 GHz MIMO sounding | https://zenodo.org/records/21213882 | Confirm demonstrated task rather than generic propagation modeling. |
| Niigata multimodal channel ML | https://radio.eng.niigata-u.ac.jp/multimodal-dataset-for-wireless-channel-ml/ | Confirm downloadable files, distinct identity and task-specific evidence. |
| TalTech aerial/ground mmWave measurements | https://data.taltech.ee/records/p1hk3-ve652 | Confirm documented radio-map/beam ML use rather than only measurement suitability. |
| Wireless World Model train/beam/field data | https://doi.org/10.5281/zenodo.18785355 | Verify publisher pages and family identity; primary Zenodo endpoint inaccessible. |
| CFM-Bench | https://github.com/GREAT-ISAC/CFM-Bench | Protocol is documented; code not included in initial release. Confirm access to standardized splits before registering suite. |
| WiFo-2 and LH-CSI | https://huggingface.co/pku-pcni-lab/WiFo-2 | Verify corpus and versions, distinguish derived data and pretrained weights. |
| SoM 2026 challenge | https://competition.aiforgood.itu.int/web/challenges/challenge-page/494 | Confirm challenge data identity, access and whether separate from SynthSoM. |
| Multi-vehicle sensing-aided precoding, WiCo-MG, FM4SoM, WiFo-M2 | https://huggingface.co/pku-pcni-lab | Inspect individual data cards/files and whether already-covered parent datasets or task derivatives. |
| SynthSoM-Twin | https://huggingface.co/pku-pcni-lab | Organization announces forthcoming release; no full availability confirmed. |
| DoNext | https://doi.org/10.1109/TMLCN.2025.3564239 | Published KPI prediction task (data rate/latency) does not necessarily fit existing traffic-volume prediction task. Consider task proposal only with evidence. |
| Live RAN PM counters | https://zenodo.org/records/17815388 | Verify demonstrated task and labels (traffic modelling/forecasting or anomaly detection). |
| RANalyzer | https://github.com/wineslab/RANalyzer-Dataset | Confirm ML task mapping; software regression evaluation is not automatically network fault diagnosis. |
| WiPE-FaLl | https://researchdata.gla.ac.uk/1623/ | Fall-risk label is not the existing HAR label; assess task model. |
| Glasgow multi-person occupancy / activity-localization releases | https://researchdata.gla.ac.uk/1151/ and https://researchdata.gla.ac.uk/1283/ | Check overlap with current Glasgow and other Wi-Fi records. |
| Leaky-wave antenna ISAC data | https://zenodo.org/records/19682934 | Confirm reusable ML task vs antenna characterization. |
| WHIRLS | https://github.com/uclacores/WHIRLS | Code uses already-catalogued UAVSig; avoid duplicate dataset entry. |
| FedScale / MLPerf Tiny | Survey Table 7 | General ML benchmarks; assess direct wireless evidence rather than adding by association. |
| NFS-Fi, EHUNAM and XRFv2 releases | See records | Confirm file access and license details before promoting uncertain metadata. |

## Validation

The branch does not update generated catalogue outputs by hand. Before a pull request, regenerate them with the repository's build script and run the full required checks from CONTRIBUTING.md. Preliminary identifier, canonical URL, controlled vocabulary, relation and task evidence checks are not a substitute for these checks.
