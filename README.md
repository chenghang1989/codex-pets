# Codex 自定义宠物：贝塔和芝麻

这个仓库整理了两个可以在 Codex 中使用的自定义动态宠物：

- **贝塔 / Beta**：一只开心的小柯基。
- **芝麻 / Sesame**：一只狸花猫。

每个宠物都已经整理成 Codex 可识别的包，包含：

- `pet.json`
- `spritesheet.webp`

当前 spritesheet 使用的格式是 `1536 x 1872`，对应 `8 x 9` 个动画格，每格大小为 `192 x 208` 像素。

## 预览

### 贝塔 / Beta

![贝塔状态预览](previews/beta-corgi-contact-sheet.png)

### 芝麻 / Sesame

![芝麻状态预览](previews/sesame-contact-sheet.png)

## 安装方法

从 GitHub 获取仓库：

```bash
git clone https://github.com/chenghang1989/codex-pets.git
cd codex-pets
```

把需要使用的宠物文件夹复制到本机 Codex 的宠物目录：

```bash
mkdir -p ~/.codex/pets
cp -R pets/beta-corgi ~/.codex/pets/
cp -R pets/sesame ~/.codex/pets/
```

然后重启或刷新 Codex。如果 Codex 界面中有宠物或头像选择入口，选择 `贝塔` 或 `芝麻` 即可。

## 仓库结构

```text
pets/
  beta-corgi/
    pet.json
    spritesheet.webp
  sesame/
    pet.json
    spritesheet.webp
previews/
  beta-corgi-contact-sheet.png
  sesame-contact-sheet.png
  sesame-preview.png
  sesame-state-preview.png
```

## 说明

这个仓库只包含可复用的 Codex 宠物包和预览图。

## 授权

本仓库中的宠物素材采用 Creative Commons Attribution-NonCommercial 4.0 International license，即 `CC BY-NC 4.0`。

你可以在非商业场景下分享、使用和改编这些素材，但需要保留适当署名，并说明是否做过修改。详情见 [LICENSE](LICENSE)。
