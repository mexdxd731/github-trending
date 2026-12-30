# Anime Character AI Guide

A 3D character modelling guide and the Face Lab fitting toolkit for AI agents.

<p align="center">
  <a href="docs/images/reference.png"><img src="docs/images/reference.png" width="60%" alt="Character reference sheet with front, side and back views"></a>
  <a href="docs/images/model.webp"><img src="docs/images/model.webp" width="18%" alt="Front render of the finished 3D character"></a>
  <a href="docs/images/wireframe.webp"><img src="docs/images/wireframe.webp" width="18%" alt="Full-body wireframe showing the hair, outfit and accessory topology"></a>
  <br>
  <em>Reference sheet · Finished model · Wireframe</em>
</p>

<p align="center">
  <a href="docs/images/face-fit.webp"><img src="docs/images/face-fit.webp" width="97%" alt="Facial topology around the eyes, mouth and jaw before and after subdivision, alongside the shaded face"></a>
  <br>
  <em>Low-poly face fit · Refit after one subdivision · Finished face</em>
</p>

## Get started

```sh
git clone https://github.com/toyxyz/Anime-Character-AI-Guide.git
cd Anime-Character-AI-Guide
```

Open the cloned folder in an AI agent that can read files and run **Node.js 20 or later**. Attach a front view of your character. Add side and back views if available.

Send this prompt to your agent.

> Read AGENTS.md and follow the full character workflow using my references. Fit the face and body, refine the contours, then add clothing, hair and accessories. Check the result from multiple angles.

To explore the offline viewer, open `Face_Lab/Face_Lab.html` in a desktop browser.

[Modelling guide](Guide.md) · [Face Lab](Face_Lab/README.md) · [Fitting example](Face_Lab/Wrap/README.md#agent-task)

## License

Commercial use, modification, redistribution and resale are welcome.

- **Code** · [MIT](LICENSE). Keep the copyright and license notice with copies or substantial portions of the software.
- **Guides, presets and assets** · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit toyxyz, link to the source and license, and indicate any changes.

See [credit examples and scope](LICENSING.md) for fitted models, independent creations and third-party materials.
