<p align="center"><img src="assets/logo.png" width="72" alt="FluoQuant"></p>
<h1 align="center">FluoQuant</h1>
<p align="center">Count fluorescent nuclei, check individual detections and trace each count back to its image.</p>
<table align="center">
<tr>
<th align="center">Windows preview</th>
<th align="center"><a href="#interface">Explore the example</a></th>
</tr>
<tr>
<td align="center">2.0 Preview 01 · Windows x64<br>Private testing · No public download</td>
<td align="center">Synthetic fluorescence image<br>Nuclear segmentation and marker review</td>
</tr>
</table>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="https://github.com/Boh04/FluoQuant/releases">Releases</a> ·
  <a href="NOTICE.md">Component notes</a> ·
  <a href="https://github.com/Boh04/FluoQuant/issues">Issues</a>
</p>

[Key features](#key-features) · [Interface](#interface) · [Reading the results](#reading-the-results) · [File formats](#file-formats) · [Suggested citation](#suggested-citation)

**New to FluoQuant?** In the [example](#interface), follow a nucleus from its table row to the image. Compare the same location across channels before accepting or correcting its classification.

> [!IMPORTANT]
> **Before interpreting counts**, compare the results with manual counts on your own images. The example thresholds were chosen for synthetic data.

## Key features

- **Segment nuclei.** Draw non-overlapping regions of interest (ROIs) and run watershed segmentation on the nuclear channel.
- **Check two markers.** Compare the mean raw intensity of each marker inside the same nuclear region. Review flagged objects in the image and results table.
- **Trace each count.** Summarize counts by region, image and animal. Keep the object coordinates, review history and settings for each image.

## Interface

![Reviewing segmented objects in the synthetic example](assets/review.png)

*The bundled synthetic field. Select a row to locate a nucleus, or click a nucleus to inspect its raw channel means.*

## Quick start

**Windows x64 portable preview**

When the portable ZIP is available under Releases, extract the entire archive to a writable folder. Launch **Start.cmd**. The runtime is included. This build is unsigned. Windows testing is pending.

### Your first analysis

1. **Prepare**. Keep the example ROI, or import an image and draw non-overlapping regions. For separate channels, merge registered grayscale images of matching dimensions and bit depth. Verify channel order and pixel size.
2. **Analyze**. Choose the nuclear channel, optionally assign markers A and B, then run watershed segmentation. The demo uses C1 for nuclei, C2 for A and C3 for B. Thresholds are example values.
3. **Review**. Press **N** for the next flagged object. Inspect the channel crops, apply any class correction and press **A** to include or **X** to exclude. Use **Ctrl+Z** and **Ctrl+Y** to undo and redo object edits on this image.
4. **Export**. Resolve all pending objects on all images. Remove the demo before exporting experimental data. Save a project at any time with **Ctrl+S**.

## Reading the results

Each segmented object represents a nuclear region. Marker calls use the mean raw intensity within that region. Changing display white points leaves these measurements unchanged. A manually added point has no segmented area or intensity measurement.

| Output | Contents |
| --- | --- |
| Cells.csv | Objects, including exclusions, coordinates, classes and raw channel means |
| ROI.csv and Summary.csv | Counts by region, image and animal within group |
| Review.csv and Pipeline.json | Edit history and settings for each image |
| Annotated PNG and Project.flqproj | Display overlays and a reopenable project containing image data |

**Avoid double counting.** A+ and B+ each include AB+. For example, if 30 nuclei are A+, 20 are B+ and 8 are AB+, then 30 + 20 − 8 = 42 distinct nuclei are positive for at least one marker.

Disabled markers have no interpretable count. Animal totals sum fields with a matching group and animal ID. Missing IDs are omitted from animal totals. Ensure fields do not overlap. No inferential statistics are performed.

## File formats

| Input | Requirements |
| --- | --- |
| TIFF, OME-TIFF | Single plane, unsigned 8- or 16-bit pixels and a supported axis order |
| PNG, JPEG | Standard images |
| Z or time series, proprietary microscope formats | Export a single plane in a supported format first |

This preview uses watershed segmentation. AI segmentation is unavailable. Linux checks used synthetic images only.

## Suggested citation

Tianhao Wang. *FluoQuant* (Version 2.0 Preview 01) [Computer software]. [GitHub](https://github.com/Boh04/FluoQuant)

In your Methods section, report the version you used. For example,

> We used FluoQuant 2.0 Preview 01 (Tianhao Wang, https://github.com/Boh04/FluoQuant) to segment nuclei, review marker classifications and summarize counts by region of interest.

## Acknowledgements

Our companion project [FluoPanel](https://github.com/Boh04/FluoPanel) inspired the way FluoQuant displays the same region across multiple channels.

FluoQuant's design and development have been inspired by several outstanding scientific imaging projects.

- [napari](https://napari.org/) — Multidimensional image visualization, layer management, and interactive annotation
- [ZN Viewer](https://github.com/shenxicao/zn-viewer) — Microscopy image workflows, quantitative analysis, and reproducible reporting
- [Fiji](https://fiji.sc/) — Image processing and ROI management
- [CellProfiler](https://cellprofiler.org/) — Modular image analysis pipelines and batch processing
- [QuPath](https://qupath.github.io/) — Cell object management, classification, and measurement
- [Cellpose](https://www.cellpose.org/) — Design ideas for deep learning–based cell segmentation

We sincerely thank the developers and contributors of these projects for their contributions to the scientific imaging community. FluoQuant is an independent project and is not affiliated with or endorsed by the projects listed above.

## Credits

**Boh** · Creator & Maintainer  
**ChatGPT (OpenAI)** · AI-assisted Development

Related project · [FluoPanel](https://github.com/Boh04/FluoPanel) for arranging fluorescence images and exporting editable PowerPoint figures.

## License and feedback

FluoQuant is closed source. This repository hosts documentation and tracks issues. Third-party components retain their own licenses. See the [component notes](NOTICE.md).

Report problems in [Issues](https://github.com/Boh04/FluoQuant/issues) with the software version, Windows version, input format and steps to reproduce.

Run **Check.cmd** for a local smoke test. Review Check.log before sharing. Remove identifying paths and use synthetic examples. Project files include image pixels and sample metadata.
