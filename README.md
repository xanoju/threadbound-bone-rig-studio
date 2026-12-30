# BoneRig Studio — Hybrid 2D Rigging Tool

**In-engine hybrid 2D rigging editor built in Godot 4.6 (.NET 8 / C#)** as part of the [Threadbound: Expedition Zero](https://github.com/xanoju/ProjetoLimb) production pipeline.

![BoneRig Studio — Full 2D Bone Rig Overlay](docs/images/rig-01-bones-closeup.webp)

## Problem Solved

Rigid cutout sprites break silhouette readability during deep bends, while manual joint preparation across multiple character angles is slow. **BoneRig Studio** unifies cutout cleanup, transparent layering over a guide mannequin, optional `Polygon2D` deformable mesh skinning, analytic 2-bone IK, and keyframe animation inside a single 5-tab editor.

## Key Features

- **5-Tab Production Workflow:** `1. Parts & Cutout` · `2. Skeleton & Joints` · `3. Mesh & Bend` · `4. IK & Squash` · `5. Animate`.
- **Transparent Parts Workbench:** Free-move pieces without box backgrounds, translucent guide mannequin behind the character, circular eraser, box/lasso cut, keep-only, split-to-new-part, and pixel undo/redo (`Ctrl+Z` / `Ctrl+Y`).
- **Hybrid Mesh Deformation:** Keeps rigid parts (`head`, `hands`, `feet`) as clean `Sprite2D` transforms while converting limbs/torso to subdivided `Polygon2D` meshes with extra joint rows and smooth parent/self/child weights.
- **Analytic 2-Bone IK & Squash/Stretch:** Stable limb solving with volume-preserving squash & stretch controls.
- **SAM 3.1 Assisted Multi-Angle Cutouts:** Supports rigs segmented from turnarounds and battle poses, validated by replicating a real 2-coin combat skill (`Jab, Direto`).

## Gallery

| Skeleton & Joints Tab | Hybrid Mesh & Joint Weights | Analytic 2-Bone IK & Squash |
| :---: | :---: | :---: |
| ![Skeleton Editor Tab](docs/images/rig-02-editor-skeleton.webp) | ![Mesh and Bend Tab](docs/images/rig-02-malha-dobra.webp) | ![IK and Squash Tab](docs/images/rig-03-ik-squash.webp) |

| Real Skill Replication vs. Original Frames (`Jab, Direto`) | Continuous 2-Coin Combo Strip |
| :---: | :---: |
| ![Jab Direto Comparison](docs/images/rig-04-comparacao-jab-direto.webp) | ![Combo Strip](docs/images/rig-05-strip-combo.webp) |

## Architecture Reference (Main Game Repository)

Inside the full Threadbound project, this showcase corresponds to:
- `Game/Scripts/BoneRigStudio/` (`BoneRigDocument.cs`, `BoneRigMesh.cs`, `BoneRigIk.cs`, `BoneRigPartsCanvas.cs`, `BoneRigCanvas.cs`, `BoneRigStudioView.*.cs`, `BoneRigTemplates.cs`).
- Strict isolation: **never touches the deterministic `Core/` combat layer**.

---

## Parte do Ecossistema Threadbound: Expedição Zero

> **PT-BR:** O **BoneRig Studio** é o módulo de rigging híbrido 2D criado para acelerar a produção de personagens e animações sem alterar o núcleo de combate. Ele se integra diretamente às demais ferramentas e ao jogo final:

- **01 · [BoneRig Studio](https://github.com/xanoju/threadbound-bone-rig-studio)** *(você está aqui)*
- **02 · [Character & Skill Studio](https://github.com/xanoju/threadbound-skill-character-studio)**
- **03 · [Map Parallax & Weather Studio](https://github.com/xanoju/threadbound-map-parallax-studio)**
- **04 · [VFX & Shader Studio](https://github.com/xanoju/threadbound-vfx-shader-studio)**
- **05 · [Combat Director & HUD Kit](https://github.com/xanoju/threadbound-combat-director)**
- **Jogo Final · [Threadbound: Expedição Zero](https://github.com/xanoju/ProjetoLimb)**
- **Portfólio Completo · [xanoju.github.io](https://xanoju.github.io)**
