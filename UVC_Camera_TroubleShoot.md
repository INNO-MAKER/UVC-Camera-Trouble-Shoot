
# UVC_Camera_TroubleShoot

Q1： **Why is the measured frame rate lower than the frame rate stated in the manual or advertised in the promotional materials?**

A1:   

(1) **Insufficient USB port bandwidth or power supply**: If the USB port bandwidth or power supply is inadequate, it can affect the device's performance. Plug the camera module directly into the computer's USB port to avoid sharing bandwidth with other devices, or use a USB hub with external power supply. Try plugging into a USB 3.0 port, as these ports typically offer stronger driving capabilities.

(2)**Insufficient CPU/MPU/GPU/RAM performance**: This issue is common with older computers or ARM development boards. Older hardware may struggle to process image data quickly, causing the frame rate to fall short. Consider upgrading the hardware platform or reducing the resolution to alleviate the system's load.

(3)**Driver or testing software issues**: This is less common, but if the first two causes are ruled out and the issue persists, consider updating the UVC drivers or switching to another testing software.

Q2： **About Innomaker AF cameras — three technical questions on autofocus and HDR:**
(1) Can autofocus be switched off and the focus position set through a UVC control (focus absolute)? If so, what are the range and step?
(2) Is the focus position kept after power-off?
(3) Can HDR be switched off?

A2:

(1)**Yes — use focus_automatic_continuous + focus_absolute**: Set `focus_automatic_continuous` to 0 to disable autofocus, then set `focus_absolute`. The range is 0–800 with a step of 1. Both must be set while the camera is open. While autofocus is on, Focus Absolute is rejected. Note that the value is a lens position code, not a distance.

(2)**No — the focus position is not kept**: When the last application closes the camera, autofocus turns back on and focus returns to 240. The focus position must be set again on every open, including after power-on.

(3)**No — HDR cannot be switched off through UVC**: No HDR control is exposed, so HDR cannot be switched off through UVC.

