# HyFormer-Roof
Official project page for HyFormer-Roof (3D Roof Plane Instance Segmentation). Demo videos and qualitative results are available now; full code and checkpoints coming upon paper acceptance.


## Tallinn roof annotations

An 80 m/s flight over Tallinn shows the original point clouds, roof wireframes, and color-coded roof plane instances from the same moving viewpoint.

![Looping aerial view of Tallinn's roof point clouds, wireframes, and instance annotations](media/tallinn-flythrough-preview.webp)

[Download the full-resolution video (MP4, 1080p, 52 s)](media/Tallinn_Roof_Flythrough_80mps_EN.mp4?raw=true)

## Qualitative Results Across Four Datasets

These test examples show how HyFormer-Roof (**Ours**) segments individual roof planes across four datasets. Click any figure to view it at full resolution.

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>RoofNTNU</strong><br>
      <a href="media/plot_06.jpg?raw=true"><img src="media/plot_06.jpg" width="100%" alt="RoofNTNU examples comparing RoofSeg and HyFormer-Roof with ground truth"></a><br>
      HyFormer-Roof separates small dormer facets and keeps disconnected roof planes distinct.
    </td>
    <td width="50%" align="center" valign="top">
      <strong>RoofN3D</strong><br>
      <a href="media/plot_07.jpg?raw=true"><img src="media/plot_07.jpg" width="100%" alt="RoofN3D examples comparing RoofSeg and HyFormer-Roof on noisy point clouds"></a><br>
      HyFormer-Roof keeps scattered background points separate from the main roof planes.
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <strong>RoofPC3D</strong><br>
      <a href="media/plot_08.jpg?raw=true"><img src="media/plot_08.jpg" width="100%" alt="RoofPC3D examples comparing PlaneTransformer and HyFormer-Roof with ground truth"></a><br>
      HyFormer-Roof traces the boundaries of adjacent planes along ridges and dormer edges.
    </td>
    <td width="50%" align="center" valign="top">
      <strong>Building3D (Tallinn)</strong><br>
      <a href="media/plot_09.jpg?raw=true"><img src="media/plot_09.jpg" width="100%" alt="Nine methods segmenting the same Tallinn roof, with HyFormer-Roof in panel (i)"></a><br>
      Panel (i) shows how HyFormer-Roof separates both dormers from the surrounding roof.
    </td>
  </tr>
</table>

In the **Difference** columns, green marks points where the two models agree and red marks points where they disagree. In the Building3D figure, gray marks unsegmented points.

## Using HyFormer-Roof Results for Distributed Solar Energy Assessment

![Summer solstice sunlight duration across roof planes at Kiviranna tee 5 in Tallinn](media/summer-solstice-sunlight-duration-kiviranna-tee-5.jpg)

*Summer solstice sunlight duration analysis for the point cloud at Kiviranna tee 5, 13516 Tallinn, Estonia, where redder hues indicate longer cumulative solar exposure.*
