<h1 align="center">Cytoscape - Network Visualization and Analysis Workbench on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1f6feb?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Cytoscape - molecular interaction networks, biological pathways, network analysis, data integration</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cytoscape on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download for Windows 10/11</h2>

<p align="center">
  <a href="https://idecraft1995.github.io/cytoscape/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Cytoscape

Cytoscape is an open source desktop platform from the Cytoscape Consortium for visualizing, integrating, and analyzing molecular interaction networks and biological pathways. Researchers import expression, proteomics, and annotation data to build, style, and explore network graphs alongside public interaction databases.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | OpenGL 2.0 capable | Dedicated GPU with OpenGL 3.3 |
| Storage | 1 GB free space | 5 GB free space (plus network data cache) |
| Java | Bundled JRE in installer | Latest LTS JRE shipped with release |
​
## Recipes

### Recipe 1: Import a network from a public interaction database

Load a protein interaction network directly without preparing files first.

1. Open **File > Import > Network from Public Databases**.
2. Pick a data source such as PSICQUIC or BioGRID from the dropdown.
3. Enter one or more gene or protein identifiers in the search field.
4. Select the matching result and click **Import**.

**Gotcha:** Large queries against remote services can time out, so split identifier lists into smaller batches.

### Recipe 2: Load a SIF or XGMML network file

Bring a prebuilt network into a new session from disk.

1. Choose **File > Import > Network from File**.
2. Set the file type filter to SIF, XGMML, or GraphML.
3. Browse to the file and click **Open**.
4. Confirm the source and target node columns in the import dialog.

**Gotcha:** SIF files carry no node attributes, so edge and node styling must be added manually after import.

### Recipe 3: Merge expression data onto network nodes

Attach a node attribute table so fold changes drive visual style.

1. Select **File > Import > Table from File**.
2. Choose the CSV or TSV file and set the key column to match node IDs.
3. Click **OK** to load the table, then confirm the mapping dialog.
4. Open the **Node Table** panel to verify the new columns.

**Gotcha:** Node IDs must match exactly, including case, or rows silently fail to map onto the network.

### Recipe 4: Apply continuous visual mapping to color nodes

Map a numeric attribute to node fill color for a readable gradient.

1. Open the **Style** panel and select the default style.
2. Click the **Fill Color** property, then the mapping arrow.
3. Choose **Continuous Mapping** and pick your attribute column.
4. Drag the gradient handles to set low, middle, and high colors.

**Gotcha:** Missing values render as the default gray, so filter or impute gaps before mapping.

### Recipe 5: Run a network analysis with the built-in apps

Compute centrality scores from the App Manager.
​
1. Open **Apps > App Manager** and install a network analysis app.
2. Launch the app from the **Apps** menu after installation.
3. Select the target network and the metrics to compute.
4. Click **Analyze** and inspect results in the Node Table.

**Gotcha:** Directed edges change centrality results, so set the edge direction flag before running.

### Recipe 6: Export a publication-ready network image

Produce a high-resolution figure for a paper or slide.

1. Arrange the layout with **Layout > yFiles Layouts > Organic** or another option.
2. Choose **File > Export as Image**.
3. Select PDF, SVG, or PNG and set the desired resolution.
4. Pick the destination folder and click **Save**.

**Gotcha:** PDF and SVG exports keep vectors but may drop some transparency, so preview before submitting.

## FAQ

### How do I switch between multiple open networks?

Use the Network panel on the left to click any loaded network, or the tabs above the canvas in newer releases. Each network keeps its own style and layout.

### Can Cytoscape read data from Cytoscape.js or web exports?

Cytoscape desktop can export to several interchange formats, and the JSON reader app imports Cytoscape.js network files. Check the App Manager for the current reader version.

### Where are my saved session files stored?

Sessions save as .cys files wherever you choose via **File > Save**. They store networks, styles, and layouts but reference external data files by path.

### How do I update or remove an installed app?

Open **Apps > App Manager**, select the installed app, and choose update or uninstall. Restart Cytoscape afterward to apply the change cleanly.

## Notes

Cytoscape is developed and distributed by the Cytoscape Consortium under an open source license. Windows is a trademark of Microsoft Corporation. Database names such as BioGRID and PSICQUIC belong to their respective projects.

<!-- m:643c4eff57 -->
