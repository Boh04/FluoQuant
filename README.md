<p align="center"><img src="assets/logo.png" width="76" alt="FluoQuant"></p>
<h1 align="center">FluoQuant</h1>
<p align="center">Count fluorescent nuclei, review individual detections and trace each count back to its image.</p>
<p align="center"><b>2.0 Preview 01 · Windows x64 · Research software in testing</b><br>
<a href="README.zh-CN.md">简体中文</a> · <a href="https://github.com/Boh04/FluoQuant/releases">Releases</a> · <a href="https://github.com/Boh04/FluoQuant/issues">Report an issue</a></p>

## Key features

- Draw multiple regions, segment nuclei and classify objects by two markers.
- Select an object in the image or table to review its measurements.
- Summarize counts by region, image and animal while retaining an edit history.

## Interface

![Reviewing segmented objects in the synthetic example](assets/review.png)

*The bundled synthetic field. Select a row to locate a nucleus, or click a nucleus to inspect its raw channel means.*

**Closed-source preview.** This public repository hosts documentation and issue tracking. The Windows build is in private testing. No public download is available yet.

## Quick start

When the portable ZIP is available under Releases, extract the entire archive to a writable folder. Launch **Start.cmd**. The runtime is included. This build is unsigned. Windows testing is pending.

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

A+ and B+ each include AB+. Disabled markers have no interpretable count. Animal totals sum fields with a matching group and animal ID. Missing IDs are omitted from animal totals. Ensure fields do not overlap. No inferential statistics are performed.

## File formats

Use single-plane 8- or 16-bit unsigned TIFF/OME-TIFF with supported axes, or standard PNG/JPEG. Export a single plane first for Z/T stacks or vendor formats. The preview has no AI segmentation. Linux checks used synthetic images only. Validate against manual counts before interpreting experimental results.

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

## License and feedback

FluoQuant is closed source. Third-party components retain their own licenses. See the [component notes](NOTICE.md).

Run **Check.cmd** for a local smoke test. Review Check.log before sharing. Remove identifying paths and use synthetic examples. Project files include image pixels and sample metadata.
