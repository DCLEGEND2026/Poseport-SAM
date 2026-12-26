# Poseport SAM

Turn a video of a person into an animation for your Blender character, on a Google Colab GPU.
Run the notebook and you get a link to a temporary website: upload a video there, and download a file for Poseport.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/DCLEGEND2026/Poseport-SAM/blob/main/Poseport_SAM.ipynb)

1. Open the notebook with the button above.
2. Choose **Runtime > Change runtime type > T4 GPU**, then save.
3. Press play. It waits until your website is running, then prints a link like `https://something.trycloudflare.com/?key=...`.
4. Open the link, drop your video, click **Make the Poseport file**, and save the file it gives you.
5. In Blender, open **Poseport > Anim > Animation from SAM** and pick that file.

Keep the Colab tab open while you use the website. The link stops working when the session ends. Anyone with the link can use it,
so keep it private. Files go through Cloudflare's tunnel to your Colab session.

Google doesn't allow using free Colab mainly through a website, and may end the session early.

Pictures work too: use **Pose from SAM** in the Pose tab.

Needs the Poseport add-on, 0.10.0 or newer. SAM 3D Body is Meta's, used under the SAM License. The notebook downloads it to your own Colab session; it isn't included here.
