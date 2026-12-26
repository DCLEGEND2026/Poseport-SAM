# Poseport SAM

Turn a video of a person into an animation for your Blender character, on a free Google Colab GPU.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DCLEGEND2026/Poseport-SAM/blob/main/Poseport_SAM.ipynb)

1. Open the notebook with the button above.
2. Choose **Runtime > Change runtime type > T4 GPU**, then save.
3. Press play. The upload page opens under the cell.
4. Drop your video, click **Make the Poseport file**, and save the file it gives you.
5. In Blender, open **Poseport > Anim > Animation from SAM** and pick that file.

Pictures work too: use **Pose from SAM** in the Pose tab.

Needs the Poseport add-on, 0.10.0 or newer. SAM 3D Body is Meta's, used under the SAM License. The notebook downloads it to your own Colab session; it isn't included here.
