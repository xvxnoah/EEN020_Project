# EEN020 Structure from Motion Project - 3D Viewer

This repository contains the custom web-based 3D viewer developed for the EEN020 Structure from Motion project at Chalmers University of Technology.

## Features
- **PLY Visualization:** Interactive rendering of sparse 3D point clouds.
- **Camera Pose Rendering:** Visualizes estimated camera frustums ($R, t$) in the 3D scene.
- **POV Alignment:** Instantly snaps the view to any reconstructed camera position to verify reprojection accuracy.
- **Automated Tours:** Interpolates a smooth path through all reconstructed camera positions.
- **Direct Image Overlay:** Load the original image to compare it with the 3D reconstruction from that specific viewpoint.

## How to Use
1. Open `ply_viewer.html` in any modern web browser.
2. Load your exported `.ply` point cloud.
3. (Optional) Load the `cameras.txt` file exported by the pipeline to see camera poses.
4. (Optional) Load an image from the dataset for POV verification.

## Project Details
- **Student:** Noah Márquez Vara
- **Institution:** Chalmers University of Technology
- **Course:** EEN020 - Computer Vision
